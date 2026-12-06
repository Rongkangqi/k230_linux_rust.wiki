# PDMA 与 SDMA，从 DMA 请求到完成中断

DMA 负责按描述符搬数据。CPU 准备地址、长度、方向和队列，设备通过总线读写，完成后再通知 CPU。PDMA 有外设请求线，一端通常是 FIFO。SDMA 本轮接入的是 DDR 到 DDR 的内存拷贝。

## PDMA，跟着一段 I²S PCM 走

1. I²S 驱动从设备树取得 TX/RX 请求。这里分别是 20 和 21。它给 DMAEngine 传入 FIFO 地址、单拍宽度、burst 以及 PCM 缓冲区。
2. 固定 FIFO 的地址在传输期间保持不变。内存端按递增地址覆盖该次周期。Rust 把方向、宽度、burst、优先级等字段写入通道配置，编码 16 字节小端 LLT，写请求选择和 LLT 基址。
3. I²S 请求数据或送来数据时，PDMA 传送相应的拍数。周期完成通过 PLIC 203 通知 C908。状态寄存器分别记录 done、node、pause 和 timeout，Rust 应答并定位逻辑事件，Linux DMAEngine 再调用 PCM 周期回调。

当时钟或阈值不匹配时，先区分 PCM 端的 underrun 与 PDMA 的设备 timeout。观察 `/proc/interrupts` 的 PLIC 硬件号，再看 I²S 的数据方向、FIFO 阈值和实际 burst。硬件源号与 Linux 本次分配的 IRQ 是不同的编号。

## SDMA，与 GDMA 共用一个控制器

`0x80800000` 这一组 MMIO 同时包含 SDMA 的四个通道和已有的 GDMA。板上 PLIC 140 承载 GSDMA 中断。单个 SDMA LLT 有 24 字节，包含源地址、有效字节长度、目标地址和下一节点指针。线性模式中下一节点为 0 就结束当前请求。

DMAEngine 的 memcpy 接口接收已经映射的 DMA 地址。Rust 校验源、目标都在 DDR 范围内，写好 LLT 后先发布内存，再写基址与 START。中断处理按 SDMA 通道的状态位应答，返回完成 cookie，Linux 才能通知客户或启动下一笔。GDMA 保留自己的完成位。两条路径共用寄存器锁来修改 enable 和 mask。

## 上板验证

- 用 `verify-pdma.sh` 走现有 I²S 播放和录音，并核对各方向的 PLIC 203 增量。
- 用 `verify-sdma.sh` 分别选中四个 GSDMA DMAEngine 通道。dmatest 会检查拷贝内容、源数据和目标保护区。同时用 `verify-gdma.sh` 验证独立的 AR24、NV12 旋转。
- 用固定输入和 GC2093 实时预览回归 AI 与显示。前者对比张量的哈希，后者检查真实采集与 DRM 翻页。

在 AIMaix 上，SDMA 四通道各完成 16 次带数据校验的拷贝。随后并发运行 8,192 次拷贝与两次 GDMA 旋转，全部通过。构建、镜像哈希和数据见[两轮真机记录](https://github.com/Rongkangqi/k230_linux_rust/blob/main/docs/rust-pdma-sdma.md)。其他外设和后续验收见[适配计划](https://github.com/Rongkangqi/k230_linux_rust/blob/main/docs/dma-adaptation-plan.md)。

## 两种 LLT 为什么长得不一样

![PDMA 外设搬运、SDMA 线性拷贝与 GDMA 图像旋转的对照](./images/k230-dma-routes.png)

| 项目 | PDMA | SDMA 线性 memcpy |
| --- | --- | --- |
| 数据端点 | 设备 FIFO 和内存，方向决定哪一侧地址固定 | 源与目标均为 DDR，地址按线性拷贝递增 |
| 触发条件 | 外设请求线，必须和 FIFO 水位、方向、burst 配套 | DMAEngine 提交后由软件启动 |
| 描述符 | 16 字节节点，长度、两端地址和 next | 24 字节节点，线性长度、两端地址、标志和 next |
| 完成方式 | 循环模式按 period 给客户端回调 | 对每个活动提交返回 DMA cookie |
| PLIC 硬件源 | 203 | 140，与 GDMA 共享 |

PDMA 的设备树请求参数由原驱动按 binding 解释。I²S 播放使用请求 20，I²S 接收使用 21，PDM 使用 33。请求编号用于把硬件请求线接到 DMA 通道，PLIC 203 统一承载该控制器的中断，两者分别描述启动和完成。[PDMA 与 SDMA Rust 实现](https://github.com/Rongkangqi/k230_linux_rust/tree/main/drivers/k230-memory)

## 跟着一个 ALSA period

以 48 kHz、双声道、S16_LE 为例，一帧有 4 字节。若 period 选 1024 帧，单个 period 是 4096 字节，时间约 21.3 ms。DMAEngine 客户端安排环形缓冲和周期，PDMA 在每个周期的需要位置发事件；ALSA 回调更新 PCM 指针、唤醒进程。应用要进一步判断欠载、溢出和录到的有效样本。上述 period 大小用于计算示例，板上运行值由 ALSA 配置决定。

## 共享 IRQ 怎样保证当前任务真正完成

GSDMA 读取并区分 SDMA 各通道的完成位和 GDMA bit 18。写回采用 W1C，只确认当前处理的可见位。SDMA 通道借助 virt-dma 保持队列、当前描述符和 cookie，回调完成后才能发布下一份任务。停止路径屏蔽新的设备事件并等待相关总线事务或回调排空，之后归还缓冲。共享 IRQ 的全局计数只能证明控制器有活动，测试还要看特定传输的结果。

```sh
adb push scripts/verify-pdma.sh /tmp/verify-pdma.sh
adb push scripts/verify-sdma.sh /tmp/verify-sdma.sh
adb shell 'sh /tmp/verify-pdma.sh'
adb shell 'sh /tmp/verify-sdma.sh'
```

第一个脚本使用 ALSA 消费者验证 PDMA。第二个通过 dmatest 检查 SDMA 数据及保护区，需要镜像启用相应调试支持。若计数推进而数据不一致，用小样本核对地址、对齐、方向、描述符长度和停止时机。PDM 片内采集与 SARADC 样本搬运见下一章。[音频和 SARADC](15-I2S-Codec-PDM-and-ADC)
