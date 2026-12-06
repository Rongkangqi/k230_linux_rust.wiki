# 板载麦克风、I²S、PDM 与 SARADC

AIMaix V1.0 的 MIC1 是模拟麦克风。它接入片内 Inno codec 的音频 ADC，输出连续 PCM。PDM 数字麦克风会在一根数据线上发送采样位流，需要独立的 PDM 时钟。通用 SARADC 面向六路模拟电压输入，每次选择一路并得到一个 12 位码值。

## 从 MIC1 跟踪到 `arecord`

```mermaid
flowchart LR
  MIC["模拟麦克风 MIC1"] --> Codec["Inno codec 音频 ADC"]
  Codec --> RX["I²S RX FIFO"]
  RX --> PDMA["PDMA 请求 21"]
  PDMA --> DDR["PCM 环形缓冲区"]
  DDR --> ALSA["ALSA → arecord"]
  PDMA --> PLIC["PLIC 203 → C908"]
  PLIC --> Period["DMAEngine 周期回调"]
  Period --> ALSA
```

1. 板上差分麦克风线进入 codec。上电时要按顺序启用参考电压和模拟通路，再打开 ADC 和数字接口。顺序控制了上电噪声与稳定时间。
2. I²S 使用 LRCLK 区分帧和声道，BCLK 推进每一位。有效数据位数与时隙大小可以不同。PCM 为 16 位时，ASoC 的 `hw_params` 仍要从 CPU DAI 的实际能力确定时隙和 DMA 数据宽度。MCLK 提供 codec 基准。这里的 48 kHz 采用 256× MCLK，即 12.288 MHz。
3. I²S RX FIFO 达到设定条件后向 PDMA 发出硬件请求。PDMA 根据循环描述符把固定 MMIO FIFO 中的数据写到递增的 DMA 地址。每一段完成后，经 PLIC 源 203 触发 C908 的外部中断。
4. Linux IRQ handler 应答控制器，DMAEngine 执行 PCM 周期回调。ALSA 更新硬件指针并唤醒等数据的进程。PLIC 的源号 203 与 Linux 当次启动分配的左栏 IRQ 编号不同。定位中断时看右侧的 PLIC 硬件号。

播放方向从 DDR 经 PDMA 请求 20 进入 I²S TX、codec DAC 和底板功放。真机回环脚本同时打开 RX 与 TX，把实际接收到的样本按 1/8 幅度写入播放流。音频驱动继续使用 ASoC 标准 PCM 和 mixer ABI。Rust 执行 I²S 格式、FIFO 和触发，以及 codec 的寄存器时序。两向触发使用同一把锁更新共享寄存器，避免全双工时停止一路误关另一路。[I²C0 到 C908 的 IRQ 机制](07-I2C0-PLIC-C908) · [PDMA 描述符](14-PDMA-and-SDMA)

## 从 PDM 位流恢复 PCM

PDM 用脉冲密度表达模拟幅值。采集硬件用抽取滤波把高速位流变成较低速的 PCM。48 kHz 与 64× 抽取对应 3.072 MHz PDM 时钟。设备树负责 clock、PDMA 连接和引脚路由选择。PDM FIFO 的请求号是 33。阈值字段填 7 代表 8 个字，`prepare` 先启动接收器让 FIFO 积累，`trigger` 再发布循环 DMA。否则 FIFO 首次达到门限可能晚于 PDMA 的设备请求超时。

每个原始 DMA 字包含声道标签和 24 位 PCM。周期边界可能从任一声道开始。Rust 等到声道 0 并验证后续标签顺序，再组出完整的一帧。S16_LE 取有效高 16 位，S24_LE 使用 32 位容器，S32_LE 把有效数据左对齐。停止时先结束控制器采样与 DMA，再等待回调退出，最后释放原始 DMA 缓冲。

这块板只连接了板载模拟麦克风，PDM 测试节点未配置外部引脚复用。测试数据用于验证片内 FIFO、PDMA 周期和 PCM 格式。若改接数字麦克风，先在原理图核对电压、共地、CLK、DATA、边沿选择和 pinmux。再用示波器测 3.072 MHz 及 DATA 活动，用已知音源测实际声道。

## SARADC 的一次转换和一批搬运

SARADC 入口位于 IIO 的 `in_voltageN_raw`。Rust 先完成 trim 时序。每次转换先选通通道并拉低 START，间隔 2 µs 后再置位 START，最后等 BUSY 清除及 DONE 置位。真机偶尔在空闲时丢失启动，表现为等待后 BUSY、DONE 均为 0。驱动在该状态重新发起，最多 4 次。当 BUSY 始终为 1 时报告超时。转换锁覆盖从选通到读取结果的整个过程。每个码值为 0 至 4095。测量电压时仍要核对参考电压和输入分压。

`in_voltageN_dma_burst_raw` 触发同一路 64 次单次转换，把结果放进 DMA 一致性内存。Linux 通过 DMAEngine 提交 SDMA DDR→DDR 传输，通过 PLIC 140 收到完成回调。DMA 完成后对源、目标内容做全量比较并输出结果。此用例验证 SARADC 转换加 SDMA 批量搬运。SARADC 的外设侧直连 DMA 请求还需要确认触发寄存器、FIFO、握手和完成状态。

## 动手与排查

```bash
adb shell 'cat /proc/asound/cards; cat /proc/interrupts'
adb push scripts/verify-i2s-codec.py /tmp/verify-i2s-codec.py
adb shell 'python3 /tmp/verify-i2s-codec.py'
adb push scripts/verify-pdm-adc.py /tmp/verify-pdm-adc.py
adb shell 'python3 /tmp/verify-pdm-adc.py --adc-rounds 100'
```

- 用 `cat /proc/asound/cards` 看 codec 和 PDM 的卡名，再用卡名打开 PCM。播放、录音和回环各跑两秒，对照 PCM 字节数并读取 PLIC 203。
- 若 PCM 打开成功但 PDMA 计数不动，依次查时钟、FIFO 门限、PDMA 请求号和 DMA 启动次序。计数增加时还要核对实际周期与 PCM 长度。
- 读 `/sys/bus/iio/devices/iio:device*/in_voltage0_raw`。再对同一设备逐路跑 DMA burst。每路必须返回 64 个码值并推进 PLIC 140。PLIC 140 为 GSDMA 共享线，因此驱动同时检查该 DMA 描述符的完成和数据内容。
- 音频或 DMA 变更后重新跑模型固定输入以及 GC2093 → YOLOv8 → AML020T 的链路。固定输入验证算法数据，实时测试另外验证帧采集、预览提交及双 framebuffer 切换。

## 两轮真机结果

两轮都从 eMMC 启动。每轮 ALSA 播放、录音及软件回环各跑两秒，录音与回环各 384000 字节，PLIC 203 从 0 增至 66。第二轮的 PDM 按 S16_LE、S24_LE、S32_LE 分别采得 384000、768000、768000 字节。SARADC 的六路累计完成 600 次直接读取和 600 批 SDMA，每批 64 点，PLIC 140 从 1 增至 601。两轮的六组 YOLOv8 离线张量和检测 CSV 哈希均与基线一致。

每轮 GC2093 在 `0x7E` 读回 `0x2093`，120 帧的校验值各不相同。AML020T 的 DSI 模式为 480×360。YOLOv8n 320 和 640 分别完成 900 和 60 帧实时预览，DRM 在两个 framebuffer 间切换。

两轮独立镜像的源码、SHA-256、烧录、测试命令与测量表见[仓库实机记录](https://github.com/Rongkangqi/k230_linux_rust/blob/main/docs/rust-i2s-codec-pdm-adc.md)。[厂商音频文档](https://www.kendryte.com/k230_linux/en/main/app_develop_guide/multimedia/audio.html) · [厂商 ADC 文档](https://www.kendryte.com/k230_linux/en/main/app_develop_guide/driver/adc.html)
