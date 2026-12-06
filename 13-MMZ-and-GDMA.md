# MMZ、缓存和 GDMA

把一帧图像交给另一块硬件需要回答三个问题。谁拥有这段内存，硬件用哪个地址，以及 CPU 和设备看到的是哪一版数据。本章用 K230 的 MMZ 申请和 DRM 旋转把三个问题串起来。

## 一个缓冲区，两种地址

CPU 用用户虚拟地址写图像，内核通过 DMA API 拿到设备使用的 DMA 地址。用户态 `mmap` 在进程页表建立到该缓冲区的映射。MMZ 所有权属于打开的文件，驱动用它核对可映射的范围、缓存同步和释放。映射的最后一页按页对齐，真正允许缓存同步的请求长度还是申请的有效字节数。

Free ioctl 会从文件拥有的列表移除缓冲。如果已有 VMA 还在引用这些页，Rust 等最后一个映射关闭再通知 Linux DMA API 释放。否则设备或第二个应用可能在仍有映射访问时重用同一段 DDR。驱动把保存的内核 CPU 地址用于释放。

## 什么时候要清缓存

缓存行是 CPU 缓存管理的最小单位。clean 把脏缓存行写回，invalidate 丢弃本地缓存行。由 CPU 交给设备的输入要让设备看得到最近写入，由设备交还 CPU 的输出要避免命中旧行。CPU 和设备在维护时仍要遵守缓冲区所有权和同步顺序。

SDK 的 MMZ 用户映射是可缓存的。Rust 实现 `MMZ_SYNC_CACHE` 的范围验证，内核使用 K230 的 T-Head 缓存维护路径。原有分配和释放 ABI 保留。重新链接后的 `libmmz` 可以把登记的缓冲区送到内核同步，原来的 nncase 模型和二进制仍可沿原办法运行。 [MMZ Rust 源码](https://github.com/Rongkangqi/k230_linux_rust/blob/main/drivers/k230-memory/mmz.rs)

## 顺着 LLT 找到真正搬运的数据

`canaan,gdma` 的 MMIO 从 `0x80800000` 开始，设备树使用 PLIC 140。Linux DRM 解析 plane 的旋转属性，进而调用 GDMA 驱动。

| 观察点 | 实际作用 |
| --- | --- |
| fourcc 和 pitch | DRM 描述格式。pitch 是相邻两行的字节跨度 |
| LLT | 每平面一条 24 字节小端记录，描述地址、尺寸、步长、旋转和下一条记录 |
| `dma_wmb()` | 保证设备看到完整描述符后再响应 START |
| `DMA_INT_STAT` 的 bit 18 | 一笔传输完成，PLIC 上报后 Rust 对该状态做 W1C，Linux 唤醒等待者 |

例如 NV12 的 Y 平面后跟 UV 平面，硬件按 LLT 指针访问两条记录。旋转 90° 时，源和目标的宽高互换。驱动按各自的高度和步长验证 DMA 范围。PLIC 完成中断分发与驱动清 GDMA 中断是各自的步骤。 [GDMA Rust 源码](https://github.com/Rongkangqi/k230_linux_rust/blob/main/drivers/k230-memory/gdma.rs) · [PLIC 与 C908](07-I2C0-PLIC-C908)

## 上板练习

先用 `verify-mmz.py` 检查不满两页的缓冲、缓存同步和映射的释放顺序。再用 `verify-gdma.sh` 要求 DRM 分别旋转 AR24 和 NV12 图案。每个旋转都应让 `/proc/interrupts` 的 PLIC 140 计数增加。最后跑固定输入及摄像头预览，覆盖整个应用链路。日常 YOLOv8 预览可以直接扫描输出平面，旋转用例单独保证硬件 GDMA 被调用。

两份镜像都经过 eMMC 烧录和真机核对。已有两款 YOLOv8n 模型的六组输出张量与检测结果均和基线一致。各阶段的镜像哈希、实际计数和复现步骤见[仓库上板记录](https://github.com/Rongkangqi/k230_linux_rust/blob/main/docs/rust-mmz-gdma.md)。

## 同一块 MMZ 内存经历的几次交接

![MMZ 场景中 CPU 访问地址与设备 DMA 地址的对应关系](./images/cpu-physical-dma.png)

1. 打开 `/dev/mmz`，申请指定有效长度。内核同时取得 CPU 访问地址和设备使用的 DMA 地址，记录归属文件及大小。
2. 按页建立映射。此板使用 4 KiB 页，申请 4163 字节时会涉及两页。映射窗口按页取整，设备操作和缓存同步仍要按已申请的有效范围检查。
3. CPU 把图像或张量写入映射，在交给设备前按该 SDK 的 MMZ 同步接口处理可缓存映射。设备完成后再按方向和所有权规则交给 CPU 读取。
4. FREE 撤销文件登记。已有 VMA 继续持有引用，直到最后一个映射退出才释放底层内存。每次从文件查找地址时还要确认范围，没有同一地址的通用全局通行证。

这四步涉及 `drivers/k230-memory/mmz.rs`、Linux 平台的 DMA/VMA 操作，以及 `libmmz` 的兼容处理。同步范围要做溢出检查，避免 `address + length` 回绕。把申请者、DMA 使用者、mmap 读者都写入生命周期图，才能分析何时释放与维护缓存。[Rust 内存驱动目录](https://github.com/Rongkangqi/k230_linux_rust/tree/main/drivers/k230-memory)

## 缓存同步、写屏障、等待完成分别解决什么

| 操作 | 它在解决的风险 | 什么时候做 |
| --- | --- | --- |
| 缓存同步 | CPU 脏缓存尚未写回，或 CPU 手里有过期副本 | 按方向在 CPU 与设备交接时同步缓冲 |
| `dma_wmb()` | 设备先看到 START 或描述符有效标记，再看到部分内容 | 发布一致性描述符之后，启动 DMA 之前 |
| 等待完成和清理 | 设备仍在读写，或者 IRQ 回调仍引用描述符 | 看到匹配的完成状态，或停止、同步后，才读结果和释放 |

检查旋转问题时先确定实际尺寸和 FourCC。AR24 是一个 32 位平面；NV12 有 Y 平面和交错 UV 平面，各有步长及有效高度。90°/270° 交换目标的宽高，源端与目标端的地址范围应该用各自的行跨度计算。若 Y 正常而 UV 异常，先查子采样尺寸、plane offset 和下一 LLT 节点。

## 单独验证 GDMA，再验证整板

```sh
# 在项目根目录，从主机推脚本到板端。
adb push scripts/verify-mmz.py /tmp/verify-mmz.py
adb shell 'python3 /tmp/verify-mmz.py'
adb push scripts/verify-gdma.sh /tmp/verify-gdma.sh
# 运行旋转前退出独占 DRM 的预览。
adb shell 'sh /tmp/verify-gdma.sh'
```

普通 YOLOv8 预览能走原方向扫描，所以先用独立 GDMA 用例覆盖 AR24 和 NV12 旋转。测试时看 `PLIC 140` 和 GDMA 的完成位，避免误把共享线上 SDMA 的中断当作 GDMA 完成。若旋转结束又等待超时，区分中断状态被提前清掉、完成未交付、以及硬件无源数据。然后用固定模型输入和实时预览验证原有调用链。[SDMA 与 GDMA 的共享中断](14-PDMA-and-SDMA)
