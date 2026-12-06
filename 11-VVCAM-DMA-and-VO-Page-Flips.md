# Rust VVCAM 采集缓冲和 DRM/VO 翻页

本章实际使用 AIMaix 的 GC2093、CSI0、VVCAM、AI2D/KPU、DRM/VO 和 AML020T。第一轮单独迁移采集和 DMA 归属，第二轮再迁移显示提交。每轮的构建配置、eMMC 镜像 SHA-256 和串口/应用日志见[复现记录](https://github.com/Rongkangqi/k230_linux_rust/blob/main/docs/rust-video-buffers.md)。

## 一帧经过哪几套缓冲

| 缓冲 | Linux 端职责 | 本轮 Rust 接入 |
| --- | --- | --- |
| V4L2/VB2 捕获缓冲 | 应用 QBUF 后交给驱动，设备完成后应用 DQBUF，格式和 DMA 映射由 VB2 管理 | 在 VVCAM ISP 每个 pad 中用 VB2 帧索引记录待完成缓冲。按索引取出支持乱序，避免同一槽位的重复交付。 |
| ISP 私有 CMA 缓冲 | `/dev/vvcam-vb` 通过 Linux coherent DMA API 分配，设备和 CPU/用户态需要同一缓冲的引用 | Rust 管理分配登记，按文件、范围和页对齐边界验证。C 使用 Linux DMA、VMA 和 refcount API。 |
| DRM scanout 缓冲 | 应用准备两个 framebuffer，DRM/GEM 维持到硬件使用结束 | Rust 校验和编程 32 位 VO DMA 基地址，提交 LOAD，并决定 vblank 翻页事件何时归还。 |

```mermaid
sequenceDiagram
    participant App as YOLOv8 应用
    participant VB as VVCAM / VB2
    participant ISP as ISP 服务
    participant VO as DRM / VO
    App->>VB: QBUF
    VB->>ISP: 登记索引并发送缓冲事件
    ISP->>VB: 完成索引
    VB-->>App: DQBUF 返回一帧
    App->>VO: 推理后提交 framebuffer
    VO->>VO: 写 VO 基址与 LOAD
    VO-->>App: vblank 翻页事件
```

VVCAM 的画面完成来自 ISP daemon 的通知。队列的插入、取出与 STREAMOFF 共享 pad 锁，STREAMOFF 会先与正在进行的交付同步，再清空槽位，留下 VB2 归还仍为 ACTIVE 的缓冲。发送 daemon 事件前释放锁，因为 daemon 可能在确认事件时同步通知一帧完成。关闭采集程序再打开，是验证 STREAMOFF 与重新 QBUF 的直接手段。

CMA 的 FREE 操作先撤销文件对该地址的登记，已有的 mmap 引用保留。禁止新的 mmap，实际释放时间由最后一个 VMA 引用决定。设备 API 接收设备 DMA 地址和正确的映射范围，用户传入的 mmap 偏移只作为查找自有缓冲的定位值。 [Linux VB2](https://docs.kernel.org/6.6/driver-api/media/v4l2-videobuf2.html) · [Linux DMA API](https://docs.kernel.org/6.6/core-api/dma-api.html)

## KMS 提交、扫描和事件交付

DRM atomic 框架负责检查状态、锁和 GEM 生命周期。K230 VO 的 plane 更新会把 DMA 基地址写入对应的 OSD、视频 2/3 或 RDMA 视频 1 槽位。原硬件路径把当前地址同时写到两个寄存器槽；用户空间的 framebuffer 57/58 是两个独立对象，不能与这两个寄存器槽混为一谈。

Rust 在 atomic flush 写 LOAD 寄存器。若当前事务有 pending event 并且取得了 vblank 引用，用 DRM 的 event_lock 把翻页事件挂到 vblank；取引用失败则由 DRM helper 交付事件以结束请求。VO 收到 IRQ 后，只确认已挂起的 W1C 位。帧起点的 vsync 触发 VFP 定时器，沿用 K230 的垂直前沿窗口向 DRM 报告 vblank。视频 1 有提前取数，保留这个延时可让上一帧的 active scanout 结束后再推进清理。 [Linux DRM/KMS](https://docs.kernel.org/6.6/gpu/drm-kms.html)

```sh
# 真机运行，先执行仓库的独立 DMA 验证，再观察持续预览。
gc2093-probe
grep -E 'fb=[1-9]|active=1' /sys/kernel/debug/dri/0/state
grep -E '91405000|90009800|90840000' /proc/interrupts
dmesg | grep -E 'Rust ISP capture queue|Rust VVCAM DMA registry|Rust VO'
```

多个采样中 framebuffer 号交替，CRTC 持续活动，并且应用实际收到提交事件，才能确认这条预览路径工作。单次读到一个 framebuffer ID 只能说明当时的扫描状态。

## AIMaix 实测

| 镜像 | 独立摄像头采集 | 两个模型实际提交 |
| --- | --- | --- |
| 第一轮 VVCAM（提交 `9b2cafd`） | 120 帧，120 个不同的内容校验值 | 320 模型 600 帧，640 模型 60 帧 |
| 第二轮 VO | 120 帧，120 个不同的内容校验值 | 320 模型 900 帧，640 模型 60 帧 |

两轮 DMA 检查都通过了文件归属、映射范围和解除登记后的 VMA 寿命。第二轮日志确认 Rust 基址提交和 vblank 翻页事件已启用。持续预览中 CRTC 保持活动、framebuffer 57/58 交替，12 次 GC2093 ID 探测均从 `0x7e` 得到 `0x2093`。 [详细命令及两轮镜像哈希](https://github.com/Rongkangqi/k230_linux_rust/blob/main/docs/rust-video-buffers.md)
