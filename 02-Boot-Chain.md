# 从按电源到运行 Linux

这章把每个阶段视为一份交接。找出它从哪里取指、依赖什么资源、把控制权交给谁、传递什么参数。串口上的阶段名用于把日志对应到源码。

## BootROM 与 SPL

![从 BootROM 到 SPL、U-Boot、OpenSBI、Linux 和 PID 1 的启动图](./images/boot-handoff.png)

芯片上电后，从硬件定义的复位向量进入片上 BootROM。此时外部 DRAM 需要初始化，ROM 依赖自身可用的片上资源，按启动引脚和硬件配置选介质。BootROM 能进入官方 USB 下载路径，此路径与 Linux 的 USB gadget 独立。启动介质选择和下载 loader 参见 [嘉楠硬件设计指南](https://www.kendryte.com/k230/en/main/00_hardware/K230_Hardware_Design_Guide.html)。

eMMC 镜像中两份 SPL 位于字节偏移 `0x00100000` 和 `0x00180000`。SPL 的链接地址 `0x80300000` 位于 K230 SRAM。CPU 进入 SPL 后，板级代码按 LPDDR4 参数初始化 DDR 控制器和 PHY，通过训练建立读写时序，获得可靠内存后加载完整 U-Boot。串口看到训练失败时先查板型、供电、时钟、内存配置，再检查后续启动文件。此板使用 `CONFIG_CANMV_DONGSHANPI_LPDDR4_2667=y`，此前日志看到约 2660 速率及 1 GiB DRAM。 [U-Boot SPL 基本机制](https://docs.u-boot.org/en/v2022.10/develop/spl.html)

## U-Boot 既可以加载文件，也可以查看状态

U-Boot 2022.10 初始化所需设备并读取环境。这个镜像的 `bootcmd` 执行 `run blinux`，依次从第一引导分区读入三个文件。固定构建中的文件名和地址如下。

| 存储内容 | 载入到 DRAM | 怎样检查 |
| --- | --- | --- |
| `fw_jump_add_uboot_head.bin` | `0x03000000`，legacy image 装载/入口字段是 0 | `iminfo 0x03000000` 查看 U-Boot 头 |
| `Image` | `0x00200000` | 宿主机核对文件与构建产物，观察 U-Boot 加载长度 |
| `k.dtb` | `0x02200000` | `fdt addr 0x02200000` 后用 `fdt header` 或 `fdt print /chosen` |

这里介质中完整 U-Boot 的 **偏移**也恰好为 `0x00200000`。用「相对于介质起点」和「CPU 能取数的物理位置」区分。U-Boot 读完后执行 `bootm 0x03000000 - 0x02200000`，短横线表示无 initrd。U-Boot 可以重定位 DTB，记录 OpenSBI 的 `Next Arg1` 来知道下一阶段实际拿到的地址。 [bootm 参数](https://docs.u-boot.org/en/stable/usage/cmd/bootm.html)

## OpenSBI 到内核第一条指令

FW_JUMP 按配置找到 Linux 入口，建立 M-mode 平台服务和访问限制，然后进入 S-mode。Linux 的 `a0` 是启动 hart ID，`a1` 是 FDT 物理地址，`satp=0`，RV64 启动内核要求 `Image` 起始地址满足 2 MiB 对齐。记住三个要核对的范围，Linux 镜像、DTB 和固件保留范围；放置错误会导致碰撞或入口报错。SBI 扩展以 OpenSBI 启动日志为准。 [OpenSBI FW_JUMP](https://github.com/riscv-software-src/opensbi/blob/v1.4/docs/firmware/fw_jump.md) · [Linux RISC-V 启动约定](https://www.kernel.org/doc/html/v6.6/riscv/boot.html)

内核的 `arch/riscv/kernel/head.S` 布置早期执行环境，并用 `setup_vm()` 构建能支撑早期地址切换的页表；切换 `satp` 后继续完成地址空间与物理内存管理。`start_kernel()` 启动更通用的初始化，解析启动参数和 DT，执行 initcall 和驱动匹配。MMC/EXT4 就绪才挂载 `/dev/mmcblk0p2`。内核尝试运行 init，Buildroot 的脚本启动 `S31canaan_isp`，视频应用随后可从用户空间启动。 [本仓库的源码定位、偏移表和排查命令](https://github.com/Rongkangqi/k230_linux_rust/blob/main/docs/boot-c908.md)

## 定位到交接点再改东西

本板一次正常重启的 [实际 UART0 日志与逐行解释](17-AIMaix-Wiring-and-First-Boot) 可以和下面的故障表交叉查看。

| 观察到的最后阶段 | 先检查哪份输入 |
| --- | --- |
| 没有 SPL 日志 | 启动模式、连接方向、电平、复位、电源与镜像中的 SPL |
| 有 SPL，卡在 DDR | 内存颗粒、板型、训练结果和引导使用的 DRAM 参数 |
| 能进 U-Boot，无法加载 | eMMC 编号、MBR、分区、路径、镜像类型 |
| OpenSBI 有输出，内核无输出 | 入口地址、CPU 模式、DTB、`earlycon=sbi` 和 `console=ttyS0,115200` |
| 内核启动到 rootfs 后报错 | 根盘是否枚举、分区号、ext4、root 参数、init |
| 已登录，外设无功能 | DTB 节点、时钟/电源、driver probe 和用户服务 |

练习是在 U-Boot 读取文件列表、在 Linux 读取 `/proc/cmdline`、在宿主机用 `fdtget` 查看 DTB。用三者整理出一张从介质偏移到 CPU 入口的交接表。

## 读懂整条启动链的输入和输出

| 交接 | 接收方需要什么 | 在当前镜像里找哪项证据 |
| --- | --- | --- |
| ROM → SPL | 介质能读到正确的启动程序，片上 SRAM 可用 | 两份 SPL 的偏移，串口是否出现 SPL 和内存训练 |
| SPL → U-Boot | DRAM 已可靠读写，完整 U-Boot 已放到可执行内存 | SPL 训练状态、U-Boot 版本、DRAM 容量 |
| U-Boot → OpenSBI | 固件头有效，固件与 Linux、DTB 内存区间互不冲突 | `printenv blinux`、三个文件读入的地址和大小 |
| OpenSBI → Linux | 下一阶段的物理入口地址、S-mode、hart ID、FDT 指针 | OpenSBI 1.4 日志的 `Next Address`、`Next Arg1`、`Next Mode` |
| Linux → PID 1 | 内核有可用的 MMC/ext4 路径，根文件系统中有可执行 init | `/proc/cmdline`、MMC 分区枚举、ext4 挂载日志、`/proc/1/comm` |

## 用文件偏移和执行地址推一次启动

![eMMC 原始镜像偏移中的 SPL、U-Boot、引导分区与根分区，以及三个引导文件的 DRAM 地址](./images/boot-address-spaces.png)

本项目的镜像布局从 `0x00400000` 开始是引导分区，从 `0x08000000` 开始是根分区。U-Boot 前者读取 `Image`、`k.dtb`、含 legacy header 的 OpenSBI。可用 Linux 主机的 `fdisk -l sysimage-sdcard.img` 查看分区起始扇区。把起始扇区乘以镜像报告的扇区字节数，可与打包配置对照。SPL、U-Boot 和环境位于更早的原始镜像区，通常用打包脚本和串口日志来核对。 [镜像偏移表与源码路径](https://github.com/Rongkangqi/k230_linux_rust/blob/e3015258371b5d04bb6d0a9b81d23084689c1ccb/docs/boot-c908.md)

`ext4load` 把分区内文件复制到指定的 DRAM 地址，并更新该次的 `filesize`。`bootm` 读取带头的 OpenSBI 镜像并处理启动参数。引用 `Next Arg1` 时要取启动当次的实际值，因为 U-Boot 可移动 DTB。检查内存重叠时对每份产物列出半开区间 `[起地址, 起地址 + 载入字节数)`，再与 OpenSBI、U-Boot 存活区域和设备树保留区核对。只看三个文件的起始地址会漏掉过长的镜像。

```text
K230# printenv bootcmd blinux mmc_boot_dev_num
K230# mmc list
K230# part list mmc 0
K230# ext4ls mmc 0:1 /
```

这些命令用于读证据。设备号按 `mmc list` 输出调整。想检查加载后的 DTB，先确保从该引导分区加载了正确文件，再执行 `fdt addr 0x02200000` 和 `fdt print /chosen`。查看完成后用原启动命令继续。

## 内核入口至根文件系统的两个阶段

1. `arch/riscv/kernel/head.S` 是启动入口。`setup_vm()` 准备早期映射，此时物理内存布局和最终线性映射尚在建立中。启用虚拟地址后，`setup_vm_final()` 等流程设置运行期映射并处理保留内存。
2. `start_kernel()` 准备内存、时钟、中断与调度。initcall 注册平台驱动，驱动探测到 MMC 主机、卡和分区后，内核才能尝试挂载指定的 ext4 根。PID 1 启动后再执行板级服务脚本。 [固定版本的 Linux 入口](https://github.com/ruyisdk/linux-xuantie-kernel/blob/7d4e1f444f461dbe3833bd99a4640e7b6c2cd529/arch/riscv/kernel/head.S)

```sh
cat /proc/cmdline
awk '$2 == "/" {print}' /proc/mounts
cat /proc/1/comm
dmesg | grep -E 'Kernel command line|mmcblk|EXT4-fs|Run .*init'
```

如果看到 `waiting for root device`，先确认内核已发现 `mmcblk0` 和分区，再检查引导参数的根分区号。若 OpenSBI 说即将进入 S-mode 但完全没有内核输出，先验证 DTB 指针、内核入口与早期串口参数。两种症状发生在不同阶段，可用是否已出现 Linux 的 `Kernel command line` 作为分界。
