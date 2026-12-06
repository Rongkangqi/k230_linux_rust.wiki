# K230 控制器全景与迁移状态

把功能按芯片数据手册列出的模块分组，逐项对照 AIMaix 的编译 DTB。表中“候选重构”是接入验收设计。当前迁移涵盖 I²C0 中断传输、GC2093 寄存器 I/O、CSI D-PHY 和 VICAP 路由，以及 AML020T DCS 与 DSI 发包与分频。各厂商 IP 寄存器的可用性、芯片版本和板级连接应对照对应版本 TRM。 [K230 完整数据手册](https://www.kendryte.com/k230/en/main/00_hardware/K230_datasheet.html) · [AIMaix 实际 DTB](https://github.com/Rongkangqi/k230_linux_rust/blob/main/docs/aimaix-dtb.md)

| 控制器/子系统 | 现有接入与首个验收 | 候选重构 |
| --- | --- | --- |
| C908 本地 INTC、PLIC、CLINT/timer | IRQ domain、OpenSBI、时钟中断；对比 I²C0 源 21、调度定时器与 IPI | 用仿真测 IRQ domain 和状态机，检查 claim/EOI、S/M context、委托和跨 hart |
| SYSCTL/RMU/CMU、PMU/PMUIOMUX、PWR | clock/reset/pinctrl、PM 域、唤醒边沿；冷开机、运行 PM、复位理由 | 分离 clock state 与寄存器提交，按 enable/reset/retention 契约回归 |
| LPDDR 控制器/PHY、SRAM、互连 | SPL 做训练，Linux 管理内存布局；看训练结果和 SDRAM 压力 | 用读写训练报告和内存测试先建立向量，独立验证每个频点和颗粒 |
| UART0–4 | 8250/DW，确认 pad、电压、115200 和环回 | Rust 串口用户接口或移植 FIFO/中断状态；保留启动串口和备用端口 |
| I²C0–4 | DesignWare；I²C0 Rust IRQ，其他实例 stock | 现已验证 0x7e，其他地址/总线需各自接线；继续做 SMBus、恢复及睡眠回归 |
| SPI/QSPI、SPI NOR/NAND | SPI master、MTD、Flash 协议和可能的 XIP；先读 JEDEC ID | 将命令与 dummy cycles、CS、FIFO 移入状态机；按已知镜像校验只读路径 |
| GPIO、PMU GPIO、IOMUX | gpiochip 和 pinctrl；测 active-low、上拉、边沿和唤醒 | GPIO 消费者/PAC 验证，覆盖读改写并发和 pin ownership |
| PWM、ADC、通用定时器、STC、RTC、WDT | PWM/IIO/clocksource/RTC/watchdog；校验占空比、已知电压、计时及重启原因 | [Rust SARADC 单次转换和 SDMA 批量搬运](15-I2S-Codec-PDM-and-ADC)，定时器及复位控制器各自验收 |
| SDHCI、SD/eMMC/SDIO | MMC core；枚举、信号电平、tuning、块请求与 rootfs | 从专用测试卡开始，覆盖 CRC、热插拔、ADMA 和错误恢复 |
| USB OTG/PHY | DWC2 host 或 UDC；Linux gadget 与 BootROM 下载各自验证 | 先明确 PHY/角色和 EP 生命周期，逐项回归枚举、传输、断电 |
| MMZ、GDMA | `/dev/mmz`、DRM 旋转和 PLIC 140 | [Rust 管理分配、缓存同步、GDMA 描述符和中断](13-MMZ-and-GDMA) |
| PDMA、SDMA | DMAEngine，I²S TX/RX、DDR 拷贝和 PLIC 203/140 | [Rust 配置、描述符、中断与上板练习](14-PDMA-and-SDMA) |
| CSI-2、D-PHY、VICAP、VVCAM、ISP、DeWarp | Linux media、V4L2 与厂商调校；GC2093 ID、CSI0、RAW 到 BG3P 各验收 | Rust 执行传感器 I²C、D-PHY 写入、CSI→VICAP mux、ISP 待完成队列和 CMA 所有权管理。ISP 调校和 Linux VB2/DMA 框架沿用 SDK。 |
| 片上 audio ADC/DAC、I²S、PDM | ALSA/ASoC；测 PCM 字节、时钟比和 DMA 周期 | [Rust 时序、PCM 格式与实机录放回环](15-I2S-Codec-PDM-and-ADC) |
| VO、DSI、panel | DRM/KMS，AML020T 480×360；检测模式、vblank、page flip | Rust 执行 AML020T DCS、FIFO 发包、LP 分频、VO 基址提交和 vblank/翻页事件决策。DRM 注册及 GEM／atomic state 框架沿用 SDK。 |
| AI2D、KPU/GNNE | nncase 2.11.0，测试固定输入、原始张量和中断计数 | [Rust 接管内核中断应答和完成状态](12-Rust-AI2D-and-KPU)，AI2D DMA 地址在 Rust 校验 |
| Non-AI2D、GPU、VPU/JPEG | SDK 图像转换、vg_lite 和 vcodec，验证显存、例图与码流 | 按格式、步长、缓冲区同步和多流资源分阶段验证 |
| DPU 深度、FFT/IFFT、decompression | 按目标 SDK 查寄存器或运行库；镜像中未列出的 IP 查启动归属/裸机控制 | 准备固定视差、频谱、压缩样本；先核对缓冲和超时再接硬件 |
| AES/SM4 等加密、HASH、RSA 等公钥、TRNG、PUF/OTP | Linux Crypto/NVMEM 或固件安全接口；看算法注册和测试向量，核对权限 | 先移植可回放的数据接口和只读路径，OTP/安全启动保持原厂配置和生产流程 |
| 芯片调试 JTAG、热传感与底板外置设备 | 调试探针、thermal zone，Wi-Fi 等按 USB/SDIO 实物识别 | 校验传感器/探针连接和电气隔离，外置设备独立回归 |

开发节奏按“主机模型或固定输入 → SDK 对照 → 单 IP 独立上板 → 失败恢复 → 整链回归”。调试一个未启用或未接出的控制器时，先准备可用的供电、引脚和对应外设。不同功能组的验收相互独立。
