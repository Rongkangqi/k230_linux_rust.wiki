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

64 位 RISC-V 这里使用 Sv39：4 KiB 页表下，虚拟地址低 12 位是页内偏移，三个 9 位索引依次选择三级页表项。页表项给出下一级表地址，或把虚拟页映射到物理页并附加读、写、执行、用户等权限。`satp` 保存模式和根页表位置。更新映射后按上下文需要通过 `sfence.vma` 同步地址翻译。

举例，DTS 的 `0x91405000` 是 I²C0 的物理 MMIO 起址。在内核中用平台资源和 I/O 映射访问，应用看到的是进程虚拟地址和 `/dev/i2c-0`。DMA 看到的是驱动按设备约束映射得到的地址。缓存一致性与地址可达性要分别核对，普通指针强转无法解决这两个问题。

练习时用 RISC-V `objdump -d` 反汇编一个简单 Rust 或 C 程序。圈出一次调用的参数、返回值、栈变化、分支，以及动态链接 ELF 的入口位置。然后按 [官方 RISC-V 特权规范](https://docs.riscv.org/reference/isa/priv/priv-intro.html) 解释为什么普通程序直接访问控制器寄存器会需要内核映射和权限。
