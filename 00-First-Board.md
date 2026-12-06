# 第一次连接开发板

## 先认识桌上的几样东西

- **SoC** 是 K230 芯片，把 CPU、DDR 控制器、UART、I²C、摄像头接收器等放在同一颗芯片里。
- **核心板** 把 SoC、内存、供电等做成一个有连接器的模块。这里是 DongshanPi K230 LPDDR4，内存型号决定 SPL 中要使用的初始化参数。
- **底板** 把核心板引脚接到电源、USB、串口和摄像头连接器。AIMaix 的引脚分配要跟核心板原理图一起读。
- **镜像** 是写到 eMMC 或 SD 的一组字节，开头包含固件和分区表，后面封装内核、设备树和根文件系统。
- **UART** 是板子运行每一阶段时最简单的输出接口。USB 下载端口用于识别 BootROM 和写镜像。ADB 或 SSH 需要 Linux 和相关服务已经起来。

## 先建立不会丢的基线

确认 USB 转 TTL 的电平符合板上 UART 接口规范。断电时把适配器 TX 接板 RX、适配器 RX 接板 TX、两侧 GND 相连。板子用原设计的电源供电。主机串口设为 115200、8 数据位、无校验、1 停止位，关闭硬件流控。抓取从上电开始的日志。本项目实测 UART0 用此参数，Windows 中的 COM 号码取决于电脑。

上电后，若能在 U-Boot 倒计时停止，执行以下只读命令。开始前看屏幕中实际 U-Boot 提示符，并核对 `mmc list` 的设备号。

```text
version
printenv bootcmd blinux mmc_boot_dev_num
mmc list
ext4ls mmc 0:1 /
```

从正常 Linux shell 采集基础台账。

```sh
tr '\000' '\n' < /proc/device-tree/model
uname -a
cat /proc/cmdline
cat /proc/cpuinfo
cat /sys/devices/system/cpu/online
cat /proc/partitions
cat /sys/class/i2c-adapter/i2c-0/name
dmesg | grep -E 'OpenSBI|mmc|EXT4|gc2093|drm'
```

把原镜像、SHA-256、串口日志、核心板及底板版本放在同一次实验记录里。学驱动时，优先保留一份能够从已知介质启动的基线。看到挂载和登录以后才验证摄像头，先找到 `/dev/video*` 和 DRM connector，再跑应用。

## 读原理图的最短路径

从摄像头连接器开始，按网络名向后找，逐步记录「连接器脚号 → 底板网络名 → 核心板连接器脚号 → SoC pad → pad 的 IOMUX 功能」。例如 AIMaix GC2093 的 SCL/SDA 到 GPIO48/49，可复用成 I²C0；此处的 GPIO 编号也用于标记芯片的引脚。用电气工具检查排线方向、实际供电、空闲电平和时序。

| 文档 | 解决的问题 |
| --- | --- |
| 原理图 | 这块板把哪个引脚接到了哪里，R7 等元件是否装配 |
| 数据手册 | 芯片有哪些接口，支持什么电压、频率、驱动能力 |
| TRM | 控制器寄存器、字段与状态机如何操作 |
| Linux binding 和 DTS | 内核接收哪些资源、编号和连接关系 |
| 实际 DTB、日志、波形 | 编译和硬件真实采用了哪份配置 |

练习时找三个可以客观核对的事实，例如 Linux 根分区、内核版本、I²C0 的 adapter 名。写出哪条命令产出哪条证据，再对照 [实际镜像的设备树索引](https://github.com/Rongkangqi/k230_linux_rust/blob/main/docs/aimaix-dtb.md)。
