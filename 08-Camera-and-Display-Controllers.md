# 摄像头与屏幕的控制器

## 摄像头的三条并行路径

- **控制**：3.3 V、PWDN、24 MHz 模组时钟与 I²C0 的寄存器配置。芯片 ID 成功后，用 vendor sensor mode 配置分辨率、曝光、增益、帧长、lane 和 stream-on。
- **像素**：RAW 像素经 MIPI CSI-2 D-PHY 到 CSI0（`0x90009800`），再进入 VICAP/VVCAM 和 ISP（`0x90000000`）。CSI 包里有数据类型、虚拟通道及帧/行边界。核对 sensor lane 顺序、clock lane、数据速率、VC 与 RAW 位深。错误纠正/CRC、接收超时和帧边界异常要与上游实际波形对照。
- **输出**：ISP 做 Bayer 处理、曝光/增益统计、颜色和裁剪/缩放，VVCAM 将像素缓冲送到 `/dev/video2`。本机请求 640×360 BG3P，校验 `VIDIOC_G_FMT`、`sizeimage`、`bytesperline`；报告 `691200` bytes 的连续三平面 RGB。若扩展到其他格式或 stride，需要明确平面长度、偏移和对齐。

V4L2 streaming 的典型顺序为 `S_FMT → REQBUFS → mmap → QBUF → STREAMON → poll → DQBUF → QBUF`。缓冲归给设备前复制或通过 DMA-BUF 与同步明确寿命。本轮重构拆出了采集对象，新 `camera-probe` 能在不加载模型、不占用 DRM 的情况下读取帧并输出字节数和校验。 [Linux V4L2 streaming](https://docs.kernel.org/6.6/userspace-api/media/v4l/mmap.html)

## 看到画面之前的屏幕交接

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
