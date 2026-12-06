# 从 GC2093 到 AML020T

这一章按数据实际经过的顺序排查。I²C 通常只运送配置、曝光、增益和状态寄存器，像素从摄像头通过 MIPI CSI-2 流入。显示端的 MIPI DSI 是另一条链路，像素向外流。两条链路都可能在系统日志里简称 MIPI。

| 阶段 | 本板采用的配置 | 怎样确认 |
| --- | --- | --- |
| 传感器控制 | I²C0，GC2093 `0x7e`，芯片 ID `0x2093` | `gc2093-probe` 或两次针对 ID 寄存器的组合读 |
| CSI 接收 | AIMaix J1 对应 CSI0、VVCAM slot 0 | probe 日志、传感器 mode、连续捕获与 CSI/ISP 错误计数 |
| ISP 出图 | 本配置 `/dev/video2` 输出 640×360 RGB planar | 列出 `/sys/class/video4linux/video*/name`，确认像素格式和 buffer 布局 |
| [AI2D 和 KPU](12-Rust-AI2D-and-KPU) | 用 SDK 运行时做 resize/布局，KPU 推理 `.kmodel` | 固定输入先做 `still-rgb`，拉回输出张量 |
| Rust 后处理 | 置信度、缩放、NMS、overlay | 用相同模型和张量执行 `replay`，对比 CSV 和坐标 |
| VO、DSI 与屏幕 | 480×360，2 lanes，480 Mbps/lane，LP 命令 10 MHz | DRM connector 模式、plane 的 framebuffer、屏幕内容实际变化 |

传感器的 lane 数、CSI 格式、分辨率、像素时钟、帧率和供电时序来自 sensor mode。实际传感器可输出 RAW Bayer，ISP 再去马赛克、做颜色处理并输出约定像素格式。判断接入成功时，`ls /dev/video*` 只表示节点注册。拿到多帧、每帧长度合理且内容变化，才证明有像素流。V4L2 缓冲由 QBUF 交给驱动、DQBUF 交回应用，复用前先确认谁拥有这块内存。

摄像头 640×360 与屏幕 480×360 的坐标不同。后处理用各轴比例恢复图上位置，显示转换时要再映射一次。KPU 张量的 channel order、dtype 和 stride 要按模型和 SDK API 设置。屏幕的 DCS 指令负责退出休眠、配置面板和开显示，真正的图像由 DRM 的 plane/CRTC/connector 链驱动。没有检测目标也应持续有预览。

```sh
grep -H . /sys/class/video4linux/video*/name /sys/class/drm/card*-DSI-*/modes
pidof isp_media_server
cd /root/app/object_detect_yolov8n
k230-yolov8 live ./yolov8n_640.kmodel 2 0 30 /tmp/yolov8-frames
```

命令里的 2/0 分别是该镜像的 video/DRM 设备编号，30 是要验证的帧数。手动测试时结束同一 DRM plane 上的旧演示程序，避免两个程序争用。记录采集帧数、推理完成、DRM 提交、首末两帧的现场画面。动态画面已经工作时，使用 0 帧限制可保持持续预览。 [YOLOv8 的 WSL 与上板步骤](https://github.com/Rongkangqi/k230_linux_rust/blob/main/docs/rust-yolov8-aimaix.md)

## 一帧从曝光到屏幕的接力

![相机采集、ISP、AI2D/KPU、Rust 后处理和 DRM 扫描的链路](./images/camera-yolov8-display.png)

这条链路上的分辨率有三个含义。摄像头输出给应用的帧是 640×360，模型输入是 320×320 或 640×640，面板模式是 480×360。模型的坐标先映射回原图，再按显示区域缩放。调试框偏移时，保存预处理的缩放、裁剪或补边参数，以及输出绘制使用的坐标和显示尺寸。

对当前输入，640×360×3 = 691200 字节。以三平面紧密排列举例，每平面有 230400 字节。程序若把分平面数据当作 RGBRGB 打包读取，位置看似相同也可能出现整屏错误颜色。遇到其他 V4L2 格式，先读 FourCC、stride 与有效字节，再决定转换方式。

## 三个实验分别回答三个问题

相机或屏幕还没接好时，先按 [J1 与 P1 的针脚和实物位置](17-AIMaix-Wiring-and-First-Boot) 核对排线、供电及触点方向。

先停掉本机正在使用相机或 DRM 的前一轮预览，从当前板机 shell 执行。设备编号按枚举结果调整。

```sh
for v in /sys/class/video4linux/video*/name; do printf '%s ' "$v"; cat "$v"; done
cat /sys/class/drm/card0-DSI-1/status
cat /sys/class/drm/card0-DSI-1/modes
gc2093-probe
k230-yolov8 camera-probe 2 8
k230-yolov8 screen-init 0
cd /root/app/object_detect_yolov8n
k230-yolov8 live ./yolov8n_320.kmodel 2 0 30
```

- **相机实验**看是否连续返回完整帧、校验值是否跟着场景明显变化。让相机拍到可控的场景变化，静止画面或噪声会影响校验值的解释。
- **显示实验**检查 DSI connector 是否有模式、黑场是否可呈现。继续观察持续预览时的 active CRTC 与两块 framebuffer 交替，再直观看屏幕是否随场景变化。
- **推理实验**以固定 RGB 输入直接执行 `still-rgb`，把原始张量和检测 CSV 与旧镜像比较。实时预览再检查输入帧、检测完成、DRM 页翻转三者都前进。[原始张量对照](12-Rust-AI2D-and-KPU)

最近音频与 SARADC 镜像也复跑了媒体独立验收。120 帧均有不同校验，两款模型各呈现 900 和 60 帧，板上 DSI 为 480×360。用同一脚本复现时保留每次日志目录、模型哈希和计数。[音频阶段的实测](15-I2S-Codec-PDM-and-ADC)
