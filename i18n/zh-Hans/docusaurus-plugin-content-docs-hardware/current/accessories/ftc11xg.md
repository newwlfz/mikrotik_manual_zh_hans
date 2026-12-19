---
title: "FTC11XG"
slug: /ftc11xg
source: https://manual.mikrotik.com/hardware/ftc11xg
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T14:08:08.082Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/ftc11xg-de8584eb880ce167de60c83b18469725.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![FTC11XG](/img/c14ce22ab7e7427e.jpg)

## [FTC11XG](https://mikrotik.com/product/ftc11xg)

一款防护等级达 IP55 的防风雨型光电转换器，可将 10 Gigabit SFP+ 光纤连接转换为 RJ45 10 Gigabit 以太网。它运行完整版本的 SwOS Lite，并拥有独立的交换芯片。请参阅 [FTC11XG 产品页面](https://mikrotik.com/product/ftc11xg) 以获取完整规格和宣传册。

## 安全警告 {#safety-warnings}

- 在对任何 MikroTik 设备进行操作之前，请了解与电路相关的危险，并熟悉预防事故的标准做法。安装人员应熟悉网络结构、术语和概念。
- 仅使用制造商认可的配件，这些配件可在本产品的原包装中找到。
- 本设备应由经过培训且合格的人员按照本安装说明进行安装。安装人员负责确保设备安装符合当地和国家的电气规范。请勿尝试拆解、维修或改装设备。
- 本产品适用于室内或室外立杆安装。开始安装前请仔细阅读安装说明。未使用正确的硬件和配置，或未遵循正确的操作程序，可能导致人员危险并损坏系统。
- 我们强烈建议仅在室内使用场景下使用 AC/DC 电源。
- 插座应安装在设备附近，且应便于插拔。
- 我们无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 如果设备发生故障，请断开其电源。最快的方法是拔下电源插头，将其从电源插座中拔离。

## 快速入门 {#quickstart}

- 使用螺丝刀拧下中央螺丝并取下塑料盖；
- 盖子下方有以太网和 SFP 输出端口；
- 将 PC 的 IP 设置为 `192.168.88.2/24`；
- 连接设备；
- 选择合适的供电方案，参见[供电](./hardware/ftc11xg/#powering)部分；
- 在网页浏览器中打开 `http://192.168.88.1` 开始配置。用户名为“**admin**”，默认无密码；
- 从 https://mikrotik.com/download 下载最新版本的 SwOS Lite 软件；
- 在网页浏览器的“**Upgrade**”选项卡中上传该文件，升级后设备将重启；
- 设置密码以保护设备；
- 如有需要，可将设备安装在墙壁上；
- 包装中附有带膨胀管的螺丝。

## 安装 {#mounting}

设备可通过多种方式安装：使用包装中附带的专用 MikroTik 支架，可安装在墙壁、立杆或桅杆上。可使用扎带或钢制卡箍（不包含）将设备固定到立杆上。
为防止底盖打开，请使用附带的 M4x14 PH2 安全螺丝。
本设备的 IP 防护等级为 IP55。
在户外安装时，确保所有电缆开口朝下。使用 Cat5/6 电缆并正确连接机壳接地。

### 安装在桅杆或立柱上 {#mounting-on-the-mast-or-pole}

![FTC11XG pole mounting: bracket attached to the pole, then the device slid onto it](/img/7afd9fd126921277.webp)

![FTC11XG pole mounting: sliding the device down onto the bracket and locking it](/img/c03d711243e6af24.webp)

- 使用钢制软管卡箍（不包含）固定随附的支架，将其穿过孔洞；
- 将设备安装到先前安装的支架上并对齐；
- 拧下底部盖板螺钉并打开盖板；
- 将线缆穿过开口并连接到相应的端口；
- 合上底部盖板并用螺钉固定。

建议使用扎带将 Ethernet 线缆固定在立柱上，距离设备约 30 cm。

### 将设备安装在墙面上 {#mounting-unit-on-the-wall}

![FTC11XG wall mounting: bracket fixed with screws, then the device slid onto it](/img/4f09b6f647fb94b7.webp)

![FTC11XG pole mounting: sliding the device down onto the bracket and locking it](/img/c03d711243e6af24.webp)

- 将支架放在计划安装设备的位置，标出钻孔位置；如有需要，同时标出线缆孔位置。根据设备最终的安装位置进行对齐；
- 钻孔；
- 根据墙体结构和材质，如有需要，插入随附的膨胀管；
- 用螺钉将随附的支架固定到墙壁或天花板上；
- 将设备安装到先前安装好的支架上并进行对齐；
- 拧下底部盖板的螺钉并打开盖板；
- 将线缆穿过开口，并连接到相应的端口；
- 合上底部盖板并用螺钉固定。

请勿将设备安装在低矮的地面位置，否则将无法安装并合上底部锁扣。

## 底部盖板 {#bottom-lid}

- 底部盖板通过螺钉固定到位；
- 使用 Philips PH2 螺丝刀将其拧下。

![Bottom of the device with the lid screw, tightening torque 0.3 N-m](/img/c9afeb19792a63b5.webp)

朝远离设备的方向拉动盖子以将其取下。

![Device lid sliding off with arrows showing the direction](/img/16159d1c69366aa4.webp)

- Reassemble.

![Reassembled device with arrows showing the lid position](/img/aa8ae0a3e8783c19.webp)

## 供电 {#powering}

设备可通过电源插孔或以太网端口供电：

- 直接输入电源插孔（外径 5.5 mm、内径 2 mm，母头，中心正极插头）支持 18-57 V DC；
- Ethernet1 端口支持 802.3 bt PoE。

无外接设备时最大功耗为 9 W，最大负载下可达 10 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 **PoE + DATA** 端口；
- 将本地网络（LAN）的以太网线连接到 PoE 适配器；
- 将电源线连接到适配器，然后将电源线插入电源插座。

产品应正确接地。

## 配置 {#configuration}

通过 `http://192.168.88.1` 上的 SwOS Lite Web 界面配置设备。用户名为“**admin**”，默认没有密码。如果管理地址不可用，请将 PC 直接连接到设备，并将 PC 地址设置在 `192.168.88.0/24` 范围内。

此设备不支持 RouterOS。

## 扩展槽和端口 {#extension-slots-and-ports}

- 一个 10/100/1000 以太网端口，支持自动交叉/直通线缆校正（Auto MDI/X）。可使用直通线或交叉线连接其他网络设备；
- 一个 1G/2.5G/5G/10G 以太网端口；
- 一个 10G SFP+ 端口。

## 复位按钮和备份固件 {#reset-button-and-backup-firmware}

FTC11XG 内置备份 SwOS 固件，当标准固件损坏或升级失败时即可加载：

- 设备通电并启动时，按住复位按钮几秒钟将重置配置并加载备份固件。复位按钮位于底盖下方；
- 加载备份固件后，在网页浏览器中连接到 `192.168.88.1`（或从 DHCP Server 租用的地址）并安装新的 SwOS Lite 固件。

## LED indicators

该设备配有 LED 指示灯，包括 PWR LED（电源）、ETH 活动指示灯和 SFP 活动指示灯。

## 配件 {#accessories}

The package includes the following accessories:

- K-81 紧固件套装；
- 48 V 0.95 A 电源适配器；
- 千兆 PoE 供电器。

## 规格 {#specifications}

| Parameter | Value |
| --- | --- |
| **Product code** | FTC11XG |
| **Switch chip model** | 88E6193 |
| **Operating system** | SwOS Lite |
| **CPU temperature monitor** | Yes |
| **Storage** | 64 KB, Flash |
| **10/100/1000 Ethernet ports** | 1 |
| **1G/2.5G/5G/10G Ethernet ports** | 1 |
| **SFP+ ports** | 1 |
| **Number of DC inputs** | 2 (DC jack, PoE-in) |
| **DC jack input voltage** | 18-57 V |
| **PoE-in** | 802.3 bt |
| **PoE-in input voltage** | 43-57 V |
| **Max power consumption** | 10 W |
| **Max power consumption without attachments** | 9 W |
| **Cooling type** | Passive |
| **Operating temperature** | -40 °C to +70 °C |
| **MTBF** | Approximately 200,000 hours at 25 °C |
| **Certification** | CE, EAC, ROHS |
| **IP rating** | IP55 |

有关本产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/ftc11xg

## 操作系统支持 {#operating-system-support}

该设备运行 SwOS Lite。出厂安装的版本列于 SwOS Lite Web 界面中。不支持其他操作系统。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。
