# 从按电源到运行 Linux

这章把每个阶段视为一份交接。找出它从哪里取指、依赖什么资源、把控制权交给谁、传递什么参数。串口上的阶段名用于把日志对应到源码。

## BootROM 与 SPL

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

| 观察到的最后阶段 | 先检查哪份输入 |
| --- | --- |
| 没有 SPL 日志 | 启动模式、连接方向、电平、复位、电源与镜像中的 SPL |
| 有 SPL，卡在 DDR | 内存颗粒、板型、训练结果和引导使用的 DRAM 参数 |
| 能进 U-Boot，无法加载 | eMMC 编号、MBR、分区、路径、镜像类型 |
| OpenSBI 有输出，内核无输出 | 入口地址、CPU 模式、DTB、`earlycon=sbi` 和 `console=ttyS0,115200` |
| 内核启动到 rootfs 后报错 | 根盘是否枚举、分区号、ext4、root 参数、init |
| 已登录，外设无功能 | DTB 节点、时钟/电源、driver probe 和用户服务 |

练习是在 U-Boot 读取文件列表、在 Linux 读取 `/proc/cmdline`、在宿主机用 `fdtget` 查看 DTB。用三者整理出一张从介质偏移到 CPU 入口的交接表。
