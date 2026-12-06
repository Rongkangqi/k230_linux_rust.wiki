# GC2093、CSI/VVCAM 和 AML020T 的两轮 Rust 迁移

[构建与实测记录](https://github.com/Rongkangqi/k230_linux_rust/blob/main/docs/rust-media.md)保留了两轮镜像的 SHA-256、入板日志和回归命令。在同一块 DongshanPi LPDDR4 + AIMaix 上先验证摄像头，再换入 Rust 显示路径，便于把故障定位到刚改动的一层。

## 第一轮 · 从传感器到 VVCAM/CSI

- GC2093 在这版 SDK 是 ISP 服务加载的 `libvvcam.so` 传感器插件。Rust `probe` 从 `0x7e` 开始识别芯片 ID。每次读寄存器在同一个 Linux `I2C_RDWR` 中提交写索引、重复起始和读数据；写寄存器用包含目标地址的单消息。地址和事务一并交给内核，多个传感器访问时不会依赖文件描述符上的隐式 I²C 地址。Mode table、曝光/增益策略和插件回调注册仍来自 SDK。
- `vvcam_mipi.ko` 中的 Rust 按原版顺序写 D-PHY test clock、enable、地址、数据与延时。CSI0/CSI1/CSI2 仍使用各自的寄存器窗口。C 桥负责 Linux 模块生命周期与 MMIO accessor；CSI→DVP 路由由 Rust 更新目标 3 位字段，C 在全局锁下完成读改写，保留其他端口字段。
- 先看 `gc2093: Rust probe ok` 与 `K230 CSI Rust PHY test-port programming active`，再查像素帧。这个板的 CMOS 经 CSI0 两 lane 进 VVCAM，ISP 的 `video2` 输出 640×360 BG3P，每帧连续 RGB 三平面共 691200 字节。用 `camera-probe 2 60` 可单测内容；用 `live` 复验推理和 DRM。

## 第二轮 · 从 DRM panel 到 DSI 发送 FIFO

1. 设备树给这块屏 `canaan,k230-aml020t`，同时保留 `canaan,universal` 兼容串。Linux DRM 的 panel、encoder、connector 和 VO 组件继续注册现有接口。
2. Rust panel 在 probe 校验完整 DCS 字节表。每包是 `类型、延时毫秒、长度、payload`，长度必须和包形状一致。prepare 依次发送并遵守每包延时，例如 sleep-out `0x11` 后等待 120 ms，display-on `0x29` 后等待 20 ms。传输错误由 panel 返回给 DRM，串口或 dmesg 可查到失败信息。
3. Rust DSI host 把短包写成一个 header，把长包的数据分成小端 32 位 FIFO word，末尾用 0 填充，再写 header。两字节 DCS 写入沿用这个 K230 host 原有的长包传输。空位等待、寄存器 MMIO 读写和 host 框架仍通过 C 桥。
4. AML020T 的 480 Mbps/lane 得到约 60 MHz 的 lane byte clock，再除以 6 得到 10 MHz 的 LP escape clock。Rust 计算 timeout/escape divider，内核仍负责时钟树与 DRM modeset。相机的 CSI2 RX 速率和屏幕的 DSI TX 速率各自配置。

## 判断上板结果

先看 LYNX 成功和镜像哈希，再确认运行时 `AML020T Rust DCS sequence complete`、`gc2093: Rust probe ok` 及 CSI 日志。用 `camera-probe` 比较帧长度和内容，用 `screen-init` 单测显示，用 YOLOv8 的有限帧和持续两种模式多次采样 DRM 状态。硬件扫描的证据是 CRTC active 及 framebuffer 的交替变化，面板上的实际画面还可以直接观察。

两轮对照可将故障分开定位。芯片 ID 正常但无图像时按 CSI/ISP 分层检查；帧在变化但屏幕异常时查看 DCS、DSI host 和 DRM 的输出。不使用另一个程序争用同一 video 节点和 DRM plane。 [控制器进度与覆盖范围](09-Controller-Catalog)

## 两轮实测

采集缓冲和显示帧的生命周期见[后续的 VVCAM DMA 与 VO 翻页章节](11-VVCAM-DMA-and-VO-Page-Flips)。

| 镜像 | 独立采集 | 两种 YOLOv8 模型实际提交 |
| --- | --- | --- |
| 摄像头阶段 `48a34ee` | 60 帧，60 个不同的帧校验值 | 320 模型 300 帧，640 模型 30 帧 |
| AML020T 阶段 | 120 帧，120 个不同的帧校验值 | 320 模型 900 帧（50 秒），640 模型 60 帧（11 秒） |

两轮的 GC2093 读数均为 `0x7e → 0x2093`。第二轮内核在启动时记录 AML020T Rust DCS 命令序列完成，屏幕模式为 480×360。持续预览中 framebuffer 57/58 交替，12 次 GC2093 探测均成功。 [完整命令和镜像哈希](https://github.com/Rongkangqi/k230_linux_rust/blob/main/docs/rust-media.md)

## 四段源码怎样连上旧框架

![Rust DCS 发送与 DRM 像素扫描在 AML020T 显示链路中的位置](./images/drm-dsi-layers.png)

| Rust 源码 | 被谁调用 | 输入和输出 |
| --- | --- | --- |
| `drivers/k230-camera/gc2093.rs` | SDK `libvvcam.so` 的 C 传感器插件 | 已打开的 I²C 文件描述符、寄存器、设备地址，返回字节或错误 |
| `drivers/k230-camera/csi.rs` | 内核 VVCAM 的 MIPI/CSI 桥接 | 需要写入的 PHY 地址/值和 VICAP 输入，发出有顺序的写入 |
| `drivers/k230-display/aml020t.rs` | Linux DRM panel 驱动 | 从设备树读来的 DCS 序列，验证格式并按顺序发送、等待 |
| `drivers/k230-display/dsi.rs` | Canaan DSI host 驱动 | PHY/escape clock 参数、LP 分频及 DSI 包字节，负责 FIFO 与完成检查 |

GC2093 对象链接进 Linux 用户态库，板上的 C 层继续准备电源、模式表以及曝光和增益回调。CSI、panel 和 host 对象链接进内核模块或内建驱动，保留 Linux 的锁和子系统生命周期。这是两种编译环境，目标的 ABI 要按调用者选择。[摄像头源码](https://github.com/Rongkangqi/k230_linux_rust/tree/main/drivers/k230-camera) · [显示源码](https://github.com/Rongkangqi/k230_linux_rust/tree/main/drivers/k230-display)

## 读模式表和 DCS 序列的方法

模式表决定相机的工作参数。改一个宽高时，还要核对帧长、曝光行数、裁剪区域、lane/速率和 CSI 的数据类型。D-PHY 的 test-port 按地址和数据的顺序写入，Rust 把多次调用复用成一份序列；对共享路由寄存器的更新仍由 C 层持锁。

面板序列里的短包和长包有不同的数据长度。发送前校验记录头、负载长度和边界，再按配置的延时处理休眠、显示开关等命令。看见 Rust DCS 完成日志表示控制命令走完。显示数据是否正常继续看 DRM 提交、DSI 高速模式、扫描与实际画面。

## 如何复现两份镜像的差异

1. 用仓库实机记录中对应的源码与 SDK 固定提交，分别生成相机阶段和面板阶段的镜像，保留两个 SHA-256。
2. 相机阶段先看 ISP 的 Rust probe 与内核 CSI 初始化，再执行 `gc2093-probe`、`camera-probe`、两款 YOLOv8 的短时实时预览。
3. 面板阶段重复相机测试，再查 `AML020T Rust DCS sequence complete`、输出模式和两个活跃 framebuffer。若相机结果一致而画面异常，优先缩小到 panel/DSI 和 DRM。
4. 相机和面板阶段分别记录退出码、帧数、帧校验及日志。后续的 [采集所有权与 VO 翻页](11-VVCAM-DMA-and-VO-Page-Flips) 在这两轮之后独立迁移。
