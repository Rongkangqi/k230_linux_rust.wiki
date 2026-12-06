# 怎样对接一个 SoC 控制器

控制器是 CPU 访问的一块硬件逻辑。例如 I²C 控制器能把内核写入的命令翻译成 SCL/SDA 波形，SDHCI 把块请求翻译成卡命令和 DMA 传输。先学通用接入步骤，再按实际 IP 的 binding、手册和驱动了解差异。

## 第一层 · 硬件、电源和引脚

从外设引脚倒查核心板。列出电源和电压域、复位极性、启动先后、输入输出方向、外部晶振/芯片 MCLK、上拉/下拉。I²C 的开漏总线需要上拉和合适的电容，SPI 需要核对 CPOL/CPHA、CS 极性与保持时间，UART 要匹配电平和波特率，CSI/DSI 要核对差分对、lane 顺序、PHY 状态和链路速率。GPIO 默认值还与 bootloader 的 pinmux、上电后短暂的高阻状态有关。

把 chip pad 复用成期望功能后才能连接到 IP。复用切换到 I²C 功能时，需要检查 pinctrl 同时配置输入和有效上拉。选择其他总线前查设计是否与背光、SPI 或现有串口共用 pad。Linux GPIO descriptor 的逻辑值会按 `GPIO_ACTIVE_LOW` 转换为物理电平。

## 第二层 · 资源怎样交给内核

SoC DTSI 通常描述 IP 的 `compatible`、`reg`、interrupt、clock/reset 和总线窗口。板级 DTS 补上 pinmux、连接器、器件地址、电压、端点、启用状态及别名。以 I²C0 为例，`reg = <0x0 0x91405000 0x0 0x1000>` 表示在父总线两个 address cell 和两个 size cell 的约定下，基址 `0x91405000`，长度 `0x1000`；若经过桥接总线，要用其 `ranges` 做地址翻译。I²C 设备自己的 `reg` 常表示总线地址，MIPI media `endpoint` 描述链路关联。DT 数字的含义由父节点和 binding 决定。

驱动匹配 `of_match_table` 后执行 probe，先获取 MMIO、regmap、pinctrl、clock/reset、regulator、IRQ 和 DMA 等资源，再向框架注册 adapter、host 或子设备。遇到 `-EPROBE_DEFER` 查资源 provider 的 probe。退出和挂起时要完成并发停止、关闭中断、排空缓冲，恢复时按顺序重新供电、开时钟、解除复位、恢复配置。

```sh
# 在宿主机，先查看最后被编入镜像的设备树。
fdtget -t s k.dtb /soc/i2c@91405000 compatible
fdtget -t x k.dtb /soc/i2c@91405000 reg
dtc -I dtb -O dts -o live-image.dts k.dtb
# 在板上核对 Linux 设备与驱动的关联。
cat /sys/class/i2c-adapter/i2c-0/name
readlink -f /sys/bus/platform/devices/91405000.i2c/driver
cat /proc/interrupts
```

## 第三层 · MMIO、IRQ 与错误

寄存器一般按 byte offset 从 IP 基址读取。逐项记住字段是只读、只写、读清、写 1 清除 (W1C) 还是读改写。混合有 W1C 和普通 R/W 位时，直接读改写可能清掉刚到的中断。Linux 提供 `ioremap`、`readl/writel` 和 `regmap` 来处理适用的映射、访问宽度和 I/O 语义。`volatile` 限制编译器优化访问，但外设执行顺序、CPU 内存排序、posted write 何时生效还要结合总线与 Linux API，必要时读取确认寄存器。

中断路径可按「IP 状态 → 本地 MASK → 中断控制器 → CPU trap → handler → 清源」逐级追。比较传输前后的 `/proc/interrupts`、外设的原始/屏蔽状态和实际引脚。对于电平触发外设，未清原因会再次中断；对于边沿触发，极性或时机错误可能漏掉第一次事件。用轮询 bring-up 时仍要读状态和故障位，明确超时、错误恢复及 CPU/延迟代价。

## 第四层 · DMA、缓存和带宽

DMA 跳过 CPU 的逐字节搬运，设备仍须看到正确的地址和数据。Linux 中用 `dma_map_*` 或一致性分配 API，以适当方向同步，完成后解映射。描述符须核对位宽、对齐、长度、段边界、owner 位与完成通知。先写数据及描述符，再通过相应内存屏障发布所有权，最后写门铃。消费端取得完成状态后再读取写回数据。不要用 `virt_to_phys` 代替设备的 DMA API。

视频多个 IP 共用一帧时，用 DMA-BUF 传递缓冲所有权或 handle。格式、行 stride、平面偏移、色彩矩阵和 fence 同样是接口。带宽估算先计算 `宽 × 高 × 每像素平均字节数 × 帧率`，再乘上 capture、预处理、推理和 display 的读写次数。比如 640×360 的 RGB888 在 30 fps 单次线性读或写约 20.7 MB/s，实际还有 padding 和额外复制。

## 按 IP 选择验证点

| 分组 | 重点 | 接入后应能给出的证据 |
| --- | --- | --- |
| UART、I²C、SPI、GPIO | 电压、复用、总线时序、地址或片选、GPIO 极性 | UART 字符、I²C ID/ACK 波形、SPI JEDEC/cmd response、引脚电平 |
| PWM、ADC、RTC、WDT | PWM 周期和占空比，ADC 基准/增益，RTC 电源，WDT 超时及复位域 | 示波器波形、已知电压的采样、掉电计时结果、专门测试的复位原因 |
| SDHCI、eMMC、SDIO | power/reset、1.8/3.3 V、总线位宽、UHS/HS时序和 tuning | 枚举速度、读写与 CRC、根分区挂载、压力测试 |
| USB | VBUS、PHY、role/ID、gadget UDC 或 host | 枚举描述符、设备角色、传输和重新插拔 |
| I²S、PDM、音频 codec | BCLK/LRCLK、主从、采样格式、DMA period、功放与 mic 偏置 | ALSA 声卡、已知频率 PCM、录放和丢帧计数 |
| CSI、ISP、AI2D、KPU、VO、DSI | 像素格式、MIPI lane、buffer 所有权、分辨率、DRM modeset | 摄像头帧、输入输出张量、屏幕扫描和 framebuffer |
| PLIC、定时器、DMA、安全 IP | 权限、映射范围、可用服务和错误路径 | IRQ 计数、timer 延迟、DMA 校验，TRNG/加密框架的识别状态 |

逐项基址、Linux 驱动与接口，见项目的 [控制器接入文档](https://github.com/Rongkangqi/k230_linux_rust/blob/main/docs/controllers.md) 与 [实际 DTB 索引](https://github.com/Rongkangqi/k230_linux_rust/blob/main/docs/aimaix-dtb.md)。需要电气绝对值、保留位或 DMA 细节时读芯片版本对应的官方 TRM。

## 走一遍 I²C0 的资源查找

![原理图和 TRM 里的资源经设备树交给 Linux probe，再通过子系统核对](./images/dt-probe-path.png)

设备树里的 `compatible` 参与选择驱动，`reg` 给出资源窗口，`interrupts` 要按父中断控制器的 binding 解码。`clocks`、`resets`、`dmas` 中的 phandle 连接到供给者。`pinctrl-0` 应用该节点的外部引脚配置。以 I²C0 为例，SoC 提供 `0x91405000` 窗口和 PLIC 源 21，底板选择 SCL/SDA 引脚，项目板级补丁再使该节点选择 Rust 传输路径。写法、引脚编号和频率以当前镜像的 DTB 为准。[真机 DTB 索引](https://github.com/Rongkangqi/k230_linux_rust/blob/main/docs/aimaix-dtb.md)

编译后的 `k.dtb` 可以在 WSL 用 `dtc` 反编译。DTS 中一个高 32 位和一个低 32 位的地址 cell，需要按父节点的 `#address-cells` 拼接。大小由 `#size-cells` 决定，中间还有总线 `ranges` 转换。I²C 总线下面，传感器的 `reg` 通常描述 7 位从地址。相同的属性名在不同总线上的含义由 binding 决定。

```sh
# 在 WSL，定位实际用于启动的产物。
dtc -I dtb -O dts k.dtb -o running-layout.dts
fdtget -t x k.dtb /soc/i2c@91405000 reg
fdtget -t x k.dtb /soc/i2c@91405000 interrupts

# 在板上，确认实际匹配和驱动绑定。
tr '\000' '\n' < /proc/device-tree/soc/i2c@91405000/compatible
readlink /sys/bus/platform/devices/91405000.i2c/driver
cat /sys/class/i2c-adapter/i2c-0/name
grep '91405000.i2c' /proc/interrupts
```

这组输出把四个阶段连在一起。节点进入最终 DTB 后，平台设备才可能实例化。`driver` 符号链接出现表示已经绑定，adapter 名表示 I²C 子系统已取得该控制器。数值明确增长时再核对请求是否正常完成。

## probe 和工作函数各自负责什么

1. 注册驱动及匹配表。内核收到 device 后匹配 compatible。时钟、电源、复位、DMA 提供者还未就绪时可能看到延迟探测，先核对资源依赖。
2. probe 取得资源并建立持久对象。用 `devm_platform_ioremap_resource()` 等 Linux API 创建有效的 MMIO 映射，按手册启用电源和时钟并解除复位。注册 IRQ 时要避免半初始化状态下已有设备中断。
3. 子系统为用户程序提供入口，例如 I²C adapter、V4L2 设备、DRM connector 或 ALSA PCM。真正工作时获取运行期电源引用，从已知状态启动事务，结束后再释放引用。
4. 出错或卸载时停止新请求、屏蔽设备源并同步 IRQ、取消 DMA 与回调、归还引用，最后关时钟或移除映射。错误路径必须按对象获取的反顺序处理已经取得的资源。

## 用同一张故障表排除三类问题

| 现象 | 先收集 | 能排除或缩小到哪一步 |
| --- | --- | --- |
| 板上找不到预期设备 | Linux `model`、`compatible`、`status` 与设备路径 | 确认烧录镜像与最终 DTB，再查匹配及资源提供者 |
| 设备节点存在但读取超时 | 对照 `dmesg`、外部波形、IRQ 前后差值 | 区分控制命令是否发出、外设是否响应、完成事件是否交付 |
| DMA 完成但图像或音频错乱 | 格式、stride、有效字节、DMA 方向、同步与读回 | 区分硬件搬运成功、数据布局错误和缓存可见性 |
| 偶发崩溃或停止后才报错 | 释放时序、最后一次 IRQ、VMA 和在飞引用 | 检查设备或回调是否还握有缓冲区地址 |

练习时任选一个设备，按这张表写出预期 DTB、工作入口、一次成功事件以及失败后的回收路径。[Rust 驱动移植练习](16-From-Model-to-Rust-Driver)
