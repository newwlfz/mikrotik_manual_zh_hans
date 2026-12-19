---
title: "KNOT Embedded LTE4 Global EG25-G&KNe"
slug: /knot-embedded-lte4-global-eg25-g-and-kne
source: https://manual.mikrotik.com/hardware/knot-embedded-lte4-global-eg25-g-and-kne
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T18:59:40.157Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/knot-embedded-lte4-global-eg25-g-and-kne-90ab457bdf749d4c1d6d36f3e9c20b44.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![KNOT Embedded LTE4 Global EG25-G&KNe](/img/10de52b491fffd8a.jpg)

## [KNOT Embedded LTE4 Global](https://mikrotik.com/product/knot_emb_lte4_global) (EG25-G&KNe)

KNOT Embedded LTE4 现已推出 Global (EG25-G) 版本，扩展了 LTE 频段支持，可覆盖北美及其他国际市场。工业级 LTE/BLE/GNSS 连接能力，随处适用。最初为咖啡机和自动售货机设计——非常适合各类工业自动化场景。完整规格和手册请参阅 [KNOT Embedded LTE4 Global EG25-G&KNe 产品页面](https://mikrotik.com/product/knot_emb_lte4_global)。

## 快速入门 {#quickstart}

- 按设备上的指示将 SIM 卡插入卡槽；
- 将设备连接到随附的电源适配器；
- 使用以太网线将设备连接到计算机；
- 使用网页浏览器通过 **WebFig** 或 **WinBox** 工具（https://mt.lv/winbox）配置设备。**提供多种配置方法以确保可访问性；**
- 打开 `192.168.188.1` 即可访问 **WebFig**；对于 **WinBox**，请下载该工具，进入 **Neighbors** 选项卡，然后单击 MAC 地址。用户名为“**admin**”，无密码（某些型号请查看贴纸上的用户名和无线密码）；
- 如果移动网络运营商要求，请输入 PIN 码；
- 单击“Check for updates”按钮，将 RouterOS 更新到最新版本。必须插入有效的 SIM 卡并具有活动的 Internet 连接；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单中，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 规格 {#specifications}

| Parameters | Description |
| --- | --- |
| **Product Code** | EG25-G&KNe |
| **CPU** | ARM Cortex‑A7, 1 core, 800 MHz |
| **RAM / Storage** | 256 MB RAM / 256 MB NAND |
| **OS** | RouterOS v7, License Level 3 |
| **Mobile: 2G** | Class 12. 3 (1800MHz), 8 (900MHz) , 2 (1900MHz), 5 (850MHz |
| **Mobile: 3G** | R8 (42.2 Mbps ↓ / 5.76 Mbps ↑). Bands, 1 (2100MHz), 5 (850MHz), 8 (900MHz), 1 (2100MHz), 5 (850MHz), 8 (900MHz), 2 (1900MHz), 4 (1700MHz), 6 (850 MHz), 19 (800 MHz), 2 (1900MHz), 4 (1700MHz), 6 (850 MHz), 19 (800 MHz |
| **Mobile: LTE** | Category 4 (150 Mbps ↓ / 50 Mbps ↑) |
| **MIMO** | DL 2×2, UL 1×1 |
| **LTE FDD Bands** | 1 (2100MHz), 3 (1800MHz), 5 (850MHz), 7 (2600MHz), 8 (900 MHz), 20 (800MHz), 2 (1900MHz), 4 (1700MHz), 12 (700MHz), 13 (700 MHz), 18 (800 MHz), 19 (800 MHz), 25 (1900MHz), 26 (850MHz), 28 (700MHz |
| **LTE TDD Bands** | 38 (2600MHz), 40 (2300MHz), 41 (2500MHz), 39 (1900MHz) |
| **TAC** | 01673800 |
| **GNSS** | GPS, GLONASS, BeiDou, Galileo (SMA‑female) |
| **Bluetooth** | 5.4 (BLE) |
| **Ethernet** | 1 × 1 GbE RJ45 (PoE‑in 802.3af/at, 12‑57 V) |
| **SIM** | Nano‑SIM & eSIM |
| **GPIO** | 6‑pin header (24 V‑tolerant, analog & digital I/O) |
| **Power** | PoE‑in (12‑57 V) or USB‑C 5 V / 0.8 A, max 6 W |
| **Dimensions** | 90 × 70 × 22 mm |
| **Operating Temp.** | –40 °C … +70 °C |
| **MTBF** | ≈ 100 000 h @ 25 °C |

## 安装 {#mounting}

![KNOT Embedded LTE4 mounted on a DIN rail, front view with SMA connectors](/img/6571d9174af6bfb6.webp)

![KNOT Embedded LTE4 mounted on a DIN rail, angled view](/img/12860d4466370ab0.webp)

- 可使用随附的 K-91 紧固套件将设备安装在背面或侧面，安装到背面或侧面时需配合 DIN 导轨安装套件。该套件适用于标准 35 mm × 7.5 mm DIN 导轨。使用随附的两颗螺钉将支架固定到设备上，然后将设备固定到 DIN 导轨。包装内不包含 DIN 导轨。
- 也可以使用设备背面的螺孔将设备固定到墙壁上。安装时应使线缆开口朝下，如图所示。
*警告！本设备安装和运行时，设备与人体之间应保持至少 20 cm 的距离。在住宅环境中运行本设备可能造成无线电干扰。*
*本设备的安装和配置应由具备资质的人员完成。*

## 供电 {#powering}

- USB-C 输入电压：5 V，0.8 A。
- 以太网端口支持 802.3af/at Power over Ethernet 12-57 V DC。
最大功耗可达 6 W。

**连接到 PoE 适配器：**

- 将设备上的以太网线连接到 PoE 适配器的 **PoE + DATA** 端口。
- 将本地网络（LAN）的以太网线连接到 PoE 适配器的 **DATA** 端口。
- 将电源线连接到适配器，然后插入电源插座。

## 天线连接 {#antenna-connections}

| **端口** | **功能** | **在连接中的作用** | **说明** |
| --- | --- | --- | --- |
| **MAIN** | 主要蜂窝发射和接收天线 | 所有数据传输和接收均需要使用 | 必须连接，调制解调器才能工作 |
| **DIV (Diversity)** | 辅助蜂窝仅接收天线 | 通过从不同空间路径接收信号，提高信号质量和可靠性 | 可选，但在信号较弱或移动环境中建议使用 |
| **GNSS** | GNSS（GPS）接收天线 | 启用卫星定位（GPS/GNSS）功能 | 仅在使用 GNSS/位置服务时需要 |

### 协同工作方式 {#how-they-work-together}

**MAIN** 天线负责发射（TX）和接收（RX），是运行所必需的。**DIV** 天线提供接收分集，使调制解调器能够从两路接收信号中选择更优的一路，从而提高稳定性和潜在吞吐量。

该配置构成设备的蜂窝连接 2×2 MIMO 实现。

**GNSS** 天线独立于蜂窝网络运行，仅用于卫星定位。

### 实际注意事项 {#practical-considerations}

- 如果仅使用一根蜂窝天线，必须将其连接到 **MAIN** 端口。
- 在信号较弱的环境中，强烈建议增加一根 **DIV** 天线。
- 为获得最佳性能，请将 MAIN 和 DIV 天线保持一定的物理间距或采用不同的朝向。
- 安装 **GNSS** 天线时，应确保天空视野无遮挡，以便精确定位。

### 扩展插槽和端口 {#extension-slots--ports}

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

子菜单：/interface lteFor 频段选择、漫游或高级选项，请参阅 LTE 指南。

## GNSS configuration

更多详情请参阅此处的指南。

## 按钮和跳线 {#buttons-and-jumpers}

### 复位按钮 {#reset-button}

- 启动时按住该按钮，直到 LED 灯开始闪烁，松开按钮即可重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开以启用 CAP 模式。设备将开始查找 CAPsMAN 服务器（共 10 秒）。
- 或继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（共 15 秒）。
无论使用上述哪种方式，如果在设备通电之前按下该按钮，系统将加载备份 RouterBOOT 引导程序。适用于 RouterBOOT 调试和恢复。

## GPIO pinout

GPIO 引脚位于外壳下方的板卡上，如图所示：

![KNOT Embedded LTE4 GPIO header on the board with pins 2, 4 and 6 marked, enlarged in a circle](/img/a157bbe312aa3131.webp)

### ADC input/analog input (pin2)

![Wiring diagram of the analog input on pin2 connected to an accumulator battery](/img/a1a7751cf9c9c102.webp)

**note:** *模拟输入电压为 0-24 V。理论分辨率为 1.5 mV（14 位 ADC）。模拟输入阻抗约为 72K Ohm。*

#### 已连接的继电器（pin4） {#connected-relays-pin4}

![Wiring diagram of the open drain output on pin4 switching a relay from a DC source](/img/1699bba96b105716.webp)

**注意：** 数字输出开漏晶体管的最大功耗为 0.48 W。建议在连续工作期间不要超过 24V 或 0.5A。漏源绝对最大电压为 30V，最大电流为 2.8A。*

![Safe operating area graph of drain current against drain-source voltage for 1 ms to DC pulses at 25 C](/img/4c01507e5fd17337.webp)

#### 防拆开关（pin6） {#tamper-switch-pin6}

![Wiring diagram of the tamper switch connected to digital input pin6 and GND](/img/07b8e8f51cc022fc.webp)

**注意：** *数字输入电压最大为 0-24 V。*

Tamper switch: Input is equipped with internal Pull-up resistor. To receive a logical "0" on the pin, the voltage should be between 0-1.2 V;

To receive a logical "1" on the pin, the voltage should be between 1.2-24V.

## Accessories

The package includes the following accessories that come with the device:

![KNOT Embedded accessories: K-91 fastening set and 5 V 0.8 A power adapter](/img/08c5b42d7bb22d3a.webp)

### Antennas can be purchased separately

| **HGO-LTE-W** | **ACGPSA** |
| --- | --- |
| ![White LTE antenna that can be purchased separately](/img/4b4ec2b339b71935.webp) | ![GNSS puck antenna with cable and SMA connector](/img/d891612d324286e3.webp) |

## Operating system support

The device supports RouterOS v7 and above. The specific factory-installed version is listed in `/system resource`. Other operating systems have not been tested.
