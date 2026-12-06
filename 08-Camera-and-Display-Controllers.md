# 摄像头与屏幕的控制器

## 摄像头的三条并行路径

- **控制**：3.3 V、PWDN、24 MHz 模组时钟与 I²C0 的寄存器配置。芯片 ID 成功后，用 vendor sensor mode 配置分辨率、曝光、增益、帧长、lane 和 stream-on。
- **像素**：RAW 像素经 MIPI CSI-2 D-PHY 到 CSI0（`0x90009800`），再进入 VICAP/VVCAM 和 ISP（`0x90000000`）。CSI 包里有数据类型、虚拟通道及帧/行边界。核对 sensor lane 顺序、clock lane、数据速率、VC 与 RAW 位深。错误纠正/CRC、接收超时和帧边界异常要与上游实际波形对照。
- **输出**：ISP 做 Bayer 处理、曝光/增益统计、颜色和裁剪/缩放，VVCAM 将像素缓冲送到 `/dev/video2`。本机请求 640×360 BG3P，校验 `VIDIOC_G_FMT`、`sizeimage`、`bytesperline`；报告 `691200` bytes 的连续三平面 RGB。若扩展到其他格式或 stride，需要明确平面长度、偏移和对齐。

V4L2 streaming 的典型顺序为 `S_FMT → REQBUFS → mmap → QBUF → STREAMON → poll → DQBUF → QBUF`。缓冲归给设备前复制或通过 DMA-BUF 与同步明确寿命。本轮重构拆出了采集对象，新 `camera-probe` 能在不加载模型、不占用 DRM 的情况下读取帧并输出字节数和校验。 [Linux V4L2 streaming](https://docs.kernel.org/6.6/userspace-api/media/v4l/mmap.html)

## 看到画面之前的屏幕交接

![DCS 控制通路与 framebuffer、VO、DSI 高速像素通路的对照](./images/drm-dsi-layers.png)

VO（`0x90840000`）负责从 framebuffer 读像素、合成 plane 和生成显示时序。DSI（`0x90850000`）提供 DSI host 和 PHY，AML020T panel 提供供电/复位、DCS 序列以及视频模式的时序。底板是两 lane，实测 480×360，板级要求 480 Mbps/lane、10 MHz LP；这些参数对应该面板、时序和 PLL 设定。上电和背光只说明面板电源路径有响应，图像需要 VO plane、CRTC、connector 和有效的 DSI 数据。

DRM/KMS 应先确认 connector 已枚举且有 480×360 mode，检查 plane 支持的格式、stride 及映射长度。程序用两个 ARGB8888 buffer 交替提交，检查 cache 同步与 vblank 后再复用。黑场诊断走 `screen-init`，使用独立 NV12 plane。驱动方面保留 SDK 的 Canaan DRM 与 panel 绑定。 [DRM/KMS 文档](https://docs.kernel.org/6.6/gpu/drm-kms.html)

| 要单独定位的阶段 | 入口 |
| --- | --- |
| I²C 与传感器 ID | `gc2093-probe`、I²C0 中断计数 |
| 像素采集而无需 KPU/屏幕 | `k230-yolov8 camera-probe 2 3` |
| 屏幕初始化而无需相机 | `k230-yolov8 screen-init 0`、DRM mode |
| 相机到屏幕及 AI | `k230-yolov8 live yolov8n_320.kmodel 2 0 30` |
| 连续输出 | `/sys/kernel/debug/dri/0/state` 下 active CRTC 与轮换的 FB ID |

摄像头、显示和推理应用层分别有采集对象、显示输出对象和 nncase 模型。内核的 [Rust 采集队列、DMA 登记及 VO 翻页](11-VVCAM-DMA-and-VO-Page-Flips)衔接 [GC2093、CSI 和 AML020T 的 Rust 媒体驱动](10-Rust-Media-Drivers)。Linux VB2、ISP 调校和 DRM 对象注册仍使用 SDK 框架。

[驱动迁移专题](10-Rust-Media-Drivers)跟踪 GC2093 Rust 寄存器 I/O、CSI/VVCAM 的 D-PHY 与路由，以及 AML020T DCS 与 DSI 发送的独立烧录验证。

在 I²C0 IRQ 镜像上，独立采集的 3 帧字节数均为 `691200`，内容校验值均不同。黑场命令返回 0，模式为 480×360。持续预览时活动 framebuffer 为 `57/58`；同一时间读取 GC2093 ID 的 8 次组合操作均成功。 [构建和真机结果](https://github.com/Rongkangqi/k230_linux_rust/blob/main/docs/rust-i2c0.md)

## 先理解 CSI 每一层看到什么

| 位置 | 看见的数据与状态 | 出错时常出现的现象 |
| --- | --- | --- |
| 传感器 | 输出模式、曝光行数、时钟、帧间隔和 MIPI 通道配置 | ID 可以读，stream-on 后没有帧或帧频异常 |
| D-PHY | 差分 LP/HS 状态、时钟与数据 lane | 高速切换或时序异常，间歇丢帧 |
| CSI-2 | 包类型、虚拟通道、行/帧标识、长包数据 | RAW 位深不匹配，CRC/ECC 错误或无有效 Frame End |
| VICAP 和 ISP | 输入选择、裁剪与格式，硬件有可写的缓冲才完成一帧 | 路由错误、V4L2 队列空、输入有信号但输出冻结 |
| V4L2 应用 | 像素格式、长度、序号、时间戳和缓冲索引 | 通道交换、图像错行、错误复用仍被设备写入的缓冲 |

给多 lane 相机换模组时，先核对原理图上的时钟对、各差分对极性和连接器位置，再照模式表检查数据速率、类型和 VC。数据接收后，ISP 的去马赛克要用正确的 Bayer 排列。即使画面每帧都变化，错误排列也可能稳定地得到错误颜色。固定已知颜色和可重复光源能区分接线、电气和算法配置问题。

## 逐层解释 DRM 的四个对象

- **Framebuffer** 描述一块图像的 DMA 存储、宽高、像素格式和每平面 pitch。
- **Plane** 说明在哪个区域取 framebuffer 的像素，缩放后放在屏幕哪个位置。
- **CRTC** 对活动 plane 进行组合并生成行、帧时序。Vblank 发生在活动帧之间，为翻页和安全复用提供时机。
- **Connector** 表示显示输出和可用模式，DSI host 和 panel 一侧还负责封包、PHY、复位和命令。

480×360 是活跃区域的宽高。视频模式还包含同步与前后沿，完整像素时钟关系为 `像素时钟 ≈ htotal × vtotal × 刷新率`。每 lane 的 480 Mbps 是串行链路速率，10 MHz 是本板 LP 命令时钟配置，三者用途不同。更换面板要重新查其时序和 DSI 模式，不能只改活跃宽高。[AML020T 分轮迁移](10-Rust-Media-Drivers)

## 从同一个症状向两边隔离

如果屏幕亮而没图，先独立测试面板模式和活动 CRTC，再单独验证摄像头出帧。已有帧且应用报告提交失败时查 DRM master、plane 能力和格式；提交成功但画面不刷新时观察 vblank、活动 FB ID 和真实屏幕变化。若有画面但颜色/行位置错误，检查 FourCC、plane offset、pitch、ARGB8888 像素布局和从相机平面到绘制缓冲的转换。 [VVCAM 与 VO 缓冲所有权](11-VVCAM-DMA-and-VO-Page-Flips)
