---
title: "FTC21"
slug: /ftc21
source: https://manual.mikrotik.com/hardware/ftc21
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T14:08:08.082Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/ftc21-dc1c278aa668074cb0e4860f0b811b57.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![FTC21](/img/40dce66458a522a1.jpg)

## [FTC21](https://mikrotik.com/product/ftc21)

一款防风雨 IP55 光纤转铜缆转换器，具备面向光纤和以太网部署的管理功能。其运行完整版 SwOS Lite，并提供接口监控、VLAN 支持、SNMP 报告、基本流量整形，以及带访问控制列表的数据包过滤。完整规格和宣传册请参阅 [FTC21 产品页面](https://mikrotik.com/product/ftc21)。

## 安全警告 {#safety-warnings}

- 操作任何 MikroTik 设备之前，请了解电气电路相关危险，并熟悉防止事故的标准做法。安装人员应熟悉网络结构、术语和概念。
- 仅使用制造商批准且可在本产品原包装中找到的配件。
- 本设备应由经过培训且具备资质的人员按照本安装说明进行安装。安装人员负责确保设备安装符合当地和国家电气规范。请勿尝试拆解、维修或改装设备。
- 本产品设计用于室内或室外杆上安装。开始安装前，请仔细阅读安装说明。未使用正确的硬件和配置，或未遵循正确的操作流程，可能造成人员危险和系统损坏。
- 强烈建议仅在室内场景中使用 AC/DC 电源。
- 插座应安装在设备附近，且应便于接近。
- 无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 如果设备发生故障，请断开其电源。最快的方法是从电源插座上拔下电源适配器。

## 快速入门 {#quickstart}

- 使用螺丝刀拧下中央螺丝并取下塑料盖；
- 盖板下方有以太网端口和 SFP 端口；
- 将 PC 的 IP 地址设置为 `192.168.88.2/24`；
- 连接设备；
- 选择供电方案，详情请参阅[供电](./hardware/ftc21/#powering)部分；
- 在网页浏览器中打开 `http://192.168.88.1` 开始配置。用户名为“**admin**”，默认无密码；
- 从 https://mikrotik.com/download 下载最新的 SwOS Lite 软件版本；
- 在网页浏览器的“**Upgrade**”选项卡中上传文件，升级后设备会重启；
- 设置密码以保护设备；
- 如有需要，可将设备安装在立杆或墙壁上；
- 包装内包含带膨胀管的螺丝。

## 安装 {#mounting}

该设备可通过多种方式安装：使用包装内随附的专用 MikroTik 支架安装在墙壁、立杆或桅杆上。可使用扎带或钢制卡箍（不包含）将设备固定到立杆上。
为防止底盖打开，请使用随附的 M4x14 PH2 安全螺丝。
该设备的防护等级为 IP55。
在户外安装时，确保所有电缆开口朝下。使用 Cat5/6 电缆，并正确连接机壳接地。

### 安装到桅杆或立柱上 {#mounting-on-the-mast-or-pole}

![FTC11XG pole mounting: bracket attached to the pole, then the device slid onto it](/img/7afd9fd126921277.webp)

![FTC11XG pole mounting: sliding the device down onto the bracket and locking it](/img/c03d711243e6af24.webp)

- 使用钢制软管卡箍（未随附）将随附的支架固定到立柱或桅杆上，将卡箍穿过支架孔；
- 将设备安装到先前安装好的支架上并调整对齐；
- 拧下底部盖板的螺钉并打开盖板；
- 将线缆穿过开口，并连接到相应的端口；
- 合上底部盖板并用螺钉固定。

建议用扎带将以太网线缆固定在立柱上，位置距离设备约 30 cm。

### 将设备安装到墙上 {#mounting-unit-on-the-wall}

![FTC11XG wall mounting: bracket fixed with screws, then the device slid onto it](/img/4f09b6f647fb94b7.webp)

![FTC11XG pole mounting: sliding the device down onto the bracket and locking it](/img/c03d711243e6af24.webp)

- 将支架放置在计划安装设备的位置，标记钻孔位置以及（如有需要）电缆穿孔位置。根据设备的最终安装位置进行对齐；
- 钻孔；
- 根据墙体结构和材质，如有需要，插入随附的膨胀管；
- 用螺钉将随附支架固定在墙壁或天花板上；
- 将设备安装到先前安装的支架上并对齐；
- 拧下底部盖板螺钉并打开盖板；
- 将线缆穿过开口并连接到相应端口；
- 合上底部盖板并用螺钉固定。

不要将设备安装在过低的地面位置，否则将无法安装和合上底部锁扣。

## 底部盖板 {#bottom-lid}

- 底部盖板通过螺钉固定到位；
- 使用 Philips PH2 螺丝刀将其拧下。

![Bottom of the device with the lid screw, tightening torque 0.3 N-m](/img/c9afeb19792a63b5.webp)

沿远离设备的方向拉动盖子将其取下。

![Device lid sliding off with arrows showing the direction](/img/16159d1c69366aa4.webp)

- Reassemble.

![Reassembled device with arrows showing the lid position](/img/aa8ae0a3e8783c19.webp)

## 供电 {#powering}

设备可通过电源插孔或以太网端口供电：

- 直流输入电源插孔（外径 5.5 mm、内径 2 mm，母头，中心插针为正极）接受 24-57 V DC；
- Ethernet1 端口支持 802.3af/at PoE 供电。

无附加设备时，最大功耗为 3 W；最大负载下可达 4 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 **PoE + DATA** 端口；
- 将本地网络（LAN）的以太网线连接到 PoE 适配器；
- 将电源线连接到适配器，然后将电源线插入电源插座。

产品应正确接地。

## 配置 {#configuration}

The uplink is a configurable parameter and can be set to any port. The remaining ports become isolated. By default, Ether1 is the uplink, and the Ether2 and SFP ports are isolated.

![FTC21 block diagram: Eth1 uplink with PoE in, isolated Eth2 and SFP, Marvell 88E6341 switch chip, DC jack](/img/52ef33206b5911b7.webp)

Configure the device through the SwOS Lite web interface at `http://192.168.88.1`. The username is "**admin**" and there is no password by default.

RouterOS is not supported on this device.

## Extension slots and ports

- Two 10/100/1000 Ethernet ports, supporting automatic cross/straight cable correction (Auto MDI/X). Either straight or crossover cable can be used for connecting to other network devices;
- One 1G/2.5G SFP port.

## Reset button and backup firmware

The FTC21 has a built-in backup SwOS Lite firmware that can be loaded in case the standard firmware breaks or an upgrade fails:

- Holding the reset button for a few seconds while the device is powered and booting resets the configuration and loads the backup firmware. The reset button is located under the bottom lid;
- After loading the backup firmware, connect to `192.168.88.1` (or an address leased from a DHCP server) in a web browser and install the new SwOS Lite firmware.

## LED indicators

This device features LED indicators, including the PWR LED (Power), ETH1 activity (green), PoE-in (orange), ETH2 activity (green), and SFP activity LEDs.

## Accessories

The package includes the following accessories:

- K-81 fastening set;
- Gigabit PoE injector;
- 48 V 0.95 A power adapter.

## Specifications

| Parameter | Value |
| --- | --- |
| **Product code** | FTC21 |
| **Switch chip model** | 88E6341 |
| **Operating system** | SwOS Lite |
| **10/100/1000 Ethernet ports** | 2 |
| **SFP ports** | 1 (2.5G supported) |
| **Number of DC inputs** | 2 (DC jack, PoE-in) |
| **DC jack input voltage** | 24-57 V |
| **PoE-in** | 802.3af/at |
| **PoE-in input voltage** | 24-57 V |
| **Max power consumption** | 4 W |
| **Max power consumption without attachments** | 3 W |
| **Cooling type** | Passive |
| **Operating temperature** | -40 °C to +70 °C |
| **MTBF** | Approximately 100,000 hours at 25 °C |
| **Certification** | CE, EAC, ROHS |
| **IP rating** | IP55 |

For more information about this product, specification and pictures please visit our web page: https://mikrotik.com/product/ftc21

## Operating system support

The device runs SwOS Lite. The factory-installed version is listed in the SwOS Lite web interface. Other operating systems are not supported.

## Safety notice

To avoid pollution of the environment, please separate the device from household waste and dispose of it in a safe manner, such as in designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.
