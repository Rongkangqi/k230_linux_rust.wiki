# RISC-V、C908 与权限

## 一条指令如何执行

RISC-V 是指令集架构，约定机器码、寄存器、计算和异常；C908 是具体实现，决定流水线、缓存和某些扩展。K230 把 C908 与外设通过互连连在一起。把 CPU 中的一段程序理解为循环读取指令、解码、运算或访问内存的状态机。程序计数器 PC 指向当前指令，分支或跳转改变它。通用寄存器 `x0` 永远是 0，`sp` 是约定的栈指针，`ra` 通常保存返回地址，`a0–a7` 在 C ABI 中用于传参与返回值。PC 与寄存器宽度为 64 位的基线是 RV64。

```asm
# 功能是返回 x + 1；x 从 a0 传入，结果仍放在 a0。
# ret 是伪指令，可展开成跳到 ra 保存的返回地址。
add_one:
    addi a0, a0, 1
    ret
```

读 `/proc/cpuinfo` 的 ISA 字符串，`I` 是整数基线，`M` 为乘除，`A` 为原子操作，`F/D` 为单/双精度浮点，`C` 为压缩指令，`V` 为向量。`Z*` 多为独立扩展。编译应用时需要区分芯片能力与二进制目标。`riscv64gc-unknown-linux-gnu` 可生成 Linux 用户态可执行文件；本项目内核 Rust 对象使用 `riscv64imac-unknown-none-elf`，采用 LP64 软浮点调用约定。用 `readelf -h` 和 `readelf -A` 核对 ABI 与指令扩展。 [RISC-V psABI](https://riscv-non-isa.github.io/riscv-elf-psabi-doc/)

## hart 与三个特权级

一个 hart 是一套可独立执行的硬件线程状态。核的资料、硬件 hart ID 和 Linux 逻辑 CPU 编号要逐个核对。此 AIMaix 镜像的日志只观测到一个在线 hart。第二颗 C908 的启动需要看 SoC 的电源、复位、入口和固件配置。

| 特权级 | 本板主要使用者 | 应该学会查看的状态 |
| --- | --- | --- |
| M | BootROM、早期固件、OpenSBI | `mstatus`、`mtvec`、`mepc`、`mcause`、`medeleg/mideleg`，PMP 能影响后续访问 |
| S | Linux 内核与内核驱动 | `sstatus`、`stvec`、`sepc`、`scause`、`stval`、`satp` |
| U | YOLOv8、Shell、探测工具 | 虚拟地址空间、syscall ABI、ELF 入口、文件描述符 |

异常、系统调用和外部中断都进入 trap 处理。使用 `ecall` 的层级决定它属于用户 syscall 还是 SBI 调用。想象一次摄像头寄存器读取，Rust 程序调用 `ioctl`，U→S 进入 Linux，然后 I²C 驱动访问设备寄存器，S→U 返回结果。内核有时会用 SBI 做固件支持的定时或 hart 操作；这次 I²C 的数据面走 SoC 外设。

读 `scause` 先看最高位区分异步中断与同步异常，再解码低位。`sepc` 保存陷入的指令位置，Linux 日志会按需保存寄存器。`stval` 在某些异常里保存相关地址或指令信息，解释取决于异常类型。PLIC 分发外设中断，处理程序通常要先读取/清除设备产生的原因，再完成中断控制器的应答。

## 地址和页表

![CPU 虚拟地址经 MMU 映射，设备 DMA 地址经总线映射到 DDR](./images/cpu-physical-dma.png)

先画三个观察点。程序使用的 **虚拟地址** 由 CPU 的页表转换为 **物理地址**。设备通过总线访问内存时则使用 **DMA 地址**。在 Linux 里，驱动通过资源映射访问 MMIO，设备读写缓冲区时使用 DMA API 返回的地址。记录故障时给地址写明类型，避免把同样的十六进制数用于不同的上下文。[Linux DMA 地址说明](https://docs.kernel.org/6.6/core-api/dma-api-howto.html)

64 位 RISC-V 这里使用 Sv39：4 KiB 页表下，虚拟地址低 12 位是页内偏移，三个 9 位索引依次选择三级页表项。页表项给出下一级表地址，或把虚拟页映射到物理页并附加读、写、执行、用户等权限。`satp` 保存模式和根页表位置。更新映射后按上下文需要通过 `sfence.vma` 同步地址翻译。

举例，DTS 的 `0x91405000` 是 I²C0 的物理 MMIO 起址。在内核中用平台资源和 I/O 映射访问，应用看到的是进程虚拟地址和 `/dev/i2c-0`。DMA 看到的是驱动按设备约束映射得到的地址。缓存一致性与地址可达性要分别核对，普通指针强转无法解决这两个问题。

练习时用 RISC-V `objdump -d` 反汇编一个简单 Rust 或 C 程序。圈出一次调用的参数、返回值、栈变化、分支，以及动态链接 ELF 的入口位置。然后按 [官方 RISC-V 特权规范](https://docs.riscv.org/reference/isa/priv/priv-intro.html) 解释为什么普通程序直接访问控制器寄存器会需要内核映射和权限。

## 从寄存器理解函数调用

`a0` 是寄存器 `x10` 的 ABI 名称。它既可以放第一个参数，也可以放返回值。`sp` 记录栈指针，`ra` 保存调用后要继续执行的地址。函数调用遵守 ABI，跨语言调用也一样。因此 C 向 Rust 传入一个 `#[repr(C)]` 结构指针时，还要对齐字段大小、对齐要求、长度单位和对象寿命。

以 `addi a0, a0, 1` 为例，CPU 从当前 PC 指向的位置取指，把 `a0` 与立即数 1 相加，再写回 `a0`。随后的 `ret` 是汇编伪指令，表示跳回 `ra` 中的地址。调试时要分清指令地址与它处理的数据地址。生成可重定位目标文件后，不同的函数地址可以在链接时确定。ELF 入口则是在最终映像中为启动者约定的位置。

## 一次陷入怎样回到原执行点

| 场景 | 进入方式 | 哪些信息帮助定位 |
| --- | --- | --- |
| U-mode 应用执行 Linux 系统调用 | `ecall`，由 Linux 处理用户态请求 | 用户 `a7` 放系统调用号，参数在 `a0` 起的参数寄存器，内核保存寄存器并返回结果 |
| Linux 请求 OpenSBI 服务 | S-mode 执行 `ecall`，由 M-mode 固件处理 SBI 调用 | 按 SBI 的扩展和函数编号解释参数，跟随固件实现与返回值 |
| I²C0 向 PLIC 发出中断 | PLIC 向 C908 的外部中断输入通知 | `scause` 标明中断类别，PLIC claim 返回设备源号，设备状态再解释原因 |
| 访问页表未允许的虚拟地址 | 取指、读取或写入触发页故障 | `sepc` 定位有关指令，`scause` 区分类型，故障地址可从 `stval` 等状态分析 |

对路由给 S-mode 的陷入，硬件把陷入相关的 PC、原因和状态写入 CSR，跳到 `stvec` 所设的入口。内核汇编再保存通用寄存器，让 C 或 Rust 处理函数安全运行。`sret` 使用保存的状态返回。M-mode 有一套对应的 CSR 和 `mret`。调试 IRQ 时，要区分 CPU trap 入口、Linux IRQ 分发回调和具体设备寄存器处理。[I²C0 的真实中断路径](07-I2C0-PLIC-C908)

## 用 Sv39 解释一次地址翻译

Sv39 通常使用 4 KiB 基本页。页内偏移占 12 位，其上三个 9 位索引分别查三级页表。`satp` 提供页表根和启用的地址翻译模式。页表项的访问位决定能否读取、写入或执行及用户态是否可访问。TLB 缓存翻译结果。内核更改映射后按架构要求更新或失效相关缓存，例如使用 `sfence.vma`。

同一个外设寄存器在原理图/TRM、设备树与驱动中会有三种写法。以 I²C0 为例，`0x91405000` 对应 SoC 物理 MMIO 窗口，驱动的 `base` 是内核映射后的虚拟地址，`0x2c` 则是该 IP 的 IRQ 状态寄存器偏移。DMA 引擎使用的缓冲地址通过 DMA API 单独取得。应用打开相应设备节点获得文件描述符，然后用 `ioctl`、`read` 等接口请求内核访问硬件。

## 在这块板上怎么核对

```sh
for f in possible present online; do
    printf '%s ' "$f"
    cat "/sys/devices/system/cpu/$f"
done
grep -E '^(processor|hart|isa|mmu|uarch)' /proc/cpuinfo
```

项目实测的 Linux 仅有 hart 0 在线，且报告 C908、RV64 和 Sv39。K230 芯片资料上的两颗 C908 与 Linux 当前在线数要分别记录。理解第二颗核从哪启动，需要同时查芯片的复位控制、BootROM/SPL 配置、OpenSBI 的 HSM 扩展和运行中 DTB 的 `/cpus`。看到单核在线，只能判断当前系统的 CPU 拓扑。[板上启动记录](02-Boot-Chain)
