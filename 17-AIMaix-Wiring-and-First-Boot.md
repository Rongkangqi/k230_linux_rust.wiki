# 拿着 AIMaix 接好相机、屏幕和 UART0

本页适用于 DshanPI AIMaix V1.0 底板和 DongshanPi K230 LPDDR4 核心板。相机是 GC2093，屏幕是 AML020T，本机音频采集使用板载 MIC1。顺序是**断电接排线 → 连接 UART0 并开始记录 → 上电 → 分段验证相机、屏幕和麦克风**。

## 1. 先在实物上认四个位置

![百问网 AIMaix 正反面定位图，标有 MIPI CSI、MIPI DSI、USB0 和板载 MIC](https://eai.100ask.net/assets/images/image-20260605171745268-8d188f3016a41f7255338af491f21ffe.png)

以图中朝向为准。左图扬声器下方带 `MIPI CSI` 丝印的 22 针座是摄像头 **J1**，板边的 **USB0** 是供电、USB 数据以及 UART0 旁带信号出入口。右图靠核心板外侧的竖向座为 **P1 MIPI DSI**，右上方标着 **MIC** 的器件对应底板 **MIC1**。实物的接口编号有 PCB 丝印和原理图两套称呼，底板 USB0 在原理图中的连接器位号是 `USB1`。左图三针接口标为 UART2，Linux 启动日志按本章的 UART0 路径接。 [百问网原厂板卡正反面定位图](https://eai.100ask.net/CanaanK230/part1/Introductionhardwareresources/#dshanpi-aimaix)

| 你要连接的东西 | 板上位置 | 要先核对的项目 |
| --- | --- | --- |
| GC2093 模组 | J1 MIPI CSI，22 针 | 1 脚方向、触点、3.3 V 模组供电 |
| AML020T 屏及匹配转接板 | P1 MIPI DSI，30 针底板座 | 底板与屏端的针序、接触面，5 V/3.3 V 分组 |
| PC 启动串口 | PCB 上 USB0，原理图 USB1 | 配套 Type‑C SBU 串口转接板、UART0、115200 8N1 |
| 板载麦克风 | MIC1，原厂图中的 MIC 拾音器件 | ALSA 声卡名 `K230I2SINNO`，MIC1 随底板供电 |

## 2. 断电接 GC2093 到 J1

先拔掉板上的 USB 供电，在 J1 处打开锁扣。对齐排线的 1 脚和插座触点，平直插到底，再扣回锁扣。百问网配套相机的插装图中，插入 J1 的一端是蓝色补强片朝上、金属触点朝下。换过排线或小板时，以实物触点面和第 1 脚标记为准。 [原厂摄像头排线插装图](https://eai.100ask.net/CanaanK230/part1/DshanPI_AIMaix-quickstart/#连接摄像头)

![J1 按针号标出 GC2093 的供电、I²C、PWDN、复位及 CSI0 的 CLK、D0、D1](./images/aimaix-gc2093-j1.png)

- **J1-1** 供给模组 `VDD_3V3`。**J1-2 SDA** 到核心板 GPIO49，**J1-3 SCL** 到 GPIO48。底板图中 R5/R6 的上拉供电经 R8 接 `CORE_1V8`，R9 的 3.3 V 选件标注未装。查 SCL/SDA 电平时先看上拉装配和实际空闲电压。
- **J1-5 CAM_RST** 经过未装的 R7，**J1-6 CAM_PWDN** 接 GPIO11。此镜像解除 power-down 后 GPIO11 为高。实测模组自带 24 MHz，板级软件关闭芯片提供的相机 MCLK。
- 当前模式是 **CSI0 两个数据 lane**，用 **14/15** 时钟对、**17/18** D1 和 **20/21** D0，各对的 P/N 见图。J1 也有 D2、D3 的布线，可按图核对底板资源。

上电后用 `gc2093-probe` 做第一项检查。这块模组的 Linux 7 位地址是 `0x7E`，芯片 ID 应是 `0x2093`。I²C 读通后，再用 V4L2 单独验证像素采集。[GC2093 的地址字节和 IRQ 路径](04-I2C-Rust)

## 3. 断电接 AML020T 到 P1

在原厂板图的另一面找 P1，打开锁扣，用与屏模组匹配的排线或转接板连接。先分别核对 **底板端 P1** 和 **屏端/转接板端** 的 1 脚、触点朝向和供电。AIMaix 原理图第 5 页在 P1 旁注明与转接板接口镜像，据此确认两端的映射。 [原厂屏幕排线插装图](https://eai.100ask.net/CanaanK230/part1/DshanPI_AIMaix-quickstart/#连接显示屏)

![P1 30 针显示座，标出两条 DSI 数据 lane、时钟、LCD_RESET、LCD_PWM、5V、3.3V 和触控](./images/aimaix-aml020t-p1.png)

| 底板 P1 针号 | 用途 |
| --- | --- |
| 2/3、5/6、8/9 | DSI 时钟、D0、D1，各对顺序是 N/P |
| 17/18 | LCD_RESET 与 LCD_PWM。底板图把 LCD_RST、LCD_PWM 分别引自 GPIO22、GPIO25 |
| 19–21、23–25 | 两组电源，分别为 `VDD_5V` 和 `VDD_3V3` |
| 26–29 | 触控 I²C、触控中断和复位，独立于像素链路 |

本镜像用 480×360、两条 DSI 数据 lane、480 Mbps/lane 与 10 MHz LP 配置。看见背光亮后，下一项检查是 DSI connector 模式和活动的 DRM framebuffer。底板 P1 的供电组以图为准，面板模组具体供电要由匹配的屏端/转接板设计决定。 [AML020T 驱动与上板记录](https://github.com/Rongkangqi/k230_linux_rust/blob/main/docs/rust-media.md)

## 4. 接 UART0，抓从重启开始的日志

把配套 Type‑C 转 UART 转接板接到板上的 USB0。原理图 `USB1 A8/SBU1` 接 `UART0_TX`，`B8/SBU2` 接 `UART0_RX`，经核心板 CN2-39 / CN2-38 分别到 GPIO38 / GPIO39。USB‑TTL 的 RX 接板 TX，TX 接板 RX，GND 共地。接之前核对转接器的输入输出逻辑电平与板侧信号，TTL 排针只接 TX、RX、GND。使用配套 USB 供电，保留 USB 数据通路时按转接板的 USB 透传说明接线。 [百问网 UART0 转接实物与接线说明](https://eai.100ask.net/CanaanK230/part1/DshanPI_AIMaix-quickstart/#使用type-c访问uart0串口)

![UART0 的 USB0 SBU 引脚与 USB-TTL 交叉接线，以及板载 MIC1 经核心板 codec 的路径](./images/aimaix-uart0-mic1.png)

1. 在 Windows 设备管理器找到 USB‑TTL 对应的 COM 号。设为 **115200、8 数据位、无校验、1 停止位、关闭硬件流控**。
2. 在终端打开日志记录，再上电或正常重启。本次使用 COM9，在接收端已打开时通过 Linux 正常重启，按时间收集板子的 UART0 输出。
3. 先找 `U-Boot SPL` 和 `lpddr4 2660`，再找 `DRAM: 1 GiB`、OpenSBI 和 Linux。看到 `VFS: Mounted root` 及 `Run /sbin/init` 后，可以继续查 ADB 和应用。若要只监听启动日志，可以先接板 TX → 适配器 RX 与 GND，确认后再接 TX 回路。

![2026 年 12 月 6 日真机 UART0 日志摘录，包含 SPL、LPDDR4、OpenSBI、Linux 根分区和 PID 1](./images/aimaix-uart0-boot-excerpt.png)

| 你看到的真实输出 | 此时可以确认 |
| --- | --- |
| `U-Boot SPL 2022.10`，随后 `lpddr4 2660` | 已执行 SPL，开始 LPDDR4 初始化 |
| `U-Boot 2022.10` 与 `DRAM: 1 GiB` | 完整 U-Boot 可以使用 DRAM，并从引导分区开始加载 |
| `Domain0 Next Address … 0x200000`，`Next Arg1 … 0x2200000`，`Next Mode … S-mode` | OpenSBI 即将把 Linux 入口、FDT 指针和 CPU 特权级交给下一阶段 |
| `mmcblk0: p1 p2`、`VFS: Mounted root (ext4 filesystem)`、`Run /sbin/init` | Linux 枚举了分区，挂载根文件系统并开始启动用户态 |

日志中 U-Boot 还打印了一次 `Loading Device Tree to 0x0a0ee000`，OpenSBI 随后报告交给 Linux 的实际参数为 `0x02200000`。排查内核入口时以阶段交接值为准。串口只看到乱码时，优先核对波特率、电平、TX/RX 和共地；完全没有字符时，先核对 COM 端口、供电、转接板的板端接口和日志是否在重启前已打开。 [实际 UART0 日志摘录](./evidence/aimaix-uart0-reboot-2026-12-06.txt) · [BootROM 到 PID 1 的详细解释](02-Boot-Chain)

## 5. 验收相机、屏幕和板载麦克风

在板端 Linux shell 运行。若已有预览占用相机或 DRM，先从原终端退出自己的预览，再按下列顺序走一遍。

```sh
gc2093-probe
k230-yolov8 camera-probe 2 8
cat /sys/class/drm/card0-DSI-1/status
cat /sys/class/drm/card0-DSI-1/modes
cd /root/app/object_detect_yolov8n
k230-yolov8 live ./yolov8n_320.kmodel 2 0 30
```

1. **相机**先看 `0x2093`，再看连续帧输出。此镜像的 `video2` 是 640×360 采集路径，实测每帧 691200 字节。
2. **屏幕**查 DSI `connected` 与 `480x360`，再执行模型预览。命令最后的 `30` 表示跑 30 帧后退出，改为 `0` 可持续预览。另一个终端可读 `/sys/kernel/debug/dri/0/state` 确认 CRTC 活动及 FB 轮换，若未挂载 debugfs，由 root 先挂载。
3. **麦克风**在原厂定位图找 MIC。它由底板 3.3 V 供电，MIC1 的输出与参考经耦合到核心板的 `CN2-57 MIC_L_P` 和 `CN2-58 MIC_L_N`。录音走片内 codec 和 ALSA 的 `K230I2SINNO`。用下列命令采两秒用于本地试音。

```sh
cat /proc/asound/cards
arecord -D hw:CARD=K230I2SINNO,DEV=0 -r 48000 -c 2 -f S16_LE -d 2 -t wav /tmp/aimaix-mic1.wav
ls -l /tmp/aimaix-mic1.wav
```

**2026-12-06 重启后的实测。** `0x7E` 读回 `0x2093`，GC2093 独立采集 120 帧，120 个帧校验值均不同。320 模型呈现 900 帧，640 模型呈现 60 帧。DRM 活动 framebuffer 在 `57`、`58` 间轮换。结束后已恢复 320 模型持续预览，并再次读回相机 ID。这里用板端日志记录预览，现场可直接观察画面和检测框。 [实际预览与恢复日志](./evidence/aimaix-yolov8-preview-2026-12-06.txt) · [音频采集与 DMA 验证](15-I2S-Codec-PDM-and-ADC)

### 本页使用的原理图

- `DshanPI_AIMaix_V1.0.pdf` 第 1 页 USB OTG、第 4 页 MIPI CSI、第 5 页 MIPI DSI、第 6 页 INTERFACE、第 8 页 AUDIO。
- `DshanPI_K230-LPDDR4-Core_v1.0_SCH.pdf` 第 1 页 K230 与 codec、第 5 页 BTB 连接器和 I/O 网名。
