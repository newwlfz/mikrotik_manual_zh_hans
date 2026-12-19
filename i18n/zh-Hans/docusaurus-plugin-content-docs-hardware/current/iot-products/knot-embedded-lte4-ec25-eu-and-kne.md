---
title: "KNOT Embedded LTE4 EC25-EU&KNe"
slug: /knot-embedded-lte4-ec25-eu-and-kne
source: https://manual.mikrotik.com/hardware/knot-embedded-lte4-ec25-eu-and-kne
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T18:59:40.157Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/knot-embedded-lte4-ec25-eu-and-kne-1113311d8358f69531fb894713b38b2a.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![KNOT Embedded LTE4 EC25-EU&KNe](/img/65d82882e4ff88db.jpg)

## [KNOT Embedded LTE4](https://mikrotik.com/product/knot_embedded_lte4) (EC25-EU&KNe)

KNOT Embedded LTE4 是一款小巧但功能强大的工业 LTE 网关，专为集成商、自动化专家和 IoT 系统构建者设计。它能适应狭窄空间，可直接安装在 DIN 导轨上，并提供可靠的 LTE Cat4 连接，同时支持 Bluetooth 和 GNSS。完整规格和手册请参阅 [KNOT Embedded LTE4 EC25-EU&KNe 产品页面](https://mikrotik.com/product/knot_embedded_lte4)。

可将其用作主网关、备份链路或 IoT 数据采集节点——一切都由 RouterOS 驱动，以实现最大的灵活性。

## 快速入门 {#quickstart}

- 按设备上指示的位置将 SIM 卡插入卡槽；
- 将设备连接到随附的电源适配器；
- 使用以太网线缆将设备连接到计算机；
- 使用 Web 浏览器通过 **WebFig** 或 **WinBox** 工具（https://mt.lv/winbox）配置设备。**提供多种配置方法以确保可访问性；**
- 打开 `192.168.188.1` 访问 **WebFig**；对于 **WinBox**，请下载该工具，进入 **Neighbors** 选项卡，然后单击 MAC 地址。用户名为“**admin**”，无密码（部分型号请查看贴纸上的用户密码和无线密码）；
- 如果移动网络运营商要求，请输入 PIN 码；
- 单击“Check for updates”按钮，将 RouterOS 更新到最新版本。必须插入有效的 SIM 卡并具有活动的 Internet 连接；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，然后在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 规格 {#specifications}

| Parameters | Description |
| --- | --- |
| **Product Code** | EC25-EU&KNe |
| **CPU** | ARM Cortex‑A7, 1 core, 800 MHz |
| **RAM / Storage** | 256 MB DDR, 512 MB NAND |
| **OS** | RouterOS v7, License Level 3 |
| **Mobile: 2G** | Class 12 – Bands: 3 (1800 MHz), 8 (900 MHz) |
| **Mobile: 3G** | R8 (42.2 Mbps ↓ / 5.76 Mbps ↑) – Bands: 1 (2100 MHz), 8 (900 MHz) |
| **Mobile: LTE** | Category 4 (150 Mbps ↓ / 50 Mbps ↑) |
| **MIMO** | DL 2×2, UL 1×1 |
| **LTE FDD Bands** | 1 (2100 MHz), 3 (1800 MHz), 7 (2600 MHz), 8 (900 MHz), 20 (800 MHz), 28A (700 MHz) |
| **LTE TDD Bands** | 38 (2600 MHz), 40 (2300 MHz), 41 (2500 MHz) |
| **TAC** | 86554604 |
| **GNSS** | GPS, GLONASS, BeiDou, Galileo (SMA‑female) |
| **Bluetooth** | 5.4 (BLE) |
| **Ethernet** | 1 × 1 GbE RJ45 (PoE‑in 802.3af/at, 12‑57 V) |
| **SIM** | Nano‑SIM & eSIM |
| **GPIO** | 6‑pin header (24 V‑tolerant, analog & digital I/O) |
| **Power** | PoE‑in (12‑57 V) or USB‑C 5 V / 0.8 A, max 7 W |
| **Dimensions** | 90 × 70 × 22 mm |
| **Operating Temp.** | –40 °C … +70 °C |
| **MTBF** | ≈ 100 000 h @ 25 °C |

## 安装 {#mounting}

![KNOT Embedded LTE4 mounted on a DIN rail, front view with SMA connectors](/img/6571d9174af6bfb6.webp)

![KNOT Embedded LTE4 mounted on a DIN rail, angled view](/img/12860d4466370ab0.webp)

- 可使用随附的 K-91 紧固套件将设备安装在背面，或使用 DIN 导轨安装套件安装在侧面。该安装套件适用于标准 35 mm × 7.5 mm DIN 导轨。使用随附的两颗螺钉将安装套件固定到设备上，然后将设备安装到 DIN 导轨上。包装中不包含 DIN 导轨。
- 或者，可使用设备背面的螺钉孔将设备固定在墙上。安装时应使线缆开口朝下，如图所示。
*警告！本设备的安装和运行应与人体保持至少 20 cm 的距离。在住宅环境中运行本设备可能导致无线电干扰。*
*本设备的安装和配置应由具备资质的人员完成。*

## 供电 {#powering}

- USB-C 输入电压：5 V，0.8 A。
- 以太网端口支持 802.3af/at PoE 供电，12-57 V DC。
最大功耗可达 7 W。

**连接 PoE 适配器：**

- 将以太网线从设备连接到 PoE 适配器的 **PoE + DATA** 端口。
- 将以太网线从本地网络（LAN）连接到 PoE 适配器的 **DATA** 端口。
- 将电源线连接到适配器，然后插入电源插座。

## 天线连接 {#antenna-connections}

| **端口** | **功能** | **在连接中的作用** | **备注** |
| --- | --- | --- | --- |
| **MAIN** | 主蜂窝发射和接收天线 | 所有数据发送和接收都必须使用 | 必须连接，调制解调器才能运行 |
| **DIV (Diversity)** | 辅助蜂窝仅接收天线 | 从不同的空间路径接收信号，从而提高信号质量和可靠性 | 可选，但在信号较弱或移动环境中建议使用 |
| **GNSS** | GNSS（GPS）接收天线 | 启用卫星定位（GPS/GNSS）功能 | 仅在使用 GNSS/定位服务时需要 |

### 协同工作方式 {#how-they-work-together}

**MAIN** 天线负责发射（TX）和接收（RX），是运行所必需的。**DIV** 天线提供接收分集，使调制解调器能够从两路接收信号中选择更优的一路，从而提高稳定性和潜在吞吐量。

该配置构成设备用于蜂窝连接的 2×2 MIMO 实现。

**GNSS** 天线独立于蜂窝网络运行，仅用于卫星定位。

### 实际注意事项 {#practical-considerations}

- 如果仅使用一根蜂窝天线，必须将其连接到 **MAIN** 端口。
- 在信号较弱的环境中，强烈建议增加一根 **DIV** 天线。
- 为获得最佳性能，应将 MAIN 和 DIV 天线保持一定的物理间距或采用不同的朝向。
- 安装 **GNSS** 天线时应确保天空视野开阔，以便精确定位。

### 扩展槽和端口 {#extension-slots--ports}

| Port | Type | Function |
| --- | --- | --- |
| 1 × 1 GbE RJ45 | PoE‑in / data | Ethernet + power |
| 1 × USB‑C | Power only | 5 V input |
| 1 × SIM slot | Nano‑SIM / eSIM | Cellular |
| 3 × SMA | DIV / GNSS / MAIN | LTE & GNSS antennas |
| 1 × Bluetooth antenna (internal) | 2.4 GHz, 2 dBi gain | BLE |
| 1 × GPIO header | 6‑pin | Digital I/O, analog input |
| 1 × microUSB 2.0 (for certain KNOT models) | Power / peripherals | – |

## 蜂窝调制解调器配置 {#cellular-modem-configuration}

Sub-menu: /interface lteFor band selection, roaming, or advanced options, please refer to the LTE Guide.

## GNSS configuration

更多详细信息请参阅此处的指南。

## 按钮和跳线 {#buttons-and-jumpers}

### 复位按钮 {#reset-button}

- 在启动期间按住此按钮，直到 LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开以启用 CAP 模式。设备现在将查找 CAPsMAN 服务器（共 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（共 15 秒）。
无论使用上述哪种选项，如果在设备通电之前按下按钮，系统将加载备份 RouterBOOT 引导程序。适用于 RouterBOOT 调试和恢复。

## GPIO pinout

GPIO 引脚位于机壳下方的板上，如下图所示：

![KNOT Embedded LTE4 GPIO header on the board with pins 2, 4 and 6 marked, enlarged in a circle](/img/a157bbe312aa3131.webp)

### ADC input/analog input (pin2)

![Wiring diagram of the analog input on pin2 connected to an accumulator battery](/img/a1a7751cf9c9c102.webp)

**note:** *模拟输入电压为 0-24 V。理论分辨率为 1.5 mV（14 位 ADC）。模拟输入阻抗约为 72K Ohm。*

#### 连接的继电器（pin4） {#connected-relays-pin4}

![Wiring diagram of the open drain output on pin4 switching a relay from a DC source](/img/1699bba96b105716.webp)

**note:** 数字输出开漏晶体管的最大功耗为 0.48 W。建议在持续运行期间不要超过 24V 或 0.5A。漏源极绝对最大电压为 30V，最大电流为 2.8A。*

![Safe operating area graph of drain current against drain-source voltage for 1 ms to DC pulses at 25 C](/img/4c01507e5fd17337.webp)

#### 防拆开关（pin6） {#tamper-switch-pin6}

![Wiring diagram of the tamper switch connected to digital input pin6 and GND](/img/07b8e8f51cc022fc.webp)

**note:** *数字输入电压最大为 0-24 V。*

防拆开关：输入引脚配有内部上拉电阻。要使引脚接收到逻辑“0”，电压应在 0-1.2 V 之间；

要使引脚接收到逻辑“1”，电压应在 1.2-24 V 之间。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

![KNOT Embedded accessories: K-91 fastening set and 5 V 0.8 A power adapter](/img/08c5b42d7bb22d3a.webp)

### 天线可单独购买 {#antennas-can-be-purchased-separately}

| **HGO-LTE-W** | **ACGPSA** |
| --- | --- |
| ![White LTE antenna that can be purchased separately](/img/4b4ec2b339b71935.webp) | ![GNSS puck antenna with cable and SMA connector](/img/d891612d324286e3.webp) |

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。
