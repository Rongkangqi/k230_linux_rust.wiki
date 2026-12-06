# I²C0 入门和 Rust 实现

## 什么叫「读摄像头 ID」

I²C 控制器拉低 SDA 或 SCL，由上拉提供高电平。SCL 为高时 SDA 从高变低通常表示 START。每传输 8 位，第九个 SCL 用于接收端应答，接收端把 SDA 拉低表示 ACK。写寄存器选择器时摄像头接收字节，读取时摄像头发送字节。最后一个读字节由主机用 NACK 结束，再发 STOP。线上的地址字节包含 7 位地址与 R/W 位。工具使用 7 位地址 `0x7e`，如果分析仪按 8 位地址显示，写/读字节分别是 `0xfc` 和 `0xfd`。

GC2093 的寄存器索引为 16 位，先发高字节。用两个事务分别读取 `0x03f0`、`0x03f1`。两次组合读的返回值分别应为 `0x20` 和 `0x93`。

```text
S | 0xFC | ACK | 0x03 | ACK | 0xF0 | ACK | Sr | 0xFD | ACK | 0x20 | NACK | P
S | 0xFC | ACK | 0x03 | ACK | 0xF1 | ACK | Sr | 0xFD | ACK | 0x93 | NACK | P
```

`Sr` 是 repeated START，寄存器选择与读取之间一直占用总线。Linux 用 `I2C_RDWR` 把两条 `i2c_msg` 合成这个事务。此模组提供 24 MHz 时钟，GPIO11 解除 PWDN 后物理为高，RESET 串联 R7 为未装。若不能读，先在 probe 中辨认 I²C0，再用逻辑分析仪看 SCL、SDA 和第九拍，必要时同时看 PWDN。

## 一条 Linux 请求经过哪些代码

```mermaid
flowchart LR
    A["gc2093-probe 或 ISP 服务"] --> B["/dev/i2c-0 · i2c-dev"]
    B --> C["Linux I²C core · adapter 互斥"]
    C --> D["DesignWare 平台驱动 · 时钟、regmap、PM"]
    D --> E["Rust 状态机 · FIFO、RESTART、STOP"]
    E --> F["I²C0 寄存器 → SCL/SDA → GC2093"]
```

标准 Linux 平台驱动继续负责 probe、regmap、设备树匹配、时钟和电源管理。C 桥接层持有运行时 PM 和设备锁，把有效的 `i2c_msg` 结构交给 Rust。Rust 从 `IC_TAR` 设定目标，配置 `IC_INTR_MASK` 关闭此路径的中断，写 `IC_ENABLE`，随后通过 `IC_DATA_CMD` 排入读写命令。TFNF 表示还有 TX FIFO 空位；RFNE 表示可取 RX 数据。软件需要跟踪已入队的读命令和已从 RX 读取的数据，减少 RX 溢出的风险。最后检查 STOP 和控制器空闲，再关控制器。TX_ABRT 路径先保存 `IC_TX_ABRT_SOURCE` 再清除，超时尝试中止再关闭，并由 Linux 桥接按可用配置进行恢复。

本项目第一阶段支持同一 7 位目标的非空普通读写消息。其他总线继续选常规 DesignWare 算法。真正的量产 IP 适配还需要覆盖 SMBus、10 位寻址、总线恢复配线、并发负载、耗电恢复、长时间轮询的延迟和设备支持矩阵。硬件寄存器布局、超时和错误映射见 [源码](https://github.com/Rongkangqi/k230_linux_rust/tree/main/drivers/k230-i2c0)。

## 在 AIMaix 上验证

启动镜像后用 `cat /sys/class/i2c-adapter/i2c-0/name` 看到 `K230 Rust DesignWare I2C`，再运行 `gc2093-probe`。本次真机在 `0x7e` 读出 `0x2093`；YOLOv8 的 320 和 640 模型各向 AML020T 的 DRM 模式提交 30 帧。持续预览开启时，读取 ID 同样成功。构建命令、镜像哈希及日志见 [真机验证文档](https://github.com/Rongkangqi/k230_linux_rust/blob/main/docs/rust-i2c0.md)。

## 把故障缩小到一层

| 现象 | 从哪里开始 |
| --- | --- |
| 没有 `/dev/i2c-0` | 核对 `i2c-dev`、DTS status、别名、平台驱动 probe、时钟 |
| 完全没有 SCL 跳变 | 读 pinmux、时钟/reset，确认访问的是 I²C0 |
| SCL 跳变，地址 NACK | 看 7 位地址、摄像头供电、PWDN、排线、模组时钟和上拉 |
| 地址 ACK，读出错字节 | 看 16 位寄存器索引顺序、repeated START 和最后一个读字节 |
| 多帧后偶发超时 | 用驱动日志、分析仪、负载做关联，检查 FIFO、clock stretching、恢复以及调度延迟 |
| ID 正常而无画面 | 继续查 sensor stream-on、CSI lane、ISP 及视频节点 |

先做软件回归，制造 NACK、TX 背压、RX 超时以及无法关闭，检查寄存器访问次序和错误码。上板后再确认 adapter 名、ID 读值，最后对接视频全链路。生产设备上应让已注册的 adapter 继续拥有 I²C 寄存器。
