# Elsa · 嵌入式软件工程师

[English](README.md) · **简体中文** · [项目目录](#完整仓库目录) · [Fork 与参考项目](#fork-与参考项目)

我用 C 和 C++ 开发电动汽车充电系统的固件，工作范围从 MCU 驱动、RTOS 任务到车桩通信协议。调试时，我经常要回答三个问题：波形从哪里开始变化？充电流程卡在哪一步？板子上跑的是哪个版本？这里的许多工具就来自这些问题。

**在线体验：** [回放兆瓦充电过程](https://elsa-is-my-muse.github.io/MCS/software/demo.html) · [试用模拟特斯拉控制台](https://elsa-is-my-muse.github.io/muse-can/) · [用样本交易测试告警](https://elsa-is-my-muse.github.io/crypto-whale-monitor/)

<p align='center'>
  <a href='https://github.com/Elsa-is-My-Muse/ELSA_SEGGER_RTT'><img src='assets/rtt-waveforms.png' width='55%' alt='ELSA SEGGER RTT 调试工作台中的多通道波形'></a>
  <a href='https://elsa-is-my-muse.github.io/muse-can/'><img src='assets/musecan-console.png' width='41%' alt='MuseCAN Studio 模拟特斯拉车主控制台'></a>
</p>

## 完整仓库目录

截至 2026 年 12 月 12 日，共有 [49 个公开仓库](https://github.com/Elsa-is-My-Muse?tab=repositories)，其中 [13 个非 Fork 仓库](https://github.com/Elsa-is-My-Muse?tab=repositories&type=source)（含本主页）和 [36 个 Fork 仓库](https://github.com/Elsa-is-My-Muse?tab=repositories&type=fork)。

### 固件开发工具

**[ELSA SEGGER RTT](https://github.com/Elsa-is-My-Muse/ELSA_SEGGER_RTT)** · 用 Python 和 Qt 开发的调试工作台，可记录 J-Link RTT 或串口输出，绘制最多 8 个通道的波形，测量选中区间并导出 CSV。没有开发板也能[用模拟信号试跑](https://github.com/Elsa-is-My-Muse/ELSA_SEGGER_RTT#quick-start)。[使用手册](https://github.com/Elsa-is-My-Muse/ELSA_SEGGER_RTT/blob/main/docs/usage.md)

**[Firmware Release for VS Code](https://github.com/Elsa-is-My-Muse/vscode-firmware-release)** · 在 Windows 上从 VS Code 调用项目自带的 `build_release.bat`，识别固件版本并定位生成的 ZIP 包。界面支持英文、简体中文和繁体中文。[下载 VSIX](https://github.com/Elsa-is-My-Muse/vscode-firmware-release/releases/latest) · [中文配置说明](https://github.com/Elsa-is-My-Muse/vscode-firmware-release/blob/main/README.zh-CN.md)

**[Keil Builder](https://github.com/Elsa-is-My-Muse/keil_builder)** · 在 Windows 命令行中查找 Keil MDK 工程，选择编译目标，收集固件文件和构建日志。

**[C/C++ 编码规范](https://github.com/Elsa-is-My-Muse/user-c-cpp-style)** · 我在项目中使用的编码约定，涵盖大括号、模块前缀、英文注释与日志，以及如何保留源文件的原始编码。

### 充电通信与硬件安全

**[MCS Lab](https://github.com/Elsa-is-My-Muse/MCS)** · 在浏览器或 Python 中回放兆瓦充电场景，观察功率受限或故障恢复时的功率和累计电量曲线。这是教学模型，不是充电协议栈。[SECC 与 EVCC 参考笔记](https://elsa-is-my-muse.github.io/MCS/) · [快速上手](https://github.com/Elsa-is-My-Muse/MCS/blob/main/software/QUICKSTART.md)

**[V2ICP Lab · VDV 261](https://github.com/Elsa-is-My-Muse/v2icp-lab)** · 通过 IPv6、TLS 和 HTTP 连接模拟 EVCC、中继和后台。在本地仪表盘中单步查看通信过程、注入故障并导出脱敏报告。[快速上手](https://github.com/Elsa-is-My-Muse/v2icp-lab/blob/master/docs/quickstart.md) · [硬件接入](https://github.com/Elsa-is-My-Muse/v2icp-lab/blob/master/docs/hardware-integration.md) · [适用范围](https://github.com/Elsa-is-My-Muse/v2icp-lab/blob/master/docs/sources-and-limitations.md)

**[PLC-PHY-Lab](https://github.com/Elsa-is-My-Muse/PLC-PHY-Lab)** · 用 HackRF One 和 GNU Radio 采集 CP–PE 通路上的 HomePlug Green PHY 信号，离线分析 IQ 数据，对比实测频谱和信噪比。[实验目录](https://github.com/Elsa-is-My-Muse/PLC-PHY-Lab/blob/main/experiments/README.md) · [功率谱密度与信噪比实测](https://github.com/Elsa-is-My-Muse/PLC-PHY-Lab/blob/main/experiments/EXP-0025-current-psd-snr-offset/README.md)

**[SE050E Crypto Middleware](https://github.com/Elsa-is-My-Muse/se050e-crypto-middleware)** · 面向 NXP SE050E 安全芯片的可移植 C99 密码学中间件，集成 PSA Crypto 和 Mbed TLS，提供基于 AT32F435 和 RT-Thread 的参考移植。[集成说明](https://github.com/Elsa-is-My-Muse/se050e-crypto-middleware/blob/main/README.md) · [CI 构建](https://github.com/Elsa-is-My-Muse/se050e-crypto-middleware/actions/workflows/ci.yml)

### 车辆与数据工具

**[MuseCAN Studio](https://github.com/Elsa-is-My-Muse/muse-can)** · 体验模拟特斯拉控制台，用 DBC 文件解码 CAN 报文并绘制信号曲线。实车控制使用 Tesla Fleet API，兼容性仍待车主验证。[在线体验](https://elsa-is-my-muse.github.io/muse-can/) · [下载](https://github.com/Elsa-is-My-Muse/muse-can/releases) · [车辆接入](https://github.com/Elsa-is-My-Muse/muse-can/blob/main/docs/tesla.zh-CN.md)

**[Crypto Whale Monitor](https://github.com/Elsa-is-My-Muse/crypto-whale-monitor)** · 自部署的链上大额交易监控工具，可追踪交易所资金流向和稳定币事件、核对原始交易并发送 Telegram 告警。[浏览器演示](https://elsa-is-my-muse.github.io/crypto-whale-monitor/)仅使用模拟数据，不发送通知。[部署说明](https://github.com/Elsa-is-My-Muse/crypto-whale-monitor/blob/main/docs/DEPLOYMENT.md) · [数据来源与局限](https://github.com/Elsa-is-My-Muse/crypto-whale-monitor/blob/main/docs/DATA_AND_LIMITATIONS.md)

**其他仓库：** [抓包样本](https://github.com/Elsa-is-My-Muse/pcap_packs) · [C++ 库（空仓库）](https://github.com/Elsa-is-My-Muse/elsa-cpp-standard-library) · [主页源码](https://github.com/Elsa-is-My-Muse/Elsa-is-My-Muse)

### Fork 与参考项目

以下仓库均 Fork 自其他开发者的项目。展开分类即可浏览，各仓库均标明了上游来源。

<details>
<summary><strong>EV 充电与能源系统</strong> · 12 个仓库</summary>

| 仓库 | 方向 |
| --- | --- |
| [everest-core](https://github.com/Elsa-is-My-Muse/everest-core) | EVerest 充电控制模块。 |
| [libocpp](https://github.com/Elsa-is-My-Muse/libocpp) | OCPP 的 C++ 实现。 |
| [ocpp](https://github.com/Elsa-is-My-Muse/ocpp) | C 语言 OCPP 客户端实现。 |
| [libevse-security](https://github.com/Elsa-is-My-Muse/libevse-security) | EVSE 证书与安全支持。 |
| [pyPLC](https://github.com/Elsa-is-My-Muse/pyPLC) | 基于 Python 的 CCS 充电通信实验。 |
| [OpenV2Gx](https://github.com/Elsa-is-My-Muse/OpenV2Gx) | 带命令行接口的 OpenV2G 衍生项目。 |
| [wifi15118](https://github.com/Elsa-is-My-Muse/wifi15118) | 无线网络上的 EVCC / SECC 通信。 |
| [ccs32clara-chademo](https://github.com/Elsa-is-My-Muse/ccs32clara-chademo) | 面向 CCS2 转 CHAdeMO 适配器的 STM32 / QCA7005 固件。 |
| [dc-charging-station](https://github.com/Elsa-is-My-Muse/dc-charging-station) | 双向直流充电站的软件栈。 |
| [gbt27930-2015](https://github.com/Elsa-is-My-Muse/gbt27930-2015) | GB/T 27930-2015 CAN 报文解析。 |
| [Battery-Emulator](https://github.com/Elsa-is-My-Muse/Battery-Emulator) | 用于固定式储能的电动车电池集成项目。 |
| [Stm32-vcu](https://github.com/Elsa-is-My-Muse/Stm32-vcu) | 用于电动车改装项目的 STM32 整车控制器。 |

</details>

<details>
<summary><strong>PLC 抓包与协议分析</strong> · 6 个仓库</summary>

| 仓库 | 方向 |
| --- | --- |
| [WT32-ETH01 / QCA7000 bridge](https://github.com/Elsa-is-My-Muse/wt32eth01-ethernet-to-qca7000-bridge) | 面向 QCA7000 / QCA7005 的 WT32-ETH01 以太网 / SPI 桥接实验。 |
| [v2g-sniffing](https://github.com/Elsa-is-My-Muse/v2g-sniffing) | EV / EVSE 流量捕获与 SLAC 网络参数工具。 |
| [AcCCS](https://github.com/Elsa-is-My-Muse/AcCCS) | EVCC / SECC 通信与模拟工具集。 |
| [V2GEvil](https://github.com/Elsa-is-My-Muse/V2GEvil) | V2G 通信评估工具。 |
| [V2GInjector](https://github.com/Elsa-is-My-Muse/V2GInjector) | V2G 电力线网络报文捕获与注入工具。 |
| [HomePlugPWN](https://github.com/Elsa-is-My-Muse/HomePlugPWN) | HomePlug AV 协议与安全研究工具。 |

</details>

<details>
<summary><strong>嵌入式固件与工业通信</strong> · 8 个仓库</summary>

| 仓库 | 方向 |
| --- | --- |
| [CANopenNode](https://github.com/Elsa-is-My-Muse/CANopenNode) | CANopen 协议栈。 |
| [SOEM](https://github.com/Elsa-is-My-Muse/SOEM) | 开源 EtherCAT 主站。 |
| [tiny](https://github.com/Elsa-is-My-Muse/tiny) | 面向事件驱动嵌入式应用的可复用组件。 |
| [tlsf](https://github.com/Elsa-is-My-Muse/tlsf) | TLSF 内存分配器。 |
| [tinyalloc](https://github.com/Elsa-is-My-Muse/tinyalloc) | 面向线性内存场景的小型分配器。 |
| [JesFs](https://github.com/Elsa-is-My-Muse/JesFs) | 面向串行 NOR Flash 的嵌入式文件系统。 |
| [STM32 WS281x driver](https://github.com/Elsa-is-My-Muse/stm32-ws2811-ws2812-ws2812b-ws281x-tim-pwm-dma-timer) | 使用定时器、PWM 与 DMA 的 STM32 LED 驱动。 |
| [tddcode](https://github.com/Elsa-is-My-Muse/tddcode) | 《测试驱动的嵌入式 C 语言开发》配套示例代码。 |

</details>

<details>
<summary><strong>射频仪器与调试</strong> · 3 个仓库</summary>

| 仓库 | 方向 |
| --- | --- |
| [hackrf](https://github.com/Elsa-is-My-Muse/hackrf) | HackRF 软件无线电平台。 |
| [NanoVNA](https://github.com/Elsa-is-My-Muse/NanoVNA) | 小型矢量网络分析仪。 |
| [Exlink_Tool](https://github.com/Elsa-is-My-Muse/Exlink_Tool) | 嵌入式多功能调试工具。 |

</details>

<details>
<summary><strong>开发工具与参考项目</strong> · 7 个仓库</summary>

| 仓库 | 方向 |
| --- | --- |
| [mquickjs](https://github.com/Elsa-is-My-Muse/mquickjs) | Micro QuickJS JavaScript 引擎。 |
| [formatting](https://github.com/Elsa-is-My-Muse/formatting) | 源码格式自动化工具。 |
| [nvimdots](https://github.com/Elsa-is-My-Muse/nvimdots) | Neovim 配置。 |
| [the-art-of-command-line](https://github.com/Elsa-is-My-Muse/the-art-of-command-line) | 命令行参考与学习资料。 |
| [linux-v0.01](https://github.com/Elsa-is-My-Muse/linux-v0.01) | 早期 Linux 0.01 源码。 |
| [awesome-cpp](https://github.com/Elsa-is-My-Muse/awesome-cpp) | C / C++ 库与资源索引。 |
| [hq-website](https://github.com/Elsa-is-My-Muse/hq-website) | 使用 Jekyll 构建的 Hack Quarantine 网站。 |

</details>

## 交流与反馈

遇到问题或需要讨论集成细节，欢迎在对应仓库提交 Issue。请尽量附上开发板型号、软件版本和一小段脱敏日志，方便我复现。

[RTT](https://github.com/Elsa-is-My-Muse/ELSA_SEGGER_RTT/issues) · [Firmware Release](https://github.com/Elsa-is-My-Muse/vscode-firmware-release/issues) · [MCS](https://github.com/Elsa-is-My-Muse/MCS/issues) · [V2ICP](https://github.com/Elsa-is-My-Muse/v2icp-lab/issues) · [MuseCAN](https://github.com/Elsa-is-My-Muse/muse-can/issues)
