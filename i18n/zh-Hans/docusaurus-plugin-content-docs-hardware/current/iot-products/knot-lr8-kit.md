---
title: "KNOT LR8 kit"
slug: /knot-lr8-kit
source: https://manual.mikrotik.com/hardware/knot-lr8-kit
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T18:59:40.157Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/knot-lr8-kit-14575ab2838632fcb5f7fa7175683a56.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![KNOT LR8 kit connector side with Ethernet ports, power jack and SMA connector](/img/7955d232dcd19d10.webp)

## [KNOT LR8 kit](https://mikrotik.com/product/knot_lr8) (RB924iR-2nD-BT5&BG77&R11e-LR8)

适用于最灵活且最具成本效益的部署场景的 IoT 网关。完整规格和宣传册请参阅 [KNOT LR8 kit 产品页面](https://mikrotik.com/product/knot_lr8)。

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，请了解与电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应按照所有国家和地区的法律法规进行。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计用于安装在 35 mm DIN 导轨上或壁挂安装。开始安装前请仔细阅读安装说明。使用错误的硬件或未遵循正确的操作步骤，可能导致人员处于危险境地并损坏系统。
- 本产品设计用于室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商批准且可在本产品原包装中找到的电源和附件。
- 将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的断开方式是从电源插座上拔下电源插头。
- 客户有责任遵守当地国家的法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

- 确保互联网服务提供商允许更换硬件，并会自动分配 IP 地址；
- 将 ISP 线缆连接到第一个以太网端口；
- 将设备连接到电源；
- 在计算机上打开网络连接部分，找到名为“MikroTik-…”的无线网络。连接到该网络（在贴纸上查看无线密码）；
- 使用移动应用程序建立连接。也可以通过网页浏览器中的 WebFig 或 WinBox 配置工具（https://mt.lv/winbox）进行连接。**提供多种配置方式以确保可访问性；**
- 使用所选工具开始配置，默认 IP 地址为 `192.168.88.1`。如果该 IP 地址不可用，请使用 WinBox 并选择 `Neighbors` 选项卡查找设备；
- 使用 MAC 地址进行连接。用户名为“admin”，没有密码（某些型号请在贴纸上查看用户密码和无线密码）；
- 单击 `Check for updates` 按钮，将 RouterOS 更新到最新版本。
- 如需手动更新，请访问 mikrotik.com，选择您的型号，并从 `Downloads` 部分下载所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的 `Files` 菜单，然后重启设备；
- 将 RouterOS 升级到最新版本可确保获得最佳性能、稳定性和安全更新；
- 在 Quick Set → WISP AP 菜单中，选择您所在的国家/地区以应用相应的法规设置；
- 设置无线网络密码；
- 设置路由器密码。

*包装中不包含 U.FL 转 SMA 转接线和外部蓝牙天线。*

## 规格 {#specifications}

| Parameters | Description |
| --- | --- |
| **Product Code** | RB924iR-2nD-BT5&BG77&R11e-LR8 |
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
| **LoRa Card** | R11e-LR8, 863–870 MHz (EU), 14 dBm, Class A/C |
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
- 内置 GPS 模块（GPS、GLONASS、BeiDou、Galileo），适用于 KNOT、KNOT LR8 和 KNOT LR9。KNOT LR8G/9G 的 LR 卡内置 GPS 模块（不支持 GLONASS、BeiDou、Galileo）。
- 两个 10/100 以太网端口，支持自动交叉/直通线缆纠正（Auto MDI/X）。连接其他网络设备时，可使用直通线或交叉线。以太网端口接受来自 802.3af/at PoE 注入器的 12-57 V DC 电源。
- 一个 microUSB 2.0 端口，用于供电（仅 KNOT LR8/LR8G 和 KNOT LR9/LR9G 套件可通过该端口连接外设）。
- 一个 nano SIM 插槽。
- 蓝牙版本 5.2，天线增益 2 dBi。

**KNOT LR8 kit:**

- LR8 card.

## Modbus

KNOT 的 Modbus 配置指南。

## 蓝牙天线 {#bluetooth-antenna}

默认情况下，KNOT 内置天线可供使用，但也可以改为连接外接天线，以增加蓝牙工作范围。这适用于 KNOT RB924i-2nD-BT5&BG77 设备。

For the KNOT LR8 kit, KNOT LR8G kit, KNOT LR9 kit and KNOT LR9G kit, Bluetooth external antenna pigtail placeholder is **not available** (there is already an SMA slot in place that is used by the LoRa).

To use an external antenna, you will need a U.FL (female) to SMA connector (pigtail) and a Bluetooth antenna (that can be attached to the SMA).

![KNOT LR8 kit with a Bluetooth antenna attached to the SMA connector, case shown transparent](/img/fdb0c8a7e4b9a21f.webp)

- Unscrew the screw between two SMA slots for CAT-M/NB and GNSS and remove the case.
- Connect U.FL (female) pigtail to the BT slot on the board (as shown in the picture above).
- Drill the hole in the board's case in the specific spot (circular outline from the inside of the case) as per the picture, and attach SMA to the case (where the hole was drilled).
- Connect Bluetooth antenna to the SMA slot.
You will need to change the antenna that you wish to use (newly connected "external" or the build-in "internal") in the RouterOS settings (under IoT→ Bluetooth→Devices→double-click on the Bluetooth interface→ in the `Antenna` field):

![WinBox Bluetooth device bt1 dialog with the Antenna set to external](/img/0b9b0fd9fbf0ff90.webp)

U.FL to SMA pigtail and the external Bluetooth antenna are not provided with the package.

## GPS and NB/CAT-M

Attach your antennas to the SMA connectors:

![KNOT LR8 kit SMA connectors labelled NB/CAT-M and GNSS](/img/fa4fa700c587500b.webp)

BG77 supports NB and GNSS. For the KNOT, KNOT LR8 and KNOT LR9 kit, both (NB+GNSS) cannot be used together simultaneously.

An example of the configuration to automate the switch between the cellular and GNSS priority is shown below under the **Cellular and GNSS priority switch automation** section. Please also check the [WWAN and GNSS priority automatization](./docs/mobile-networking/bg77-modem-at-commands/wwan-and-gnss-priority-automatization/) guide.

External antennas must be connected to use the Narrow Band modem and GPS. Not provided with the package.

A port named "modem" is used for cellular connection (serial/PPP connection) and GNSS NMEA data:

```ros
/port print
Flags: I - INACTIVE
Columns: DEVICE, NAME, CHANNELS, USED-BY, BAUD-RATE
#   DEVICE  NAME    CHANNELS  USED-BY  BAUD-RATE
0           modbus         1                9600
1   1-1.4   modem          5              115200
```

Default modem port channel assignment:

1 - GNSS NMEA output port;

2 - AT/modem port;

4 - AUX AT/modem port - max bandwidth 115200bps, available only for KNOT LoRa kits and KNOT with an internal USB hub.

### Cellular modem configuration

Unlike LTE devices, the KNOT BG77 by default does not provide a direct IP modem interface (LTE interface), but provides AT/modem serial port which is used for serial/PPP connection.

BG77 modem AT commands can be found in the [BG77 AT Commands Manual](https://mikrotik.com/product/knot#tab0).

KNOT by default has a serial/PPP connection preset:

```ros
/interface ppp-client print
Flags: X - disabled; R - running
 0 R  name="ppp-out1" max-mtu=1500 max-mru=1500 mrru=disabled port=modem data-channel=2 info-channel=4 apn="internet"
      pin="" user="" password="" profile=default phone="" dial-command="ATDT" modem-init="AT+QGPSCFG="priority",1"
      null-modem=no dial-on-demand=yes add-default-route=yes default-route-distance=1 use-peer-dns=yes keepalive-timeout=30
      allow=pap,chap,mschap1,mschap2                     
```

For more details on modem port configuration please see the KNOT port configuration/map above.

For more details on serial/PPP connection please check the [PPP Client](./docs/mobile-networking/ppp/) documentation.

### GNSS configuration

You can find more information by checking the [GNSS configuration](./hardware/knot-lr8-kit/#gnss-configuration) guide.

BG77 modem shares the same receiver for IoT cellular connectivity and GNSS signal reception. The preferred service can be prioritized by using the **modem-init** string (configured under `/interface ppp-client`) and GNSS service **init-string** (configured under `/system gps`).

AT commands are:

AT+QGPSCFG="priority",0 → to prioritize GNSS;
AT+QGPSCFG="priority",1 → to prioritize cellular IoT connectivity;

AT+QGPSEND → to stop GNSS reception;
AT+QGPS=1 → to start GNSS reception.

Additionally, you can configure Supported GNSS Constellations with the help of the AT command:

AT+QGPSCFG="gnssconfig"[,&lt;GNSS_config>]

,which takes effect only after the module is rebooted and where &lt;GNSS_config> represents the Constellations themselves (can be "1" to "5"):

- 1 → GPS + GLONASS
- 2 → GPS + BeiDou
- 3 → GPS + Galileo
- 4 → GPS + QZSS
- 5 → Variable - one of the options (1–4) is selected based on MCC of the camped network

### Cellular modem firmware upgrade

Please note that:

- DFOTA firmware check/upgrade can be done using any internet connection (including wi-fi and ethernet uplinks). As a result, the modem firmware can be upgraded for devices where BG77 does not have cellular connectivity, eg when its used as a GPS receiver only.
- Firmware upgrade is supported when BG77 modem serial/PPP interface is using the main AT/modem channel (data-channel=2).
To check currently installed BG77 firmware version, specify "upgrade=no" parameter using the command:

```ros
/interface/ppp-client/firmware-upgrade ppp-out1 upgrade=no
  installed: BG77LAR02A04_01.001.01.001
     latest: BG77LAR02A04_01.009.01.009              
```

To update BG77 modem firmware, set the parameter "upgrade=yes":

```ros
/interface/ppp-client/firmware-upgrade ppp-out1 upgrade=yes            
```

### Cellular and GNSS priority switch automation

Automation can be achieved using ppp profile **on-down** script, **idle-timeout** features and PPP interface **dial on demand** setting.

When implemented, BG77 modem will use cellular data when there is internet traffic present (during this time GNSS coordinates are not received), and will automatically enable GPS reception when there is no internet traffic detected.

**Idle-timeout** parameter specifies the amount of time after which the link will be terminated if there is no activity present.

**On-down** script field allows you to configure a script that will be run every time the PPP interface goes down (including after **idle-timeout** inactivity). The script will set modem's priority to GNSS reception.

**Dial-on-demand** will make sure that PPP interface tries to establish the connection only when there is outgoing traffic present (additionally, the modem will automatically set WWAN/cellular connection priority). This will make sure that after **idle-timeout** occurs, the connection is not automatically reestablished unless outgoing packets are detected.

By combining the three features, you can achieve the scenario, where:

- If you have outgoing traffic, PPP interface is going to be up (because of the **dial on demand**) and the priority will be set to the cellular connection. PPP interface's modem initialization AT command (that is configured under PPP interface's `modem-init="AT+QGPSCFG=\"priority\",1"` setting) for WWAN priority is sent. During this time, GPS coordinates will not be received.
- If no traffic is detected after **idle-timeout** inactivity window, the PPP interface will go down and, because of the **dial on demand** setting, it will not establish the connection until outgoing packets are detected. This is where **on-down** script is run that switches WWAN priority to GNSS priority.
In order to implement it, simply add a new PPP profile:

```ros
/ppp profile add idle-timeout=30s name=BG77 on-down="/interface ppp-client at-chat [find where modem-init=\"AT+QGPSCFG=\\\"priority\\\",1\"] input=\"AT+QGPSCFG=\\\"priority\\\",0\""
```

The example above, creates a new profile with the name "BG77", sets **idle-timeout** to 30 seconds, and enables the **on-down** script that will send GNSS priority AT command.

After that, make sure to apply this newly created profile onto the PPP interface:

```ros
/interface ppp-client set [find] profile=BG77
```

And confirm that it was applied (`profile=BG77`):

```ros
/interface ppp-client print
Flags: X - disabled; R - running
0 R name="ppp-out1" max-mtu=1500 max-mru=1500 mrru=disabled port=modem data-channel=2 info-channel=2
apn="internet" pin="" user="" password="" profile=BG77 phone="" dial-command="ATDT" 
modem-init="AT+QGPSCFG="priority",1" null-modem=no dial-on-demand=yes add-default-route=yes
default-route-distance=1 use-peer-dns=yes keepalive-timeout=30 allow=pap,chap,mschap1,mschap2

```

## Buttons and jumpers

The reset button has three functions:

- Hold this button during boot time until the green LED light starts flashing, release the button to reset RouterOS configuration.
- Keep holding the reset button until the LED turns solid, then release it to enable CAP mode. The device will then start searching for a CAPsMAN server.
- To reinstall RouterOS using the [Netinstall](./docs/getting-started/installation-and-upgrade/netinstall/) utility, enter the device into BOOTP mode. Two booter options are available: the **Regular Booter** and the **Backup Booter**. It is recommended to verify both options in case one does not work.
  - **Regular Booter:** To enter etherboot mode, press the **Reset** button after powering on the device and waiting 1–2 seconds.
  - **Backup Booter:** Power off the device. Press and hold the **Reset** button, then power on the device. Wait for the **LED** sequence (blinking → steady → off), then release the button. The device will boot into **BOOTP** mode, ready for RouterOS reinstallation via Netinstall. Depending on the model, this may be indicated by the **USR, USER, System**, or **ACT** LED, or by the SFP port LED.

Regardless of the above option used, the system will load the backup RouterBOOT loader if the button is pressed before power is applied to the device. Useful for RouterBOOT debugging and recovery.

## GPIO pinout

GPIO pins are located on the board under the case as shown in the picture:

![KNOT LR8 kit GPIO header on the board with pins 2 to 6 labelled, and the SMA connector detail](/img/aa56f6a091950f7a.webp)

ADC input/analog input (pin2 or pin3):

![Wiring diagram of the analog input on pin2 or pin3 connected to an accumulator battery](/img/0201b8beb9b054ef.webp)

**Note:** *Analog input voltage is 0-60 V. Theoretical resolution is 4 mV (14bit ADC). Analog input impedance is approximately 72K Ohm.*

Connected relays (pin4 or pin6):

![Wiring diagram of the open drain output on pin6 or pin4 switching a relay from a DC source](/img/4b8f177a2150596d.webp)

*note: The maximum power dissipation (for digital output open drain transistor) is 0.48 W.It is recommended not to exceed 24V or 0.5A during continuous operation. Absolute maximum drain-source voltage is 30V , and the maximum amperage is 2.8A .*

![Safe operating area graph of drain current against drain-source voltage for 1 ms to DC pulses at 25 C](/img/4c01507e5fd17337.webp)

*GPIO output has an open drain configuration. **Logical state "0"** (open transistor state) sets the output transistor in a low resistance state and the output is ~0V. **Logical state "1"** (closed transistor state) sets the output transistor in a high resistance state and the output voltage depends on the external circuit.*

Tamper switch (pin5):

![Wiring diagram of the tamper switch connected to digital input Pin5 and GND](/img/597abb74d2c7dc9c.webp)

**Note:** *Digital input voltage is 0-2.5 V max.*

*Without PCB pull-up resistor:*

- *to receive a logical "0" on the pin, the voltage should be between 0-1.47 V;*
- *to receive a logical "1" on the pin, the voltage should be between 1.48-2.5 V.*
*With PCB pull-up resistor:*

- *to receive a logical "0" on the pin, the voltage should be between 0-1.34 V;*
- *to receive a logical "1" on the pin, the voltage should be between 1.35-2.5 V.*
*Newer routerboards will have a pull-up resistor on the PCB (on the board) - 10k ohm. Older boards (the first released batch) may need an external pull-up resistor.*

## Accessories

The package includes the following accessories that come with the device:

- ADAPT1_ EU/US Switching Power Supply 24V, 1.2A, 28.8W, 86.8%, VI.
- CAB1_ USB A Female to Micro B cable.
- SET1_ K-47 wall mount set, two screws, and dowels.
- SET2_ K-74 Din rail mount set.
- Modbus connector, A+, B-.

HGO-LTE-W antenna can be purchased separately.

![HGO-LTE-W white LTE antenna](/img/90314e3eea2eb9bb.webp)

## Operating system support

The device supports RouterOS v7 and above. The specific factory-installed version is listed in `/system resource`. Other operating systems have not been tested.

## Configuration

RouterOS includes many configuration options in addition to what is described in this document. We suggest starting here to get yourself accustomed to the possibilities: https://mt.lv/help. In case an IP connection is not available, the WinBox tool (https://mt.lv/winbox) can be used to connect to the MAC address of the device from the LAN side (all access is blocked from the internet port by default).
For recovery purposes, it is possible to boot the device from the network, see [Netinstall](./docs/getting-started/installation-and-upgrade/netinstall/) documentation.

**Note:** Make sure that the **iot** package is installed beforehand.

If you have LR8 or LR9 KNOT variant, and you are interested in using LoRa protocol, click on our LoRa guide.

To check other IoT features, visit IoT page.

## Overview

Protocols such as MQTT and HTTP are widely used to push data within M2M networks. M2M topologies can use different technologies, such as Wi-Fi or Bluetooth to send data within networks.

KNOT is a new addition to one of our IoT solutions. KNOT acts as an IoT gateway (that uses Narrow Band and CAT-M technology) and uses Bluetooth to scan broadcasted information. With the Bluetooth interface, you can use the KNOT for asset tracking and telemetry based on Bluetooth advertisement packets. KNOT supports any BLE tag that sends advertisement data. iBeacon, Eddystone, or any other format. It has powerful filters for forwarding only relevant packets and ignoring others. After the gateway processes the data that it receives, it can use an ISP connection to publish the data further to any subscriber or server that is configured accordingly.

All you need to do is to configure a script. The script can filter broadcasted information and push it to the internet.

This article explains how to configure KNOT to publish data using MQTT or http protocols.

External antennas must be connected to use the Narrow Band modem and GPS. Not provided with the package.

## Reports

Navigate to `IoT` > `Bluetooth`.

You can find all broadcasting devices in the `Advertising reports` tab.

![WinBox Bluetooth Advertising reports tab listing received advertisements](/img/4ee647301a86eb0c.webp)

In this menu, you can set up a filter by pressing the `Filter` icon. For example, knowing the MAC address of the device, you can set up a filter to only show specific reports.

![WinBox Bluetooth Advertising reports tab with a filter applied](/img/bf2032dfd2080349.webp)

You can add more filter options using `+` icon.

You can remove filter options using `-` icon.

## MQTT Broker configuration

Navigate to `IoT` > `MQTT`.

You can add a new broker via `+` button.

![WinBox MQTT window with the New Broker dialog open and empty fields](/img/1a3a89d9fc694e82.webp)

| Properties | Description |
| --- | --- |
| Name | Identification. Brokers name. |
| Address | IP address or FQDN name of the MQTT broker without ssl:// or tcp:// prefix. |
| Port | Network port of the broker. Usually, 1883 or 8883 (for SSL). |
| SSL | Enable/Disable Secure Socket Layer. If the server uses a self-signed certificate or certificate signed by a non-trusted CA, you have to upload the server's certificates &lt;crt> file to RouterOS. Upload .cer file to the `Files` menu and import the file to certificates in the System>Certificates tab. |
| Username | Username for MQTT broker. |
| Password | Password for MQTT broker. |
| Client Id | A unique ID used for the connection. The broker uses this ID to identify the client. |
| Certificate | Chose a certificate if required for the two-way authentication. |

**Note:** You do not have to specify servers certificate (.cer file) in the MQTT broker settings. The `Certificate` field is used for the client's certificate.

**Note:** `Name`, `Address`, and `Port` field configuration is required. Other parameters can be optional or required - depends on how the server/broker is set up.

## Publish

After you create a broker, click the `Publish` button. This box allows you to choose a broker and specify message information.

![WinBox MQTT window listing brokers, with the Publish dialog open](/img/d3b62757ecbe08c5.webp)

Select an already configured broker in the `Broker` field (scroll-down menu).

You can then specify the `Topic` (a string used by a broker to filter messages), `Message` (the message itself), `QoS` (indicates Quality of Service level for the message), and `Retain` (whether to retain the message or discard it) parameters.

**Note:** `Broker` and `Topic` field configuration is required. `Message`, `QoS`, and `Retain` can be optional or required - depends on how the server/broker is set up.

## MQTT with script scenario

MQTT broker can be configured with scripts.

Create a new script, use the template as a reference, change the parameters accordingly and run the script.

Every line that begins with a symbol "**#**" is instructional and it describes the parameter that is going to be configured below the line. Change the parameters within quotation marks "" that would apply to your specific case.

Script example:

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

To run this script, the Broker should be pre-configured:

![WinBox Broker Demo Device dialog with the address demo.thingsboard.io, port 1883](/img/ce0edf2496617c43.webp)

For example, thingsboard only requires settings that are shown in the screenshot above. When you successfully configure the broker, the only thing that needs to be changed in the script is:

```ros
:local broker "Demo Device"
```

line, where you should specify the broker's name within the quotation marks "".

Another line that should be taken into account is:

```ros
:local topic "v1/devices/me/telemetry"
```

, where you should specify the topic.

The rest of the script configuration depends on the overall requirements. The script explains which exact parameters are configured to be published.

Navigate to `System` > `Scripts` and add a new script there (name it, for example, script1).

To run the script, you can use the command line:

`/system script run script1`

## HTTP fetch with script scenario

Another way to publish data is to use HTTP (instead of MQTT). This can be achieved using fetch tool.

The same principles apply:

Create a new script, use the template as a reference, change the parameters accordingly and run the script.

Every line that begins with a symbol "**#**" is instructional and it describes the parameter that is going to be configured below the line. Change the parameters within quotation marks "" that would apply to your specific case.

Script example:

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

Change the URL accordingly (depends on the server configuration).

```ros
/tool fetch http-method=post http-header-field="Content-Type:application/json" http-data=$message url="https://demo.thingsboard.io/api/v1/Q99YlBqv59NdzOel6tyP/telemetry"
```

Navigate to `System` > `Scripts` and add a new script there (name it, for example, script1).

To run the script, you can use the command line:

`/system script run script1`

## MikroTik mobile app

Use the MikroTik smartphone app to configure your router in the field, or to apply the most basic initial settings for your MikroTik home access point.

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- Scan QR code and choose your preferred OS.
- Install and open the application.
- By default, the IP address and user name will be already entered.
- Click Connect to establish a connection to your device through a wireless network.
- Choose Quick setup and the application will guide you through all basic configuration settings in a couple of easy steps.
- An advanced menu is available to fully configure all necessary settings.

To avoid pollution of the environment, please separate the device from household waste and dispose of it in a safe manner, such as in designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.

**Bluetooth Qualified Product**

![Bluetooth logo](/img/cf3c8d2919f980e2.webp)

This product has successfully completed Bluetooth Qualification Process. For more information on Bluetooth Qualified products please use the following link: https://launchstudio.bluetooth.com/Listings/Search
