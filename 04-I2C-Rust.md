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

标准 Linux 平台驱动继续负责 probe、regmap、设备树匹配、时钟和电源管理。C 桥接层持有运行时 PM 和设备锁，把有效的 `i2c_msg` 结构交给 Rust。Rust 设置 `IC_TAR`，写 `IC_ENABLE` 使能控制器。早期轮询版在请求期间屏蔽中断，通过 TFNF 和 RFNE 观察 TX/RX FIFO。当前版本启用需要的事件 mask，由 IRQ 触发 `IC_DATA_CMD` 的读写命令补充和 RX 数据回收。两个版本都跟踪已入队的读命令和已从 RX 读取的字节，最后核对 STOP 和控制器状态。TX_ABRT 路径先保存 `IC_TX_ABRT_SOURCE` 再清除，超时后尝试有界地终止并回收请求。

本项目第一阶段支持同一 7 位目标的非空普通读写消息。其他总线继续选常规 DesignWare 算法。真正的量产 IP 适配还需要覆盖 SMBus、10 位寻址、总线恢复配线、并发负载、耗电恢复、长时间轮询的延迟和设备支持矩阵。硬件寄存器布局、超时和错误映射见 [源码](https://github.com/Rongkangqi/k230_linux_rust/tree/main/drivers/k230-i2c0)。

## 在 AIMaix 上验证

启动中断版镜像后在 `/sys/class/i2c-adapter/i2c-0/name` 查找 `K230 Rust DesignWare I2C (IRQ)`。运行 `gc2093-probe` 前后比较 `/proc/interrupts` 中 `91405000.i2c` 的计数。另见 [I²C0、PLIC 和 C908 的详细路径](07-I2C0-PLIC-C908) 和 [真机验证文档](https://github.com/Rongkangqi/k230_linux_rust/blob/main/docs/rust-i2c0.md)。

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

## 逐字节跟踪 Linux 的组合读

![GC2093 的 0xFC 写地址、START 以及传感器第九拍拉低 SDA 的示意波形](./images/gc2093-i2c-timing.png)

| `i2c_msg` 字段 | 第一条消息 | 第二条消息 |
| --- | --- | --- |
| `addr` | `0x7e` | `0x7e` |
| `flags` | 写，`0` | `I2C_M_RD` |
| `len` | `2` | `1` |
| 数据 | `[0x03, 0xf0]` | 接收单字节 `0x20` |

紧接着以 `[0x03, 0xf1]` 再读一组，结果是 `0x93`。拼成 ID 时先把高字节左移 8 位，再合入低字节，得到 `0x2093`。地址和寄存器索引是不同的字段。主机把 7 位 `0x7E` 左移后添加读写位，所以逻辑分析仪按 8 位解码时看到 `0xFC/0xFD`。本项目直接向 Linux 提交 `0x7E`，也以它作为 `IC_TAR` 的目标地址。[探测工具中实际的地址和消息构造](https://github.com/Rongkangqi/k230_linux_rust/blob/e3015258371b5d04bb6d0a9b81d23084689c1ccb/labs/gc2093-probe/src/main.rs)

分析仪出现写地址 NACK 时，寄存器序列还未开始。若地址应答、第二个索引字节 NACK，则把关注点移到传感器寄存器协议、时序和上电状态。若直到读数据才失败，检查 repeated START、读命令数量、RX FIFO 和 STOP。末尾由主机发出的 NACK 是一次单字节读取的正常结束。

## 现行中断版的三层源码

1. `boards/aimaix/0063-k230-rust-i2c0.patch` 接入 Linux DesignWare 平台驱动，完成 DT 匹配、IRQ 注册、运行期电源管理和 completion。
2. `drivers/k230-i2c0/kernel.rs` 验证消息参数并连接 C ABI。等待超时、NACK 和仲裁失败等走 Linux errno，供调用者决定是否重试。
3. `drivers/k230-i2c0/engine.rs` 计算寄存器命令，保存 TX/RX 进度，由设备中断推进。原版轮询状态机的离线模型在 `labs/dw-i2c`。 [I²C0 驱动目录](https://github.com/Rongkangqi/k230_linux_rust/tree/e3015258371b5d04bb6d0a9b81d23084689c1ccb/drivers/k230-i2c0)

```sh
# 在 WSL 和项目根目录执行两套主机测试。
cargo test --locked --offline --manifest-path labs/dw-i2c/Cargo.toml
cargo test --locked --offline --manifest-path drivers/k230-i2c0/Cargo.toml

# 在板上读取运行中适配器与 IRQ 前后差值。
cat /sys/class/i2c-adapter/i2c-0/name
grep '91405000.i2c' /proc/interrupts
gc2093-probe
grep '91405000.i2c' /proc/interrupts
```

前两条测试可在没有板子的情况下检查访问顺序与边界。上板时优先定向读取两个已知 ID 寄存器，避免通用扫描和向传感器写控制寄存器。若 ID 成功而没有像素，沿 CSI 到应用继续检查。[PLIC 和 CPU 中断](07-I2C0-PLIC-C908) · [相机到屏幕的分段实验](05-Camera-to-Display)
