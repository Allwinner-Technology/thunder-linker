# ThunderLinker：面向嵌入式调试的开源硬件中枢

[English](README.md) | **简体中文**

ThunderLinker 是 ThunderWorkbench 的控制外设，ThunderWorkbench 位于 AI 调度入口与桌面开发板之间，将多路串口、ADB、烧录与功耗控制封装为统一接口，ThunderWorkbench 软件层已覆盖串口交互与指令调度，但系统死锁后的断电复位、功耗采集及多路串口布线仍依赖物理接入。ThunderLinker 将多路串口、受控供电继电器、实时功耗监测与 USB 拓展集成于单块开源硬件，通过一根 Type-C 线缆接入主机，由 ThunderWorkbench 与 AI Agent 统一调度。

[![License: CERN-OHL-P-2.0](https://img.shields.io/badge/License-CERN--OHL--P--2.0-blue.svg)](LICENSE)&emsp;![MCU: Allwinner F101](https://img.shields.io/badge/MCU-Allwinner%20F101-orange)&emsp;![PCB: 4-layer](https://img.shields.io/badge/PCB-4--layer-green)&emsp;![EDA: EasyEDA Pro](https://img.shields.io/badge/EDA-EasyEDA%20Pro-1e88e5)

![image-20261208112401076](figures/image-20261208112401076.png)

## 项目简介

ThunderLinker 是一块以 **全志 F101** 为主控的 USB 电源 / 链路控制板。板载 DC-DC 将 12V 转换为多路电源，通过 CH334P USB 2.0 HUB 提供 1 路上行与 3 路下行接口，并集成继电器、负载开关、INA226 电压/电流监测以及 UART、SPI NOR 等扩展接口。

本仓库以**开放硬件**方式发布完整的可制造资料：原理图、EDA 工程、Gerber、BOM、贴片坐标、3D 外壳与固件镜像，可直接用于学习、修改、打样和小批量生产。

## 核心特性

- **12V DC 输入**，TPS54531 降压至 5V，3 片 SY8089 生成多路 3.3V 电源域
- **5V 电源轨按 5V / 4A（约 20W）** 后端负载设计
- **USB 2.0 HUB（CH334P）**：1 路 Type-C 上行 + 3 路 USB-A 下行，F101 自身作为第 4 个下行设备
- **INA226 功率监测**：对 USB-DEVICE 端口进行电压 / 电流计量（I2C）
- **双继电器（K1 / K2）+ 5V 负载开关**：可控制外部设备通断，K2 支持接线端子二选一
- **丰富扩展**：DSI 显示 + 电容触摸 FPC、32Mbit SPI NOR、3 路 UART、按键与状态指示灯
- **4 层 PCB**（59.3 × 53.7 mm）+ **可 3D 打印的底面外壳**（STL）
- **可直接烧录的固件镜像**（3.3 MiB，适配 4MB SPI NOR）

## 系统框图

```mermaid
flowchart LR
    subgraph PWR["电源"]
        DC["PDC1 · 12V DC 输入"] --> TPS["TPS54531<br/>12V → 5V"]
        TPS --> SY["3 × SY8089<br/>3.3V / 3.3V-RELAY / VDD-SYS"]
        TPS --> L5["5V 电源<br/>5V / 4A"]
    end

    subgraph USB["USB 链路"]
        TC["USB1 · Type-C 上行"] --> HUB["CH334P<br/>USB 2.0 HUB"]
        HUB --> A2["USB2 · USB-A"]
        HUB --> A3["USB3 · USB-A"]
        HUB --> A4["USB4 · USB-DEVICE"]
        HUB --> SOC
        A4 --> INA["INA226<br/>电压 / 电流监测"]
    end

    SOC["全志 F101<br/>主控"] --> REL["K1 / K2 继电器<br/>U13 负载开关"]
    SOC --> NOR["SPI NOR 32Mbit"]
    SOC --> IO["DSI + CTP FPC<br/>UART / 按键 / LED"]
    REL --> OUT["PDC2 · 12V<br/>RELAY-5V-OUT<br/>KF301 端子"]
    L5 -.-> HUB
    SY -.-> SOC
```

## 硬件规格

| 项目 | 参数 |
| --- | --- |
| 主控 | 全志 F101 |
| 输入 | 12V DC（PDC1，DC-005 插座） |
| 电源转换 | TPS54531（12V → 5V）+ 3 × SY8089（VCC-3V3 / VCC-3V3-RELAY / VDD-SYS） |
| 5V 输出能力 | 5V / 4A，合计约 20W |
| USB HUB | CH334P，USB 2.0；1 路上行 + 3 路 USB-A 下行 |
| 功率监测 | INA226（I2C），监测 USB-DEVICE 端口 |
| 继电器 | K1、K2（HFD4/3-SR），Q1/Q2（S8050）驱动，D1/D2 续流 |
| 负载开关 | U13 |
| 接线端子 | KF301-5.0-3P（U6） |
| 存储 | U5，32Mbit SPI NOR（PY25Q32HB-SUH-IR） |
| 晶振 | 24MHz                                                        |
| 显示接口 | FPC2，0.5mm 18Pin，DSI + 电容触摸（固件默认未启用，预留） |
| 串口 | UART1 / UART2 / UART3，经 U8 / U9 / U10（XH2.54-5P）引出；DEBUG-UART |
| PCB | 4 层，59.3 × 53.7 mm，版图名 PCB3 |
| 外壳 | 底面托盘式，约 63.9 × 58.4 × 13.0 mm |
| 固件 | H1.1 / S1.4，约 3.3 MiB |

## 仓库结构

```text
ThunderLinker/
├── 01_SCH/        原理图（PDF，共 3 页）
├── 02_PROJ/       嘉立创 EDA 专业版工程（原理图 + PCB）
├── 03_GERBER/     Gerber、钻孔文件与下单说明
├── 04_BOM/        BOM 与贴片坐标
├── 05_3D_SHELL/   3D 外壳模型（STL）
├── 06_FIRMWARE/   固件镜像（SPI NOR）
├── LICENSE        CERN-OHL-P v2
└── README.md      本文件
```

| 资料 | 文件 | 大小 | 说明 |
| --- | --- | --- | --- |
| 原理图 | [`01_SCH/SCH_ThunderLinker_2026-12-04.pdf`](01_SCH/SCH_ThunderLinker_2026-12-04.pdf) | 0.33 MB | 3 页，PDF 可直接查看 |
| EDA 工程 | [`02_PROJ/ProDoc_ThunderLinker_2026-12-04.epro2`](02_PROJ/ProDoc_ThunderLinker_2026-12-04.epro2) | 1.19 MB | EasyEDA Pro ≥ 4.1 |
| Gerber | [`03_GERBER/Gerber_PCB3_2026-12-04.zip`](03_GERBER/Gerber_PCB3_2026-12-04.zip) | 0.40 MB | 4 层板，含钻孔与测试数据 |
| BOM | [`04_BOM/BOM_ThunderLinker_PCB3_2026-12-04.xlsx`](04_BOM/BOM_ThunderLinker_PCB3_2026-12-04.xlsx) | 10 KB | 物料表 |
| 贴片坐标 | [`04_BOM/PickAndPlace_PCB3_2026_12_04.xlsx`](04_BOM/PickAndPlace_PCB3_2026_12_04.xlsx) | 20 KB | 137 个元件，单位 mm |
| 3D 外壳 | [`05_3D_SHELL/3DShell_PCB3.zip`](05_3D_SHELL/3DShell_PCB3.zip) | 40 KB | ASCII STL，可直接切片 |
| 固件 | [`06_FIRMWARE/ThunderLinker_H1.1_S1.4.img`](06_FIRMWARE/ThunderLinker_H1.1_S1.4.img) | 3.30 MB | ThunderLinker 固件镜像 |

### 打开 / 修改工程

1. 安装 **嘉立创 EDA 专业版**（EasyEDA Pro，版本 ≥ 4.1）：<https://pro.lceda.cn/>
2. 选择「文件 → 打开」，选中 `02_PROJ/ProDoc_ThunderLinker_2026-12-04.epro2`
3. 可查看 / 编辑原理图与 PCB，也可在软件内导出 BOM、坐标文件或重新导出 Gerber

## 3D 外壳

- 文件：`05_3D_SHELL/3DShell_PCB3.zip`，解压后为 `3DShell_3DShell_PCB3_B.stl`；
- PCB3 的**底面（Bottom）**外壳，顶部开口、托盘式结构；
- 外形约 **63.9 × 58.4 × 13.0 mm**，对应 PCB 外形 59.3 × 53.7 mm；
- ASCII STL，单位 mm，可导入 Cura、PrusaSlicer、OrcaSlicer 等直接打印；
- 打印前请确认摆放方向、支撑与开孔位置；结构或器件变更后需重新导出外壳。

## 固件与烧录

- 文件：`06_FIRMWARE/ThunderLinker_H1.1_S1.4.img`（H1.1 / S1.4 为硬件 / 软件版本标识）；
- 全志固件镜像，约 **3.3 MiB**，适配板载 **32Mbit（4MB）SPI NOR**；
- 固件仅以二进制形式发布，不包含固件源码与编译工程。

烧录步骤：

1. 断开外部负载；
2. 按住 **FEL 按键**，将 Type-C 上行口连接至 PC，使板卡进入 FEL / 烧录模式；
3. 使用 **PhoenixSuit** 选择 `.img` 烧录（下载：<https://developers.allwinnertech.com/downloads?detail=yht-tool-98>）；
4. 烧录完成后断电重启，确认版本与功能正常。

## 常见问题

<details>
<summary><b>工程打不开？</b></summary>

确认使用的是「嘉立创 EDA **专业版**」且版本 ≥ 4.1；标准版无法打开专业版工程。
</details>

<details>
<summary><b>Gerber 少层 / 厂商提示层数不符？</b></summary>

本板为 **4 层板**，下单时必须选择 4 层，并核对 G1 / G2 内层文件。
</details>

<details>
<summary><b>USB4 口没有 5V 输出？</b></summary>
USB4 供电受 K1、U13 控制，需确认 `USB-DRVBUS` 控制信号状态。
</details>

<details>
<summary><b>R28 标注 NC 是什么意思？</b></summary>
NC 表示该器件不贴片，属预留设计，不影响正常使用，若不需要电子保险丝则可以贴装 R28 为 0 欧电阻，U13 空贴。
</details>

## 参与贡献

欢迎提交 Issue 与 Pull Request：

- **问题反馈**：请附上使用的资料版本和复现步骤；
- **设计改进**：修改原理图 / PCB 后，请同时更新 Gerber、BOM、坐标与版本日期，并在 PR 中说明改动；
- **文档完善**：修正说明、补充测试记录、分享打样与使用经验都非常欢迎。

提交前请先搜索已有 Issue，避免重复；涉及硬件改版时建议先开 Issue 讨论方案。

## 许可证

本仓库中的硬件设计资料（原理图、PCB、BOM、3D 模型等，除非另有说明）采用 **CERN Open Hardware Licence Version 2 – Permissive（CERN-OHL-P-2.0）** 授权，完整条款见 [LICENSE](LICENSE)。

固件镜像以二进制形式提供。

## 免责声明

本项目为开源硬件设计，按「现状」提供。作者不对因使用本设计、制造的产品或固件而导致的任何直接或间接损失负责。PCB 打样、贴片、上电与外部负载接入均存在风险，请自行评估并在必要时寻求专业帮助。

---

如果这个项目对你有帮助，欢迎 Star ⭐ 支持一下。

