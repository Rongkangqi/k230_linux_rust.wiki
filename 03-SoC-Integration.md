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
