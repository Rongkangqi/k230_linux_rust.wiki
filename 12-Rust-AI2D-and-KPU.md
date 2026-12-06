# AI2D 与 KPU，从一帧图像到一次中断

在 AIMaix 上，GC2093 拍到的图像经 CSI、VVCAM 和 ISP 后成为内存里的 RGB 平面。模型训练要求固定尺寸和布局，例如 YOLOv8n 320 的输入宽高是 320×320。nncase 先配置 AI2D 做硬件预处理，再让 KPU 执行 `.kmodel` 中的计算。应用取输出张量、解码检测结果，通过 DRM 和 DSI 把预览送到 AML020T。

```mermaid
flowchart LR
    Camera["GC2093"] --> Capture["CSI / VVCAM / ISP"]
    Capture --> AI2D["AI2D 预处理"]
    AI2D --> KPU["KPU / GNNE 推理"]
    KPU --> App["Rust YOLOv8 解码与绘图"]
    App --> DRM["DRM / VO / DSI"]
    DRM --> Panel["AML020T"]
    AI2D -. "IRQ 191" .-> PLIC
    KPU -. "IRQ 189" .-> PLIC
    PLIC -. "外部中断" .-> C908["C908 / Linux IRQ"]
```

## 第一次读这两个驱动

| 找什么 | AI2D | KPU/GNNE |
| --- | --- | --- |
| Linux 字符设备 | `/dev/k230-ai2d` | `/dev/k230-gnne` |
| 设备树 MMIO 窗口 | `0x80400c00`，长 `0x400` | `0x80400000`，长 `0x800` |
| PLIC 源 | 191，高电平 | 189，高电平 |
| 原有用户态接口 | `poll`、`fasync`、DMA-BUF 导入与移除 | `poll`、`fasync` |
| Rust 接管 | 四次 32 位寄存器应答、完成位、DMA 地址边界检查 | 一次 64 位寄存器应答、完成位 |

沿 `compatible` 在上游内核找到 platform driver。probe 从 device tree 取 MMIO 和 IRQ，通过 runtime PM 给 AI 电源域上电，再启用 `ai_clk`、`ai_aclk`。CPU 访问这些 MMIO 地址时，读写抵达控制器的寄存器。图像和张量位于 DMA 可访问的缓冲区，CPU 用户态的虚拟地址需要先经内存管理和 DMA API 转换。 [AI2D 源码](https://github.com/Rongkangqi/k230_linux_rust/blob/main/drivers/k230-inference/ai2d.rs) · [GNNE 源码](https://github.com/Rongkangqi/k230_linux_rust/blob/main/drivers/k230-inference/gnne.rs)

## 任务完成后谁通知谁

1. 硬件把完成信号送到 PLIC。设备树里的 189 和 191 是 PLIC 硬件源号。CPU 收到的是外部中断，内核再通过 PLIC 的 claim 寄存器查具体来源，用 irqdomain 查 Linux IRQ。`/proc/interrupts` 里最左边的数字是这次启动分配的 Linux IRQ。
2. C908 进入 Linux 的中断处理路径，Linux 调用对应 IRQ handler。C 层把已上电的 MMIO 指针交给 Rust。AI2D 依序写 `0xa0=1, 0xa4=0, 0xa8=0, 0xac=0`，GNNE 向 `0x128` 写 64 位 `0x0000000400000004`。这些值和访问宽度取自 SDK 的原有处理。
3. Rust 用 Release 发布完成位，Linux 唤醒等待队列，已经订阅的进程还可收到 `SIGIO`。在进程侧，`poll` 注册等待队列后用 AcqRel 读并清掉完成位。下一个中断到来时能重新置位。这个接口合并未读的多个完成事件，符合原运行库的接口。
4. PLIC 驱动还要向 PLIC 写 complete。设备寄存器应答用于清除来源，PLIC complete 用于结束这次分发。只完成 PLIC 侧操作时，高电平来源可能再次触发。

CPU 特权级和 IRQ 路由详见[从 I²C0 经 PLIC 到 C908](07-I2C0-PLIC-C908)。AI2D 和 KPU 与 I²C0 使用相同的 Linux 中断框架，清中断的寄存器和用户态接口各有自己的定义。

## nncase 和模型怎样继续使用

Rust 负责 Linux 公开驱动中与这两块硬件有关的完成协议及 AI2D 的 DMA 地址检查。Linux C 层仍负责 VFS、时钟、电源、IRQ、等待队列和 DMA-BUF 引用。nncase 2.11.0 保留预处理配置、KPU 命令调度、`.kmodel` 加载和张量缓存管理。旧的 320 与 640 模型沿用原设备节点和 ioctl，同样可以通过 Rust YOLOv8 应用启动。 [官方 nncase 开发指南](https://www.kendryte.com/k230_linux/en/main/app_develop_guide/nncase/nncase_doc.html)

## 自己做一轮对照

- **固定输入。** 分别跑两幅可再生成的测试图和 SDK 的公交车图片。保存模型、输入、float32 张量和检测 CSV 的 SHA-256。如果有差异，先查前两项，再查输出。
- **定位 AI2D 或 KPU。** 运行镜像中的 `/root/app/ai2d_kpu/run.sh`，它分别检查 AI2D 中间张量和 KPU 输出。运行前后读取 `/proc/interrupts` 中的 PLIC 189、191，可确认两个控制器各自产生中断。
- **跑真实链路。** 读 GC2093 的 `0x7e`，检查返回 `0x2093`，用 `camera-probe` 取 120 帧。启动实时预览，查看 DSI 的 `480x360` 模式与 DRM 的活动 framebuffer。固定输入通过而预览失败时，可以先查采集、再查显示。

两份镜像分别从 eMMC 启动并上板验证。每份镜像的六组推理张量与检测输出都和基线一致，厂商用例的两个余弦相似度均为 1。每轮采集 120 帧，320 模型完成 900 帧提交，640 模型完成 60 帧提交。逐轮镜像哈希、测试脚本、验证记录和回退方式见[仓库的复现教程](https://github.com/Rongkangqi/k230_linux_rust/blob/main/docs/rust-inference-drivers.md)。
