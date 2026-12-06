# 从零看懂 K230

这本手册以 DongshanPi K230 LPDDR4 核心板和 AIMaix 底板为例。你会从能读懂第一行串口日志开始，最终能拿着原理图、芯片手册和源代码，解释启动过程中每次跳转，并独立定位一个控制器无法工作的原因。文中的等式、寄存器值和地址都要与自己的板型和编译产物核对。

| 顺序 | 章节 | 做完后的能力 |
| --- | --- | --- |
| 1 | [第一次连接开发板](00-First-Board) | 接通串口，确认板型、镜像与运行环境，保留可恢复基线 |
| 2 | [读懂 RISC-V 和 C908](01-RISC-V-C908) | 能说清指令、CSR、特权级、hart、异常、地址翻译 |
| 3 | [逐级追踪 BootROM 到 Linux](02-Boot-Chain) | 能查镜像分区、SPL、U-Boot、OpenSBI、设备树和内核入口 |
| 4 | [控制器接入方法](03-SoC-Integration) | 能对接 pinmux、clock/reset、IRQ、MMIO 和 DMA |
| 5 | [I²C0、GC2093 与 Rust](04-I2C-Rust) | 会按波形与寄存器排查 I²C，理解 Rust 与内核驱动的分工 |
| 6 | [从摄像头到屏幕](05-Camera-to-Display) | 分阶段验证 CSI、VVCAM/ISP、AI2D、KPU 和 DRM |
| 7 | [工程师练习与验收](06-Bring-Up-Labs) | 能制作最小复现、设计对照实验、记录成功与回退 |
| 8 | [从 I²C0 经 PLIC 到 C908](07-I2C0-PLIC-C908) | 能区分硬件源、逻辑 IRQ 和 CPU cause，并跟读 Rust handler |
| 9 | [摄像头与屏幕控制器](08-Camera-and-Display-Controllers) | 能拆分控制、像素、内存和扫描输出分段验证 |
| 10 | [K230 控制器目录与迁移状态](09-Controller-Catalog) | 能按芯片功能、当前接入和验证点安排控制器迁移 |
| 11 | [Rust 媒体驱动与两轮上板](10-Rust-Media-Drivers) | 能区分 sensor 插件、CSI/VVCAM 内核与 DRM/DSI 内核路径 |
| 12 | [VVCAM DMA 与 VO 翻页](11-VVCAM-DMA-and-VO-Page-Flips) | 能跟踪采集缓冲所有权、CMA 映射和翻页事件 |
| 13 | [用 Rust 处理 AI2D 与 KPU 中断](12-Rust-AI2D-and-KPU) | 能追踪张量、DMA 和完成中断，并用固定输入做前后对照 |
| 14 | [MMZ、缓存与 GDMA](13-MMZ-and-GDMA) | 能跟踪连续缓冲区的生命周期、DMA 描述符和旋转中断 |
| 15 | [PDMA 与 SDMA](14-PDMA-and-SDMA) | 能用 I²S PCM 和内存拷贝跟踪 DMA 请求、描述符与中断 |
| 16 | [I²S、codec、PDM 与 SARADC](15-I2S-Codec-PDM-and-ADC) | 能从模拟输入和数字 FIFO 跟踪采样、PCM 格式、DMA 及完成中断 |
| 17 | [从模型到 Rust 真机驱动](16-From-Model-to-Rust-Driver) | 用同一个 I²C 事务串联主机测试、C ABI、交叉编译、烧录和上板 |
| 18 | [AIMaix 接线、UART0 日志与首次预览](17-AIMaix-Wiring-and-First-Boot) | 对着板卡定位图与针脚图接好四条路径，分段验收启动和 YOLOv8 |

## 按你的目标选入口

![GC2093 经 CSI、ISP、VVCAM、AI2D 和 KPU 到 AML020T 的图解](./images/camera-yolov8-display.png)

- **刚接触开发板**，先跟着串口读到 Linux。完成 [第一次连接开发板](00-First-Board)、[C908 与权限](01-RISC-V-C908) 和 [启动交接](02-Boot-Chain)，能解释每次换代码时 CPU、内存和启动参数发生了什么。
- **板子已经在手边**，从 [AIMaix 接线与首次预览](17-AIMaix-Wiring-and-First-Boot) 认 J1、P1、USB0 与 MIC1，对照真机 UART0 日志和应用验证。
- **想真正读懂一次外设请求**，从 [控制器接入](03-SoC-Integration) 走到 [I²C 的第九拍](04-I2C-Rust)，再沿 [I²C0 的中断](07-I2C0-PLIC-C908) 追到 C908，最后动手跑 [Rust 驱动实验](16-From-Model-to-Rust-Driver)。
- **正在排查屏幕亮但没画面**，按 [相机到屏幕](05-Camera-to-Display) 的三个实验分离采集、推理和显示。再按错误进入 [CSI、DSI 与 DRM](08-Camera-and-Display-Controllers) 或 [缓冲区与翻页](11-VVCAM-DMA-and-VO-Page-Flips)。
- **想按 IP 逐个理解和重构**，从 [控制器索引](09-Controller-Catalog) 找到基址、Linux 接口和当前验证程度，再选择 [推理](12-Rust-AI2D-and-KPU)、[内存](13-MMZ-and-GDMA)、[DMA](14-PDMA-and-SDMA) 或 [音频和 ADC](15-I2S-Codec-PDM-and-ADC)。

每章先看图，再尝试运行最小实验。图是用已查到的实现绘制的示意，原始数据与真机计数在各页的记录或所链接的复现文档。需要写自己的驱动时，把板型、提交、日志和波形按 [验收模板](06-Bring-Up-Labs) 保存。

源码和可重现脚本见[项目仓库](https://github.com/Rongkangqi/k230_linux_rust)。K230 各版本的引脚、电气极限和寄存器行为以对应的官方 TRM、数据手册为准。 [嘉楠 K230 官方资料](https://www.kendryte.com/product/k230)
