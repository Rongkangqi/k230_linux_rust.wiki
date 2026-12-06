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

## 用已编译的 DTB 建立索引

![芯片资源、设备树、Linux probe 和板上运行证据的对应关系](./images/dt-probe-path.png)

下面用这块 AIMaix 的已记录 DTB 举例。基址是 SoC MMIO 窗口，IRQ 是 PLIC 源。多个驱动共享一个窗口时，找对应的子块、事件位和框架入口。`status = "okay"` 说明设备树允许探测，具体接口仍需核实。

| 实例 | 地址或入口 | 运行中核对 |
| --- | --- | --- |
| PLIC / 本地定时 | `0xf00000000` / `0xf04000000` | `/proc/interrupts`，S/M context，OpenSBI timer 与 Linux clocksource |
| SYSCTL clock/reset/boot/power | `0x91100000 / 0x91101000 / 0x91102000 / 0x91103000` | clock provider、reset ID、电源域状态与固件保留资源 |
| 主 IOMUX、PMU IOMUX、GPIO | `0x91105000 / 0x91000080 / 0x9140b000 / 0x9140c000` | pinctrl debugfs、`gpioinfo`、活动电平和唤醒条件 |
| UART0–4 | `0x91400000–0x91404000`，每实例间隔 `0x1000` | 角色由 DTS、aliases 和 console 参数一起决定；本镜像启用 UART0/3 |
| I²C0–4 | `0x91405000–0x91409000`，PLIC `21–25` | 已记录镜像启用物理 I²C0、I²C3 和 I²C4；按 MMIO 确认 adapter 名 |
| PWM、通用 SARADC、RTC、WDT | `0x9140a000 / 0x9140d000 / 0x91000c00 / 0x91106800` | 用 PWM 波形、IIO 码值、RTC 时间读取或 watchdog 枚举各自验证 |
| USB OTG 0/1 | `0x91500000 / 0x91540000` | host 看 USB 枚举，device 看 UDC 与 gadget |
| SDHCI0/1 与 SPI | `0x91580000 / 0x91581000`，SPI 为 `0x91582000–0x91584000` | MMC 控制器与块设备分别识别；本次 DTB 中三路 SPI 禁用 |
| AI2D、GNNE、Non-AI2D | `0x80400c00 / 0x80400000 / 0x8080c000` | 各自的设备节点、输入输出格式和完成源 |
| GPU、VPU、ISP 与 CSI0 | `0x90800000 / 0x90400000 / 0x90000000 / 0x90009800` | 固定图样、固定码流或 V4L2 帧各自验收 |
| VO、DSI host 与 panel | `0x90840000 / 0x90850000`，panel 是 DSI 总线子节点 | KMS mode、活动 plane、vblank 和屏幕 |
| I²S、音频 wrapper、Inno codec | `0x9140f000 / 0x9140f400 / 0x9140e000` | ASoC 卡、MCLK/BCLK/LRCLK 和 PDMA 周期 |
| PDMA、GSDMA | `0x80804000 / 0x80800000` | 203 对应 PDMA，140 为 SDMA/GDMA；核对内部完成来源 |
| AES、HASH、RSA、TRNG、OTP | DT `/soc/security`，地址以各节点 `reg` 为准 | crypto/hwrng/NVMEM 接口的供应者、只读标识和既有测试向量 |

地址表直接对应已有镜像的索引。涉及 K230D、其他板型、其他内核或封装时先重新导出 DTB。DPU、FFT/IFFT、解压、更多复位源等 IP 可能由另一套固件、SDK 库或设备节点管理，按 TRM 与所用 SDK 逐项查证。 [已编译设备树索引](https://github.com/Rongkangqi/k230_linux_rust/blob/main/docs/aimaix-dtb.md) · [嘉楠的数据手册和 TRM](https://www.kendryte.com/product/k230)

## 每组 IP 最合适的首个实验

1. **存储与 USB。** 先记录读操作、速度/位宽、设备身份与角色。SDHCI 的调试卡和系统 eMMC 分开，核对无卡、挂起恢复和 CRC 错误。USB host、Linux gadget 和 BootROM 下载分别有自己的枚举证据。
2. **营造可控输入的低速外设。** UART 用独立口发固定文本再做回环。SPI 核对 CPOL/CPHA、CS 和设备允许的读命令。GPIO 和 PWM 用外部仪表核对电平、频率、占空比。通用 SARADC 可对照已知电压，同时记录参考电压和输入分压。
3. **数据面 IP。** 为 DMA、GPU、VPU、Non-AI2D、DPU 或 FFT 选固定输入及 CPU/软件参考。先验收最小尺寸、stride 和对齐，随后逐步增加尺寸、流数和负载。独立测等候超时后的下一次任务。
4. **系统与安全模块。** 时钟、复位和唤醒从依赖关系开始，保留一条能观测和恢复的串口路径。温度看 Linux thermal zone 与可测参考温度。使用内核已提供的 crypto、随机数和身份服务做功能复核，生产烧写与安全区配置遵循平台流程。

## 怎样标记移植的证据

| 阶段 | 可记录的证据 |
| --- | --- |
| 已确认硬件 | 硅版本、TRM 章节、原理图信号、设备树节点 |
| 已有 Linux 接口 | probe、资源供给者、子系统 ABI，至少一个正常请求 |
| Rust 逻辑已移植 | 固定提交中的实现与 C 桥接、能解释状态机的主机测试 |
| 已完成真机验证 | 镜像 SHA-256、运行日志、正常结果、已知失败路径与边界 |

例如 SPI 节点存在说明资源有描述，当前仍需接线、板级启用和驱动验证。I²C0 则有 Rust 实现、模型测试和 GC2093 真机证据。用这套标记更新目录，能说清每个 IP 的接入程度。[从模型到真机的 Rust 移植](16-From-Model-to-Rust-Driver)
