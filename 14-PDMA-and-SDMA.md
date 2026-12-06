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
