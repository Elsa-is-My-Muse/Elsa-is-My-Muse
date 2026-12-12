# Elsa · Embedded Software Engineer

**English** · [简体中文](README.zh-CN.md) · [Projects](#repository-directory) · [Forks](#forks-and-references)

I write C and C++ firmware for EV charging systems, from MCU drivers and RTOS tasks to the messages exchanged between a vehicle and a charger. I also build tools to answer questions that come up at the bench: what changed in the waveform, where did the session stall, and which build was running?

**Try in your browser:** [Replay an MCS charging session](https://elsa-is-my-muse.github.io/MCS/software/demo.en.html) · [Explore a simulated Tesla](https://elsa-is-my-muse.github.io/muse-can/) · [Test alerts on sample transactions](https://elsa-is-my-muse.github.io/crypto-whale-monitor/)

<p align='center'>
  <a href='https://github.com/Elsa-is-My-Muse/ELSA_SEGGER_RTT'><img src='assets/rtt-waveforms.png' width='55%' alt='ELSA SEGGER RTT workbench with multiple waveform channels'></a>
  <a href='https://elsa-is-my-muse.github.io/muse-can/'><img src='assets/musecan-console.png' width='41%' alt='MuseCAN Studio owner console with a simulated Tesla'></a>
</p>

## Repository directory

[49 public repositories](https://github.com/Elsa-is-My-Muse?tab=repositories) as of December 12, 2026: [13 non-forks](https://github.com/Elsa-is-My-Muse?tab=repositories&type=source) including this profile, and [36 forks](https://github.com/Elsa-is-My-Muse?tab=repositories&type=fork).

### Firmware tools

**[ELSA SEGGER RTT](https://github.com/Elsa-is-My-Muse/ELSA_SEGGER_RTT)** · Record J-Link RTT or serial output and plot up to eight channels in a Python/Qt workbench. Measure a selected interval and export the samples to CSV. The [synthetic demo](https://github.com/Elsa-is-My-Muse/ELSA_SEGGER_RTT#quick-start) runs without a board. [User guide](https://github.com/Elsa-is-My-Muse/ELSA_SEGGER_RTT/blob/main/docs/usage.md)

**[Firmware Release for VS Code](https://github.com/Elsa-is-My-Muse/vscode-firmware-release)** · Run a Windows project's `build_release.bat` from VS Code, detect the firmware version and locate the resulting ZIP. Available in English, Simplified Chinese and Traditional Chinese. [Download the VSIX](https://github.com/Elsa-is-My-Muse/vscode-firmware-release/releases/latest) · [Project setup](https://github.com/Elsa-is-My-Muse/vscode-firmware-release#project-setup)

**[Keil Builder](https://github.com/Elsa-is-My-Muse/keil_builder)** · Find Keil MDK projects, select a build target and collect firmware files and logs from the Windows command line.

**[C/C++ coding conventions](https://github.com/Elsa-is-My-Muse/user-c-cpp-style)** · My rules for braces, module prefixes, English comments and logs, and preserving each file's source encoding.

### EV charging and hardware security

**[MCS Lab](https://github.com/Elsa-is-My-Muse/MCS)** · Replay a Megawatt Charging System scenario in a browser or Python. Follow the power and energy curves as a limit takes effect or a fault clears. This is a teaching model, not a protocol stack. [SECC and EVCC notes](https://elsa-is-my-muse.github.io/MCS/index.en.html) · [Quick start](https://github.com/Elsa-is-My-Muse/MCS/blob/main/software/QUICKSTART.en.md)

**[V2ICP Lab · VDV 261](https://github.com/Elsa-is-My-Muse/v2icp-lab)** · Step through exchanges between a simulated EVCC, a relay and a backend over IPv6, TLS and HTTP. Introduce faults and export redacted reports from the local dashboard. [Quick start](https://github.com/Elsa-is-My-Muse/v2icp-lab/blob/master/docs/quickstart.md) · [Hardware integration](https://github.com/Elsa-is-My-Muse/v2icp-lab/blob/master/docs/hardware-integration.md) · [Scope](https://github.com/Elsa-is-My-Muse/v2icp-lab/blob/master/docs/sources-and-limitations.md)

**[PLC-PHY-Lab](https://github.com/Elsa-is-My-Muse/PLC-PHY-Lab)** · Study HomePlug Green PHY signals on the CP–PE path with HackRF One, GNU Radio and offline IQ analysis. Compare measured spectra and signal-to-noise ratios. [Experiment log](https://github.com/Elsa-is-My-Muse/PLC-PHY-Lab/blob/main/experiments/README.md) · [PSD and SNR measurements](https://github.com/Elsa-is-My-Muse/PLC-PHY-Lab/blob/main/experiments/EXP-0025-current-psd-snr-offset/README.md)

**[SE050E Crypto Middleware](https://github.com/Elsa-is-My-Muse/se050e-crypto-middleware)** · Portable C99 middleware for the NXP SE050E secure element. Integrates with PSA Crypto and Mbed TLS, with an AT32F435 and RT-Thread reference port. [Integration guide](https://github.com/Elsa-is-My-Muse/se050e-crypto-middleware/blob/main/README.en.md) · [CI builds](https://github.com/Elsa-is-My-Muse/se050e-crypto-middleware/actions/workflows/ci.yml)

### Vehicle and data tools

**[MuseCAN Studio](https://github.com/Elsa-is-My-Muse/muse-can)** · Explore a simulated Tesla, decode CAN frames with DBC files and chart signals. Live controls use the Tesla Fleet API. Real-vehicle compatibility still needs owner validation. [Demo](https://elsa-is-my-muse.github.io/muse-can/) · [Downloads](https://github.com/Elsa-is-My-Muse/muse-can/releases) · [Vehicle setup](https://github.com/Elsa-is-My-Muse/muse-can/blob/main/docs/tesla.en.md)

**[Crypto Whale Monitor](https://github.com/Elsa-is-My-Muse/crypto-whale-monitor)** · Track exchange flows and stablecoin events, inspect the underlying transactions and send Telegram alerts from a self-hosted dashboard. The [browser demo](https://elsa-is-my-muse.github.io/crypto-whale-monitor/) uses synthetic data and sends no notifications. [Deployment](https://github.com/Elsa-is-My-Muse/crypto-whale-monitor/blob/main/docs/DEPLOYMENT.md) · [Data limitations](https://github.com/Elsa-is-My-Muse/crypto-whale-monitor/blob/main/docs/DATA_AND_LIMITATIONS.md)

**Also on GitHub:** [Packet captures](https://github.com/Elsa-is-My-Muse/pcap_packs) · [C++ library (empty)](https://github.com/Elsa-is-My-Muse/elsa-cpp-standard-library) · [Profile source](https://github.com/Elsa-is-My-Muse/Elsa-is-My-Muse)

### Forks and references

These are forks of other developers' projects. Expand a topic to browse them. Each repository links to its upstream source.

<details>
<summary><strong>EV charging & energy systems</strong> · 12 repositories</summary>

| Repository | Focus |
| --- | --- |
| [everest-core](https://github.com/Elsa-is-My-Muse/everest-core) | EVerest charge-controller modules. |
| [libocpp](https://github.com/Elsa-is-My-Muse/libocpp) | C++ implementation of OCPP. |
| [ocpp](https://github.com/Elsa-is-My-Muse/ocpp) | OCPP client implementation in C. |
| [libevse-security](https://github.com/Elsa-is-My-Muse/libevse-security) | EVSE certificate and security support. |
| [pyPLC](https://github.com/Elsa-is-My-Muse/pyPLC) | Python experiments with CCS charging. |
| [OpenV2Gx](https://github.com/Elsa-is-My-Muse/OpenV2Gx) | OpenV2G derivative with a command-line interface. |
| [wifi15118](https://github.com/Elsa-is-My-Muse/wifi15118) | EVCC / SECC communication over wireless networks. |
| [ccs32clara-chademo](https://github.com/Elsa-is-My-Muse/ccs32clara-chademo) | STM32 / QCA7005 firmware for a CCS2-to-CHAdeMO adapter. |
| [dc-charging-station](https://github.com/Elsa-is-My-Muse/dc-charging-station) | Software stack for a bidirectional DC charging station. |
| [gbt27930-2015](https://github.com/Elsa-is-My-Muse/gbt27930-2015) | GB/T 27930-2015 CAN message parsing. |
| [Battery-Emulator](https://github.com/Elsa-is-My-Muse/Battery-Emulator) | EV battery integration for stationary energy storage. |
| [Stm32-vcu](https://github.com/Elsa-is-My-Muse/Stm32-vcu) | STM32 vehicle control unit for EV conversion projects. |

</details>

<details>
<summary><strong>PLC capture & protocol analysis</strong> · 6 repositories</summary>

| Repository | Focus |
| --- | --- |
| [WT32-ETH01 / QCA7000 bridge](https://github.com/Elsa-is-My-Muse/wt32eth01-ethernet-to-qca7000-bridge) | WT32-ETH01 Ethernet / SPI bridge experiment for QCA7000 / QCA7005. |
| [v2g-sniffing](https://github.com/Elsa-is-My-Muse/v2g-sniffing) | EV / EVSE traffic capture and SLAC network-parameter tools. |
| [AcCCS](https://github.com/Elsa-is-My-Muse/AcCCS) | Tools for EVCC / SECC communication and emulation. |
| [V2GEvil](https://github.com/Elsa-is-My-Muse/V2GEvil) | V2G communication evaluation tool. |
| [V2GInjector](https://github.com/Elsa-is-My-Muse/V2GInjector) | V2G PowerLine packet capture and injection tools. |
| [HomePlugPWN](https://github.com/Elsa-is-My-Muse/HomePlugPWN) | HomePlug AV protocol and security research tools. |

</details>

<details>
<summary><strong>Embedded firmware & industrial communication</strong> · 8 repositories</summary>

| Repository | Focus |
| --- | --- |
| [CANopenNode](https://github.com/Elsa-is-My-Muse/CANopenNode) | CANopen protocol stack. |
| [SOEM](https://github.com/Elsa-is-My-Muse/SOEM) | Simple Open EtherCAT Master. |
| [tiny](https://github.com/Elsa-is-My-Muse/tiny) | Reusable components for event-driven embedded applications. |
| [tlsf](https://github.com/Elsa-is-My-Muse/tlsf) | Two-Level Segregated Fit memory allocator. |
| [tinyalloc](https://github.com/Elsa-is-My-Muse/tinyalloc) | Small allocator for unmanaged linear memory. |
| [JesFs](https://github.com/Elsa-is-My-Muse/JesFs) | Embedded filesystem for serial NOR flash. |
| [STM32 WS281x driver](https://github.com/Elsa-is-My-Muse/stm32-ws2811-ws2812-ws2812b-ws281x-tim-pwm-dma-timer) | STM32 LED driver using timers, PWM, and DMA. |
| [tddcode](https://github.com/Elsa-is-My-Muse/tddcode) | Examples accompanying Test-Driven Development for Embedded C. |

</details>

<details>
<summary><strong>RF instruments & debugging</strong> · 3 repositories</summary>

| Repository | Focus |
| --- | --- |
| [hackrf](https://github.com/Elsa-is-My-Muse/hackrf) | HackRF software-defined radio platform. |
| [NanoVNA](https://github.com/Elsa-is-My-Muse/NanoVNA) | Compact vector network analyzer. |
| [Exlink_Tool](https://github.com/Elsa-is-My-Muse/Exlink_Tool) | Multifunction embedded debugging tool. |

</details>

<details>
<summary><strong>Developer tools & reference projects</strong> · 7 repositories</summary>

| Repository | Focus |
| --- | --- |
| [mquickjs](https://github.com/Elsa-is-My-Muse/mquickjs) | Micro QuickJS JavaScript engine. |
| [formatting](https://github.com/Elsa-is-My-Muse/formatting) | Source-code formatting automation. |
| [nvimdots](https://github.com/Elsa-is-My-Muse/nvimdots) | Neovim configuration. |
| [the-art-of-command-line](https://github.com/Elsa-is-My-Muse/the-art-of-command-line) | Command-line reference and learning resource. |
| [linux-v0.01](https://github.com/Elsa-is-My-Muse/linux-v0.01) | Historical Linux 0.01 source. |
| [awesome-cpp](https://github.com/Elsa-is-My-Muse/awesome-cpp) | Curated C / C++ libraries and resources. |
| [hq-website](https://github.com/Elsa-is-My-Muse/hq-website) | Hack Quarantine website, built with Jekyll. |

</details>

## Get in touch

For a bug or integration question, open an issue in the relevant repository. A board model, software version and short log with sensitive details removed help me reproduce the problem.

[RTT](https://github.com/Elsa-is-My-Muse/ELSA_SEGGER_RTT/issues) · [Firmware Release](https://github.com/Elsa-is-My-Muse/vscode-firmware-release/issues) · [MCS](https://github.com/Elsa-is-My-Muse/MCS/issues) · [V2ICP](https://github.com/Elsa-is-My-Muse/v2icp-lab/issues) · [MuseCAN](https://github.com/Elsa-is-My-Muse/muse-can/issues)
