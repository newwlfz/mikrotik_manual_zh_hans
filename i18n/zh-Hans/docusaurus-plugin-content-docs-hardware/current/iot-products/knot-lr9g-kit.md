---
title: "KNOT LR9G kit"
slug: /knot-lr9g-kit
source: https://manual.mikrotik.com/hardware/knot-lr9g-kit
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T19:30:20.324Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/knot-lr9g-kit-b74fa0b50265ed036c2a40802b068492.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![KNOT LR9G kit connector side with terminal block, Ethernet ports and SMA connector](/img/d2de7c6aedce0031.webp)

## [KNOT LR9G kit](https://mikrotik.com/product/knot_lr9g_kit) (RB924iR-2nD-BT5&BG770A&R11e-LR9G)

适用于最多样化且最具成本效益的配置的 IoT 网关。完整规格和手册请参阅 [KNOT LR9G kit 产品页面](https://mikrotik.com/product/knot_lr9g_kit)。

## 安全警告 {#safety-warnings}

- 在处理任何设备之前，请了解电路相关危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵守所有国家法律法规。
- 设备安装必须符合当地和国家电气规范。
- 本产品设计安装在 35 mm DIN 导轨上或壁挂安装。开始安装前请仔细阅读安装说明。未使用正确硬件或未遵循正确步骤，可能对人员造成危险并损坏系统。
- 本产品设计用于室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商批准且可在本产品原包装中找到的电源和附件。
- 连接系统至电源前，请阅读安装说明。
- 无法保证不当使用设备不会导致事故或损坏。请谨慎使用本产品，风险自负！
- 设备故障时，请断开其电源。最快的方法是拔下电源插座上的电源插头。
- 客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

- 确保互联网服务提供商允许更换硬件，并会自动分配 IP 地址；
- 将 ISP 网线连接到第一个以太网端口；
- 将设备连接到电源；
- 在计算机上打开网络连接部分，找到名为“MikroTik-…”的无线网络并连接（无线密码请查看贴纸）；
- 通过移动应用程序建立连接。也可以使用 Web 浏览器中的 WebFig，或使用 WinBox 配置工具（https://mt.lv/winbox）。**提供多种配置方式以确保可访问性；**
- 使用所选工具开始配置，默认 IP 地址为 `192.168.88.1`。如果该 IP 地址不可用，请使用 WinBox 并选择 `Neighbors` 标签页查找设备；
- 使用 MAC 地址连接。用户名为“admin”，没有密码（部分型号请在贴纸上查看用户密码和无线密码）；
- 单击 `Check for updates` 按钮，将 RouterOS 更新到最新版本。
- 手动更新时，请访问 mikrotik.com，选择您的型号，并从 `Downloads` 部分下载所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的 `Files` 菜单，然后重启设备；
- 将 RouterOS 升级到最新版本可确保获得最佳性能、稳定性和安全更新；
- 在 Quick Set → WISP AP 菜单中选择所在国家或地区，以应用相应的法规设置；
- 设置无线网络密码；
- 设置路由器密码。

*包装中不包含 U.FL 转 SMA 转接线和外部蓝牙天线。*

## 主要功能 {#key-features}

![Illustration of KNOT gateways in a building sending sensor data to the cloud](/img/b1e92974169eba45.webp)

![KNOT LR8G kit with labels for the SMA for LoRa, NB/CAT-M and GNSS connectors](/img/7e01ab6b4a4d437f.webp)

![KNOT LR8G kit connector side with labels for Ethernet, PoE-in, PoE-out, NanoSIM slot, Modbus, MicroUSB and DC jack](/img/944d0bd720be0572.webp)

![KNOT LR8G kit mounted on a DIN rail](/img/865c394907132195.webp)

## 规格 {#specifications}

| Parameters | Description |
| --- | --- |
| **Product Code** | RB924iR-2nD-BT5&BG770A&R11e-LR9G |
| **Architecture** | MIPSBE |
| **CPU** | QCA9531, 1 core, 650 MHz |
| **RAM** | 64 MB |
| **Storage** | 128 MB NAND |
| **RouterOS License** | 4 |
| **Operating System** | RouterOS v7 |
| **Ethernet** | 2 × 10/100 (Auto MDI/X) |
| **PoE-In** | 802.3af/at, 12–57 V DC |
| **PoE-Out** | Ether2, passive PoE up to 57 V |
| **Max Power Consumption** | 20 W |
| **Wireless 2.4 GHz** | 802.11b/g/n, 2×2, 1.5 dBi |
| **Bluetooth** | 5.2 |
| **USB** | 1 × microUSB (type AB) |
| **SIM** | 1 × nano-SIM |
| **Serial** | RS485 |
| **LoRa Card** | R11e-LR9G, 902–928 MHz (US) up to 27 dBm, Class A/C, GPS via U.FL |
| **Dimensions** | 122 × 87 × 26 mm |
| **Operating Temperature** | −40 °C … +70 °C |
| **IP Rating** | IP20 |
| **MTBF** | ≈ 100 000 h @ 25 °C |
| **Certifications** | CE, FCC, IC, EAC, RoHS |

## 安装 {#mounting}

![KNOT LR8 kit mounted on a DIN rail](/img/60a25f0b55a2a55d.webp)

- 可使用随附的 DIN 导轨安装套件安装设备。适用于标准 35 mm x 7.5 mm DIN 导轨。使用随附的两颗螺丝将其固定到设备上，然后将设备安装到 DIN 导轨。DIN 导轨不在包装内提供。
- 或者，也可以使用设备背面的螺丝孔将设备固定到墙壁上。设备应按图中所示的方式安装，使线缆开口朝下。
**警告：** 该设备安装和操作时，设备与人体之间应保持至少 20 cm 的距离。在住宅环境中操作该设备可能造成无线电干扰。
该设备的安装和配置应由具备资质的人员完成。

## 供电 {#powering}

- 直连电源插孔（外径 5.5 mm、内径 2.1 mm，母头，正极插头）支持 12-57 V DC。
- microUSB 端口支持 5 V 供电。
- 以太网端口支持 802.3af/at PoE 12-57 V DC 供电。
- 在最大负载并连接外设时，功耗可达 20 W。
- 连接到 PoE 适配器：
  - 将设备的以太网线连接到 PoE 适配器的 PoE+DATA 端口。
  - 将以太网线从本地网络（LAN）连接到 PoE 适配器。
  - 将电源线连接到适配器，然后将电源线插入电源插座。

## 扩展槽和端口 {#extension-slots-and-ports}

![KNOT LR8 kit connector side with terminal block, Ethernet ports and power jack](/img/46b18e887e695663.webp)

- 2.4 GHz、802.11b/g/n，天线增益 1.5 dBi。
- KNOT LR8G/9G 的 LR 卡内置 GPS 模块（不支持 GLONASS、BeiDou、Galileo）。
- 两个 10/100 以太网端口，支持交叉/直连网线自动纠正（Auto MDI/X）。可使用直通或交叉网线连接其他网络设备。以太网端口可通过 802.3af/at PoE 供电器接受 12-57 V DC 供电。
- 一个 microUSB 2.0 端口，用于连接外设（不支持供电）。
- 一个 nano SIM 插槽。
- 蓝牙版本 5.2，天线增益 2 dBi。

**KNOT LR9G kit:**

- LR9G card.

## Modbus

KNOT 的 Modbus [配置指南](./docs/internet-of-things/modbus/)。

## 蓝牙天线 {#bluetooth-antenna}

默认情况下，KNOT 内置天线可供使用，但也可以改为连接外接天线，以增加蓝牙工作范围。这适用于 KNOT RB924i-2nD-BT5&BG77 设备。

对于 KNOT LR8 kit、KNOT LR8G kit、KNOT LR9 kit 和 KNOT LR9G kit,Bluetooth 外置天线 pigtail 预留位**不可用**（已经有一个 SMA 插槽被 LoRa 占用）。

要使用外置天线，需要准备一个 U.FL（母头）转 SMA 的连接线（pigtail）以及一个蓝牙天线（可连接到 SMA）。

![KNOT LR8 kit with a Bluetooth antenna attached to the SMA connector, case shown transparent](/img/fdb0c8a7e4b9a21f.webp)

- 拧下 CAT-M/NB 和 GNSS 两个 SMA 插槽之间的螺丝，取下外壳。
- 将 U.FL（母头）转接线连接到主板上的 BT 插槽（如上图所示）。
- 按图示在外壳的特定位置钻孔（外壳内侧的圆形轮廓），并将 SMA 固定到外壳上（钻孔处）。
- 将蓝牙天线连接到 SMA 插槽。
需要在 RouterOS 设置中更改要使用的天线（新连接的“external”或内置的“internal”），路径为 IoT→Bluetooth→Devices→双击 Bluetooth 接口→在 `Antenna` 字段中：

![WinBox Bluetooth device bt1 dialog with the Antenna set to external](/img/0b9b0fd9fbf0ff90.webp)

U.FL 转 SMA 尾纤和外部蓝牙天线不随包装提供。

## GPS and NB/CAT-M

将天线连接到 SMA 连接器：

![KNOT LR8 kit SMA connectors labelled NB/CAT-M and GNSS](/img/fa4fa700c587500b.webp)

对于 KNOT LR8G 套件和 KNOT LR9G 套件，GPS+NB 可以同时工作（GPS 模块位于 LoRa 卡上）。

使用窄带调制解调器和 GPS 时必须连接外部天线。包装中不附带。

名为“modem”的端口用于蜂窝连接（串行/PPP 连接）和 GPS 接收：

```ros
/port print
Flags: I - INACTIVE
Columns: DEVICE, NAME, CHANNELS, USED-BY, BAUD-RATE
#   DEVICE  NAME    CHANNELS  USED-BY  BAUD-RATE
0           modbus         1                9600
1   1-1.4   modem          5              115200
```

默认调制解调器端口通道分配：

1 - GPS port;

2 - AT/modem port;

4 - AUX AT/modem 端口 - 最大带宽 115200bps，仅适用于 KNOT LoRa 套件和带内部 USB 集线器的 KNOT。

### 蜂窝调制解调器配置 {#cellular-modem-configuration}

与 LTE 设备不同，KNOT BG77 默认不提供直接的 IP 调制解调器接口（LTE 接口），而是提供 AT/调制解调器串行端口，用于串行/PPP 连接。

BG77 调制解调器 AT 命令请参阅 [BG77 AT Commands Manual](https://mikrotik.com/product/knot#tab0)。

KNOT 默认预设了串行/PPP 连接：

```ros
/interface ppp-client print
Flags: X - disabled; R - running
 0 R  name="ppp-out1" max-mtu=1500 max-mru=1500 mrru=disabled port=modem data-channel=2 info-channel=4 apn="internet"
      pin="" user="" password="" profile=default phone="" dial-command="ATDT" modem-init="AT+QGPSCFG="priority",1"
      null-modem=no dial-on-demand=yes add-default-route=yes default-route-distance=1 use-peer-dns=yes keepalive-timeout=30
      allow=pap,chap,mschap1,mschap2                     
```

有关调制解调器端口配置的更多详情，请参阅上文的 KNOT 端口配置/映射。

有关串行/PPP 连接的更多详情，请参阅 [PPP 客户端](./docs/mobile-networking/ppp/) 文档。

### GPS configuration

有关 GPS 配置的更多信息，请参阅 [GPS 配置](./docs/mobile-networking/gps/) 指南。

如果遇到 GPS 接收问题：

1. 取下 KNOT 的外壳，并确保 U.FL 尾纤已从 LoRa 卡连接到 SMA 端口。
2. 确保外部 GPS 天线已正确连接到标有 GNSS 的 SMA 端口。

### 蜂窝调制解调器固件升级 {#cellular-modem-firmware-upgrade}

请注意：

- 可以使用任意互联网连接（包括 Wi-Fi 和以太网上行链路）进行 DFOTA 固件检查和升级。因此，对于 BG77 没有蜂窝网络连接的设备（例如仅用作 GPS 接收器时），也可以升级调制解调器固件。
- 当 BG77 调制解调器的串行/PPP 接口使用主 AT/modem 通道（data-channel=2）时，支持固件升级。
要检查当前安装的 BG77 固件版本，请使用以下命令指定 “upgrade=no” 参数：

```ros
/interface/ppp-client/firmware-upgrade ppp-out1 upgrade=no
  installed: BG77LAR02A04_01.001.01.001
     latest: BG77LAR02A04_01.009.01.009              
```

要更新 BG77 调制解调器固件，请将参数设置为 “upgrade=yes”：

```ros
/interface/ppp-client/firmware-upgrade ppp-out1 upgrade=yes
```

## 按钮和跳线 {#buttons-and-jumpers}

`reset` 按钮有三种功能：

- 在启动期间按住此按钮，直到绿色 LED 开始闪烁，松开按钮即可重置 RouterOS 配置。
- 继续按住重置按钮，直到 LED 变为常亮，然后松开按钮以启用 CAP 模式。随后设备将开始搜索 CAPsMAN 服务器。
- 若要使用 [Netinstall](./docs/getting-started/installation-and-upgrade/netinstall/) 实用程序重新安装 RouterOS，请让设备进入 BOOTP 模式。有两种 booter 选项可用：**Regular Booter** 和 **Backup Booter**。建议在其中一个选项不起作用时检查另一个选项。
  - **Regular Booter：** 要进入 etherboot 模式，请在设备上电后等待 1–2 秒，然后按下 **Reset** 按钮。
  - **Backup Booter：** 关闭设备电源。按住 **Reset** 按钮，然后给设备上电。等待 **LED** 序列（闪烁 → 常亮 → 熄灭），然后松开按钮。设备将启动进入 **BOOTP** 模式，可通过 Netinstall 重新安装 RouterOS。具体表现取决于型号，可能由 **USR**、**USER**、**System** 或 **ACT** LED，或由 SFP 端口 LED 指示。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

## GPIO pinout

GPIO 引脚位于外壳下方的板卡上，如图所示：

![KNOT LR8 kit GPIO header on the board with pins 2 to 6 labelled, and the SMA connector detail](/img/aa56f6a091950f7a.webp)

ADC 输入/模拟输入（pin2 或 pin3）：

![Wiring diagram of the analog input on pin2 or pin3 connected to an accumulator battery](/img/0201b8beb9b054ef.webp)

**注意：** *模拟输入电压为 0-60 V。理论分辨率为 4 mV（14bit ADC）。模拟输入阻抗约为 72K Ohm。*

已连接的继电器（pin4 或 pin6）：

![Wiring diagram of the open drain output on pin6 or pin4 switching a relay from a DC source](/img/4b8f177a2150596d.webp)

*注意：最大功耗（针对数字输出开漏晶体管）为 0.48 W。建议在连续工作期间不要超过 24V 或 0.5A。绝对最大漏源电压为 30V，最大电流为 2.8A。*

![Safe operating area graph of drain current against drain-source voltage for 1 ms to DC pulses at 25 C](/img/4c01507e5fd17337.webp)

*GPIO 输出具有开漏配置。**逻辑状态“0”**（晶体管开启状态）使输出晶体管处于低阻状态，输出约为 0 V。**逻辑状态“1”**（晶体管关闭状态）使输出晶体管处于高阻状态，输出电压取决于外部电路。*

防拆开关（pin5）：

![Wiring diagram of the tamper switch connected to digital input Pin5 and GND](/img/597abb74d2c7dc9c.webp)

**注意：** *数字输入电压最大为 0-2.5 V。*

*无 PCB 上拉电阻时：*

- *要在引脚上接收到逻辑“0”，电压应介于 0-1.47 V 之间；*
- *要在引脚上接收到逻辑“1”，电压应介于 1.48-2.5 V 之间。*
*使用 PCB 上拉电阻时：*

- *要在引脚上接收到逻辑“0”，电压应介于 0-1.34 V 之间；*
- *要在引脚上接收到逻辑“1”，电压应介于 1.35-2.5 V 之间。*
*较新的 RouterBOARD 会在 PCB（板上）带有上拉电阻——10k ohm。较早的板卡（首批发布的批次）可能需要外部上拉电阻。*

## 配件 {#accessories}

包装中包含设备随附的以下配件：

- ADAPT1_ 开关电源 24V、1.2A、28.8W、86.8%、VI。
- CAB1_ USB A 母头转 Micro B 线缆。
- SET1_ K-47 壁挂安装套件，两颗螺钉和膨胀管。
- SET2_ K-74 DIN 导轨安装套件。
- Modbus 连接器，A+、B-。

HGO-LTE-W 天线可单独购买。

![HGO-LTE-W white LTE antenna](/img/90314e3eea2eb9bb.webp)

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 配置 {#configuration}

除本文档所述内容外，RouterOS 还包含许多配置选项。建议从这里开始熟悉各项功能：https://mt.lv/help。如果无法使用 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自 internet 端口的所有访问均被阻止）。
出于恢复目的，可以从网络启动设备，详情请参阅 [Netinstall](./docs/getting-started/installation-and-upgrade/netinstall/) 文档。

**注意：** 请事先确认已安装 **iot** 软件包。

如果使用的是 LR8 或 LR9 KNOT 变体，并且希望使用 LoRa 协议，请点击我们的 LoRa 指南。

要查看其他 IoT 功能，请访问 IoT 页面。

## 概述 {#overview}

MQTT 和 HTTP 等协议被广泛用于在 M2M 网络内推送数据。M2M 拓扑可以使用不同的技术（如 Wi-Fi 或 Bluetooth）在网络内发送数据。

KNOT 是 MikroTik IoT 解决方案中的新成员。KNOT 充当 IoT 网关（使用 Narrow Band 和 CAT-M 技术），并使用 Bluetooth 扫描广播信息。借助 Bluetooth 接口，你可以使用 KNOT 进行基于 Bluetooth 广播数据包的资产跟踪和遥测。KNOT 支持任何发送广播数据的 BLE 标签，包括 iBeacon、Eddystone 或任何其他格式。它具备强大的过滤器，仅转发相关数据包并忽略其他数据包。网关处理完其接收到的数据后，可以使用 ISP 连接将数据进一步发布到任何已相应配置的订阅者或服务器。

你只需配置一个脚本。该脚本可以过滤广播信息并将其推送至互联网。

本文介绍如何配置 KNOT 以使用 MQTT 或 http 协议发布数据。

使用 Narrow Band 调制解调器和 GPS 时必须连接外部天线。包装中不附带。

## 报告 {#reports}

进入 `IoT` > `Bluetooth`。

可在 `Advertising reports` 选项卡中查看所有广播设备。

![WinBox Bluetooth Advertising reports tab listing received advertisements](/img/4ee647301a86eb0c.webp)

在此菜单中，按 `Filter` 图标即可设置过滤器。例如，在已知设备 MAC 地址的情况下，可以设置过滤器以仅显示特定报告。

![WinBox Bluetooth Advertising reports tab with a filter applied](/img/bf2032dfd2080349.webp)

按 `+` 图标可添加更多过滤选项。

按 `-` 图标可移除过滤选项。

## MQTT Broker 配置 {#mqtt-broker-configuration}

导航到 `IoT` > `MQTT`。

可以通过 `+` 按钮添加新的代理。

![WinBox MQTT window with the New Broker dialog open and empty fields](/img/1a3a89d9fc694e82.webp)

| 属性 | 说明 |
| --- | --- |
| Name | 标识。代理的名称。 |
| Address | MQTT 代理的 IP 地址或 FQDN 名称，不带 ssl:// 或 tcp:// 前缀。 |
| Port | 代理的网络端口。通常为 1883 或 8883（用于 SSL）。 |
| SSL | 启用/禁用 Secure Socket Layer。如果服务器使用自签名证书或由不受信任的 CA 签发的证书，则必须将服务器的证书 &lt;crt> 文件上传到 RouterOS。将 .cer 文件上传到 `Files` 菜单，并将该文件导入到 System>Certificates 选项卡中的证书中。 |
| Username | MQTT 代理的用户名。 |
| Password | MQTT 代理的密码。 |
| Client Id | 用于连接的唯一 ID。代理使用该 ID 来识别客户端。 |
| Certificate | 如果双向认证需要，则选择证书。 |

**注意：** 无需在 MQTT 代理设置中指定服务器证书（.cer 文件）。`Certificate` 字段用于客户端证书。

**注意：** 必须配置 `Name`、`Address` 和 `Port` 字段。其他参数可以是可选的或必填的，具体取决于服务器/broker 的设置方式。

## 发布 {#publish}

创建 broker 后，点击 `Publish` 按钮。该窗口用于选择 broker 并指定消息信息。

![WinBox MQTT window listing brokers, with the Publish dialog open](/img/d3b62757ecbe08c5.webp)

在 `Broker` 字段（下拉菜单）中选择已配置的 broker。

随后可以指定 `Topic`（代理用于过滤消息的字符串）、`Message`（消息本身）、`QoS`（指示消息的服务质量级别）和 `Retain`（保留还是丢弃消息）参数。

**注意：** 必须配置 `Broker` 和 `Topic` 字段。`Message`、`QoS` 和 `Retain` 可以是可选或必填，取决于服务器/代理的设置方式。

## MQTT 与脚本配合的场景 {#mqtt-with-script-scenario}

MQTT 代理可以配合脚本进行配置。

创建新脚本，以模板为参考，相应更改参数并运行脚本。

以符号“**#**”开头的每一行均为说明性内容，描述该行下方将要配置的参数。更改引号“”内适用于具体情况的参数。

脚本示例：

```ros
## Required packages: iot

################################ Configuration ################################
## Name of an existing MQTT broker that should be used for publishing
:local broker "Demo Device"

## MQTT topic where the message should be published
:local topic "v1/devices/me/telemetry"

## Interface whose MAC should be used as 'Locator ID'
:local locatorIface "ether1"

## POSIX regex for filtering advertisement Bluetooth addresses. E.g. "^BC:33:AC"
## would only include addresses which start with those 3 octets.
## To disable this filter, set it to ""
:local addressRegex ""

## POSIX regex for filtering Bluetooth advertisements based on their data. Same
## usage as with 'addressRegex'.
:local advertisingDataRegex ""

## Signal strength filter. E.g. -40 would only include Bluetooth advertisements
## whose signal strength is stronger than -40dBm.
## To disable this filter, set it to ""
:local rssiThreshold ""

#################################### System ###################################
:put ("[*] Gathering system info...")
:local ifaceMac [/interface get [/interface find name=$locatorIface] mac-address]
:local cpuLoad [/system resource get cpu-load]
:local freeMemory [/system resource get free-memory]
:local usedMemory ([/system resource get total-memory] - $freeMemory)
:local rosVersion [/system package get value-name=version \
    [/system package find where name ~ "^routeros"]]
:local model [/system routerboard get value-name=model]
:local serialNumber [/system routerboard get value-name=serial-number]
## Health is a bit iffy since '/system health' does not have 'find' in ROS6
:local health [/system health print as-value]
:local supplyVoltage 0
:local boardTemp 0
:foreach entry in=$health do={
    :if ($entry->"name" = "voltage") do={:set $supplyVoltage ($entry->"value")}
    :if ($entry->"name" = "board-temperature1") do={:set $boardTemp ($entry->"value")}
}

################################## Bluetooth ##################################
:put ("[*] Gathering Bluetooth info...")
:global btOldestAdvertisementTimestamp
:if ([:typeof $btOldestAdvertisementTimestamp] = "nothing") do={
    # First time this script has been run since booting, need to initialize
    # persistent variables
    :set $btOldestAdvertisementTimestamp 0
}
:local btProcessingStart [/system clock get time]
:local advertisements [/iot bluetooth scanners advertisements print detail \
    as-value where \
        epoch > $btOldestAdvertisementTimestamp and \
        address ~ $addressRegex and \
        data ~ $advertisingDataRegex and \
        rssi > $rssiThreshold
]
:local advJson ""
:local advCount 0
:local advSeparator ""
:local lastAdvTimestamp 0
## Remove semicolons from MAC/Bluetooth addresses
:local minimizeMac do={
    :local minimized
    :local lastIdx ([:len $address] - 1)
    :for idx from=0 to=$lastIdx step=1 do={
        :local char [:pick $address $idx]
        :if ($char != ":") do={
            :set $minimized "$minimized$char"
        }
    }
    :return $minimized
}

:foreach adv in=$advertisements do={
    :local address ($adv->"address")
    :local ts ($adv->"epoch")
    :local rssi ($adv->"rssi")
    :local ad ($adv->"data")
    :local obj "\
        {\
            \"id\":\"$[$minimizeMac address=$address]\",\
            \"ts\":$ts,\
            \"rssi\":$rssi,\
            \"ed\":{\
                \"ad\":\"$ad\"\
            }\
        }"
    :set $advCount ($advCount + 1)
    :set $lastAdvTimestamp $ts
    # Ensure that the last object is not terminated by a comma
    :set $advJson "$advJson$advSeparator$obj"
    :if ($advSeparator = "") do={
        :set $advSeparator ","
    }
}

:if ($advCount > 0) do={

    :set $btOldestAdvertisementTimestamp $lastAdvTimestamp

}

:put ("[*] Found $advCount new advertisements \
    (processing time: $[([/system clock get time] - $btProcessingStart)])")

#################################### MQTT #####################################
:local message \
    "{\
        \"clientId\":\"$[/iot mqtt brokers get value-name=client-id \
            [/iot mqtt brokers find name=$broker]]\",\
        \"t\":0,\
        \"v\":1,\
        \"OldestAdvertisementTimestamp\":$btOldestAdvertisementTimestamp,\
        \"locs\":[{\
            \"id\":\"$[$minimizeMac address=$ifaceMac]\",\
            \"tags\":[$advJson],\
            \"ed\":{\
                \"model\":\"$model\",\
                \"sn\":\"$serialNumber\",\
                \"ros\":\"$rosVersion\",\
                \"cpu\":$cpuLoad,\
                \"umem\":$usedMemory,\
                \"fmem\":$freeMemory,\
                \"psu\":$supplyVoltage,\
                \"temp\":$boardTemp\
            }\
        }]\
    }"
:log info "$message";
:put ("[*] Total message size: $[:len $message] bytes")
:put ("[*] Sending message to MQTT broker...")
/iot mqtt publish broker=$broker topic=$topic message=$message
:put ("[*] Done")
```

要运行此脚本，Broker 应已预先配置：

![WinBox Broker Demo Device dialog with the address demo.thingsboard.io, port 1883](/img/ce0edf2496617c43.webp)

例如，thingsboard 只需要上方截图中显示的设置。成功配置代理后，脚本中唯一需要更改的内容是：

```ros
:local broker "Demo Device"
```

行，应在此处在引号 “” 内指定 broker 的名称。

Another line that should be taken into account is:

```ros
:local topic "v1/devices/me/telemetry"
```

，其中应指定主题。

脚本配置的其余部分取决于整体需求。脚本中说明了配置为发布的具体参数。

导航到 `System` > `Scripts`，并在其中添加一个新脚本（例如命名为 script1）。

要运行脚本，可以使用命令行：

`/system script run script1`

## 使用脚本场景进行 HTTP fetch {#http-fetch-with-script-scenario}

发布数据的另一种方式是使用 HTTP（而不是 MQTT）。这可以通过 fetch 工具实现。

原理相同：

创建新脚本，以模板为参考，相应修改参数，然后运行脚本。

每一行以符号 “**#**” 开头的内容均为说明性文字，用于描述该行下方将要配置的参数。请修改引号 "" 内的参数，使其适用于你的具体情况。

脚本示例：

```ros
## Required packages: iot

################################ Configuration ################################
## Interface whose MAC should be used as 'Locator ID'
:local locatorIface "ether1"

## POSIX regex for filtering advertisement Bluetooth addresses. E.g. "^BC:33:AC"
## would only include addresses which start with those 3 octets.
## To disable this filter, set it to ""
:local addressRegex ""

## POSIX regex for filtering Bluetooth advertisements based on their data. Same
## usage as with 'addressRegex'.
:local advertisingDataRegex ""

## Signal strength filter. E.g. -40 would only include Bluetooth advertisements
## whose signal strength is stronger than -40dBm.
## To disable this filter, set it to ""
:local rssiThreshold ""

#################################### System ###################################
:put ("[*] Gathering system info...")
:local ifaceMac [/interface get [/interface find name=$locatorIface] mac-address]
:local cpuLoad [/system resource get cpu-load]
:local freeMemory [/system resource get free-memory]
:local usedMemory ([/system resource get total-memory] - $freeMemory)
:local rosVersion [/system package get value-name=version \
    [/system package find where name ~ "^routeros"]]
:local model [/system routerboard get value-name=model]
:local serialNumber [/system routerboard get value-name=serial-number]
## Health is a bit iffy since '/system health' does not have 'find' in ROS6
:local health [/system health print as-value]
:local supplyVoltage 0
:local boardTemp 0
:foreach entry in=$health do={
    :if ($entry->"name" = "voltage") do={:set $supplyVoltage ($entry->"value")}
    :if ($entry->"name" = "board-temperature1") do={:set $boardTemp ($entry->"value")}
}

################################## Bluetooth ##################################
:put ("[*] Gathering Bluetooth info...")
:global btOldestAdvertisementTimestamp
:if ([:typeof $btOldestAdvertisementTimestamp] = "nothing") do={
    # First time this script has been run since booting, need to initialize
    # persistent variables
    :set $btOldestAdvertisementTimestamp 0
}
:local btProcessingStart [/system clock get time]
:local advertisements [/iot bluetooth scanners advertisements print detail \
    as-value where \
        epoch > $btOldestAdvertisementTimestamp and \
        address ~ $addressRegex and \
        data ~ $advertisingDataRegex and \
        rssi > $rssiThreshold
]
:local advJson ""
:local advCount 0
:local advSeparator ""
:local lastAdvTimestamp 0
## Remove semicolons from MAC/Bluetooth addresses
:local minimizeMac do={
    :local minimized
    :local lastIdx ([:len $address] - 1)
    :for idx from=0 to=$lastIdx step=1 do={
        :local char [:pick $address $idx]
        :if ($char != ":") do={
            :set $minimized "$minimized$char"
        }
    }
    :return $minimized
}

:foreach adv in=$advertisements do={
    :local address ($adv->"address")
    :local ts ($adv->"epoch")
    :local rssi ($adv->"rssi")
    :local ad ($adv->"data")
    :local obj "\
        {\
            \"id\":\"$[$minimizeMac address=$address]\",\
            \"ts\":$ts,\
            \"rssi\":$rssi,\
            \"ed\":{\
                \"ad\":\"$ad\"\
            }\
        }"
    :set $advCount ($advCount + 1)
    :set $lastAdvTimestamp $ts
    # Ensure that the last object is not terminated by a comma
    :set $advJson "$advJson$advSeparator$obj"
    :if ($advSeparator = "") do={
        :set $advSeparator ","
    }
}

:if ($advCount > 0) do={

    :set $btOldestAdvertisementTimestamp $lastAdvTimestamp

}

:put ("[*] Found $advCount new advertisements \
    (processing time: $[([/system clock get time] - $btProcessingStart)])")

#################################### MQTT #####################################
:local message \
    "{\
        \"t\":0,\
        \"v\":1,\
        \"OldestAdvertisementTimestamp\":$btOldestAdvertisementTimestamp,\
        \"locs\":[{\
            \"id\":\"$[$minimizeMac address=$ifaceMac]\",\
            \"tags\":[$advJson],\
            \"ed\":{\
                \"model\":\"$model\",\
                \"sn\":\"$serialNumber\",\
                \"ros\":\"$rosVersion\",\
                \"cpu\":$cpuLoad,\
                \"umem\":$usedMemory,\
                \"fmem\":$freeMemory,\
                \"psu\":$supplyVoltage,\
                \"temp\":$boardTemp\
            }\
        }]\
    }"
:log info "$message";
:put ("[*] Total message size: $[:len $message] bytes")
/tool fetch http-method=post http-header-field="Content-Type:application/json" http-data=$message url="https://demo.thingsboard.io/api/v1/Q99YlBqv59NdzOel6tyP/telemetry"
:put ("[*] Done")
```

相应修改 URL（取决于服务器配置）。

```ros
/tool fetch http-method=post http-header-field="Content-Type:application/json" http-data=$message url="https://demo.thingsboard.io/api/v1/Q99YlBqv59NdzOel6tyP/telemetry"
```

导航至 `System` > `Scripts`，并在其中添加新脚本（例如将其命名为 script1）。

要运行脚本，可以使用命令行：

`/system script run script1`

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 扫描二维码并选择所需操作系统。
- 安装并打开该应用。
- 默认情况下，IP 地址和用户名已预先填入。
- 点击 Connect，通过无线网络与设备建立连接。
- 选择 Quick setup，应用将通过几个简单步骤引导完成所有基本配置设置。
- 可使用高级菜单完整配置所有必要的设置。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

**Bluetooth 认证产品**

![Bluetooth logo](/img/cf3c8d2919f980e2.webp)

本产品已成功完成 Bluetooth 认证流程。有关 Bluetooth 认证产品的更多信息，请使用以下链接：https://launchstudio.bluetooth.com/Listings/Search
