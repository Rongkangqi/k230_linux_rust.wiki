# 第一次连接开发板

## 先认识桌上的几样东西

![主机、K230 和 AIMaix 的连接，以及 UART、USB 下载和 Linux ADB 三种入口](./images/bench-connections.png)

- **SoC** 是 K230 芯片，把 CPU、DDR 控制器、UART、I²C、摄像头接收器等放在同一颗芯片里。
- **核心板** 把 SoC、内存、供电等做成一个有连接器的模块。这里是 DongshanPi K230 LPDDR4，内存型号决定 SPL 中要使用的初始化参数。
- **底板** 把核心板引脚接到电源、USB、串口和摄像头连接器。AIMaix 的引脚分配要跟核心板原理图一起读。
- **镜像** 是写到 eMMC 或 SD 的一组字节，开头包含固件和分区表，后面封装内核、设备树和根文件系统。
- **UART** 是板子运行每一阶段时最简单的输出接口。USB 下载端口用于识别 BootROM 和写镜像。ADB 或 SSH 需要 Linux 和相关服务已经起来。

## 先建立不会丢的基线

拿着 AIMaix 找终端串口时，按 [板卡位置、排线针序和 UART0 实物路径](17-AIMaix-Wiring-and-First-Boot) 接到板上的 USB0。也可以用该页的日志摘录识别 SPL、OpenSBI 和 Linux 的输出。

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

## 第一次上电时怎么观察

| 手边的接口 | 什么时候应当可用 | 最小实验 |
| --- | --- | --- |
| UART | 串口初始化以后，常见最早输出来自 SPL | 从上电前开始记录，标记 DDR、U-Boot、OpenSBI 和 Linux 第一次出现的位置 |
| USB 下载 | BootROM 处于下载模式且主机正确枚举设备时 | 只确认下载器识别的端口和介质，写入前核对板型和镜像 SHA-256 |
| USB ADB | Linux、USB gadget 与 adbd 均起来以后 | Windows 执行 `adb devices`，进入 `adb shell` 后读 `/proc/cmdline` |
| MIPI 屏幕 | 供电、复位、DSI 初始化和扫描各自完成时 | 先记背光有没有亮，再独立记录 connector 模式、活动 CRTC 和应用提交帧数 |

串口没有打印时，建议把问题拆成四个可观察环节。主机是否选对 COM 口，板上 TX 有没有电平变化，解码是否稳定，输出中最后一个可识别阶段是什么。只有可读串口输出时，才能凭日志定位到固件代码。在有波形但全是乱码的情况下，先核对电平、波特率及共地。

## 给镜像和硬件建立身份

1. 从核心板和底板丝印记录板名及版本。从实际配件记录 GC2093 模组和 AML020T，标出电源、串口、USB 下载线分别接在哪个端口。
2. 在主机执行 `Get-FileHash <镜像路径> -Algorithm SHA256`，或在 WSL 执行 `sha256sum sysimage-sdcard.img`。把产物名、SHA-256、SDK 提交、板级补丁和所选配置一起记录。
3. 进 Linux 后执行下面的只读检查。`/proc/cmdline` 显示请求挂载的根设备，`/proc/mounts` 显示已经挂载的根设备和文件系统。

```sh
tr -d '\000' < /proc/device-tree/model
printf '\n'
uname -r
cat /proc/cmdline
awk '$2 == "/" {print $1, $2, $3}' /proc/mounts
ls -l /sys/class/i2c-adapter/ /sys/class/video4linux/ /sys/class/drm/
```

实测配置的根设备是 `/dev/mmcblk0p2`，文件系统是 ext4。若从别的镜像或介质启动，这些值可以变化。实验记录写实际输出。这样遇到相似现象时，能先区分板型、镜像和驱动版本是否相同。

## 启动后把外设分三步验收

1. **控制通路**。执行 `gc2093-probe`，记录 GC2093 的 ID 与 I²C0 中断。I²C 读通说明传感器寄存器可访问。
2. **像素通路**。按本文件前面的方法定位视频节点。使用本项目的 `k230-yolov8 camera-probe 2 3`，用帧长度和各帧的校验值判断采集是否向前推进。
3. **显示通路**。确认与 `card0-DSI-1` 对应的输出模式，观察 YOLOv8 的帧数与活动 framebuffer。物理屏幕可见画面也单独记录。若已有应用在显示，先在它的终端正常退出，再启动独立测试。

从这些证据出发读启动交接、I²C 和整条图像链会更清楚。[BootROM 到 Linux](02-Boot-Chain) · [第一次读 GC2093 ID](04-I2C-Rust) · [相机到屏幕](05-Camera-to-Display)
