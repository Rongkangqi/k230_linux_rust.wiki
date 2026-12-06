# 从寄存器模型到 Rust 真机驱动

用 I²C0 读取 GC2093 ID 做完整练习。你的第一版在主机上让一段 Rust 状态机通过模拟寄存器测试。第二版把同一项事务接到 Linux 已有 DesignWare 驱动。最后通过镜像、设备和请求三层证据，确认代码确实在 C908 上运行。

![从硬件契约、主机模拟和定义 FFI 到交叉编译、烧录和真机回归](./images/rust-driver-workflow.png)

## 先把要验证的请求写成契约

| 约定 | 这个例子里的内容 |
| --- | --- |
| 启动条件 | 底板上电，I²C0 时钟和 pinmux 已启用，GC2093 在可响应的状态 |
| 输入 | 7 位设备地址 `0x7E`，16 位寄存器索引 `0x03F0` 或 `0x03F1` |
| 硬件动作 | 写入大端索引字节，发 repeated START，读取一个字节并结束传输 |
| 成功输出 | 两字节 `20 93` 拼成 `0x2093`，IRQ 版本推进 PLIC 源 21 |
| 失败语义 | NACK、TX_ABRT、提前 STOP、等待超时要有错误返回；重试前收回请求、屏蔽设备 IRQ 并同步 handler |

这样设计以后，先实现可测的小单元。总线枚举、时钟、电源、Linux 适配器、设备文件和 ISP 服务由各自环节管理，逐个验证即可。

## 第一关 · 在 WSL 跑模拟寄存器

```bash
# 从项目仓库根目录执行。
cargo test --locked --offline --manifest-path labs/dw-i2c/Cargo.toml
cargo test --locked --offline --manifest-path drivers/k230-i2c0/Cargo.toml
```

先读 `labs/dw-i2c/src/lib.rs` 的 `RegisterIo`。硬件版本和测试替身提供同样的接口。测试替身记录对寄存器的写入，按剧本返回状态，让你能核对写选择器、重复起始、收到 abort 和超时后的行为。主机测试中的假寄存器按需要模拟硬件副作用。例如读某个寄存器会清除中断，向 W1C 位写 1 才会应答。

```rust
// 仿照实验的最小接口。读写实现分别交给硬件桥和测试替身。
trait RegisterIo {
    fn read(&mut self, offset: u32) -> u32;
    fn write(&mut self, offset: u32, value: u32);
}
```

运行具体测试时，用 `cargo test sends_selector_and_restart_read --manifest-path labs/dw-i2c/Cargo.toml`。打开这个测试，尝试解释为什么索引发两次写，读命令又要带 RESTART，最后读到 STOP 后才能完成。继续看内核 IRQ 版测试 `irq_fills_commands_and_stop_drains_final_rx`，对照处理函数接到设备事件的时机。[模拟实验源码](https://github.com/Rongkangqi/k230_linux_rust/blob/main/labs/dw-i2c/src/lib.rs) · [真实状态机的主机用例](https://github.com/Rongkangqi/k230_linux_rust/blob/main/drivers/k230-i2c0/tests.rs)

## 第二关 · 给 Linux 与 Rust 各自分配职责

1. 保留 Linux 平台驱动的探测、时钟、复位、内核 IRQ 注册、等待队列和退出路径。它们关联整个子系统的生命周期。
2. Rust 处理明确的 IP 规则。把寄存器位、状态机、溢出检查和 errno 转换聚在一起。MMIO 使用桥接的 `readl/writel` 或设备需要的访问宽度。
3. 对 FFI 边界明确结构布局、指针有效期、谁持锁、谁可睡眠、谁负责释放设备或调用者拥有的缓冲。`unsafe` 声明由调用方满足的条件时，测试失败路径也要配套核对。
4. 调整到 IRQ 实现后，增加共享 IRQ、RX 背压、过早 STOP、abort 优先、超时后重入等测试。用模型测试固定设备动作，用真机证明时钟、引脚、IRQ 和 DMA 的路由。

本仓库内核对象以 `riscv64imac-unknown-none-elf` 生成并按 LP64 软浮点边界链接。用户态 Rust YOLOv8 及 GC2093 ISP 插件用 Linux 目标与对应 SDK ABI。两类对象的启动环境不同。对准 ABI、链接脚本和设备树可避免程序编译成功却运行不起来。[I²C0 内核桥接和最终符号](https://github.com/Rongkangqi/k230_linux_rust/blob/main/docs/rust-i2c0.md)

## 第三关 · 证明改动进入了正在运行的板

```bash
rustup target add riscv64imac-unknown-none-elf riscv64gc-unknown-linux-gnu
bash scripts/build-image.sh /path/to/wsl-sdk-build 12

# 在宿主机对刚生成的镜像记录 SHA-256。
sha256sum /path/to/wsl-sdk-build/output/k230_canmv_dongshanpi_lpddr4_defconfig/images/sysimage-sdcard.img
```

在 Buildroot 的 Linux 构建目录用 `readelf -h vmlinux` 核对架构，用 `grep 'k230_i2c_rust_' System.map` 找实际链接符号。设备树最终产物仍要验证 I²C0 compatible，因为只有匹配以后才会选择 Rust 路径。修改已解包 SDK 时按项目教程应用补丁或使用新的固定版本构建目录。 [WSL 构建与烧录步骤](https://github.com/Rongkangqi/k230_linux_rust/blob/main/docs/rust-yolov8-aimaix.md)

按板级流程独立烧录，进 Linux 后用下列命令核对根分区、设备名与真实中断。镜像如果来自其他测试阶段，先看日志标签。

```sh
cat /proc/cmdline
cat /sys/class/i2c-adapter/i2c-0/name
dmesg | grep 'Rust IRQ master'
grep '91405000.i2c' /proc/interrupts
gc2093-probe
grep '91405000.i2c' /proc/interrupts
```

## 怎么把同样的方法用在其他 IP

| 想改的模块 | 适合先移植的单元 | 真机证据 |
| --- | --- | --- |
| DMA | 描述符编码、地址范围、W1C 解码 | 固定数据、边界保护、完成 IRQ 和取消回收 |
| CSI 或 DSI | 确定的寄存器序列和状态判断 | 日志、实际 pixel stream、已知图样和物理屏幕 |
| 音频或 SARADC | 格式、时钟计算、启动和超时状态机 | PCM 长度和 period IRQ、IIO 码值与重复批测试 |
| 新接入的 IP | 查 DT binding、已有 C 驱动和 Linux 子系统接口 | 能重复的首个读写、失败后恢复、其他应用不被破坏 |

模型测试可复现设备协议，硬件回归确认真实接线、时钟与完成事件。把两者的通过条件分别写进 [实验记录](06-Bring-Up-Labs)，下一次回头查问题时就有可对照的基线。
