---
title: "RBFTC11"
slug: /rbftc11
source: https://manual.mikrotik.com/hardware/rbftc11
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T14:36:35.545Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/rbftc11-ad396a5d1d70477c9ab34c45be74f70b.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![RBFTC11](/img/2b4b0c1f26c90370.jpg)

## [RBFTC11](https://mikrotik.com/product/RBFTC11)

一款简单的光纤转铜缆转换器。与市场上许多其他介质转换器不同，它配有带锁定螺钉的户外防水外壳，其安装支架可从外壳内部用螺钉固定并锁定。它支持 12-57 V PoE 和 802.3af/at（使用非屏蔽交叉线缆），并且仅适用于千兆 SFP 连接。完整规格和宣传册请参阅 [RBFTC11 产品页面](https://mikrotik.com/product/RBFTC11)。

## 安全警告 {#safety-warnings}

- 在操作任何 MikroTik 设备之前，请了解电气电路相关的危险，并熟悉预防事故的常规做法。安装人员应熟悉网络结构、术语和概念。
- 仅使用制造商批准的附件，这些附件可在本产品的原包装中找到。
- 本设备应由经过培训的合格人员按照本安装说明进行安装。安装人员负责确保设备安装符合当地和国家的电气规范。请勿尝试拆卸、维修或改装设备。
- 本产品设计用于户外安装在立杆上。开始安装前，请仔细阅读安装说明。未使用正确的硬件和配置或未遵循正确的步骤，可能导致人身危险和系统损坏。
- 我们无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 如果设备发生故障，请断开其电源。最快的方法是拔下电源适配器与电源插座的连接。
- 本产品为 A 类产品。在居住环境中，本产品可能产生无线电干扰，此时用户可能需要采取适当的措施。

## 快速入门 {#quickstart}

- 打开光纤和以太网端口盖板；
- 使用以太网线将设备连接到 PoE 注入器的 data+power 端；
- 将 PoE 注入器的 data 端连接到计算机；
- 将电源适配器连接到 PoE 注入器；
- 设备没有操作系统，也没有配置接口。只要两个链路均已接通，它就会在 SFP 端口和以太网端口之间转发流量。

## 安装 {#mounting}

该设备有多种安装方式：可安装在墙面、天花板或立柱上，也可放置于包装内附带的 MikroTik 专用支架中。包装内含有钻孔模板及说明，用于辅助以太网线缆的安装以及固定到天花板或墙面。包装内还包含一块用于放置在吊顶天花板另一侧的钢制支架、两颗螺钉和墙面锚栓。可使用扎带或钢制卡箍将设备固定到立柱上。
为防止底盖被打开，请使用不同的螺钉。包装内附带一颗 Torx T20 安全螺钉，供选择性使用。配合附带的 L 形扳手将其固定到底盖。更换螺钉的详细说明见包装内。
该设备的防护等级为 IP54。
在户外安装时，确保所有线缆开孔朝下。使用 PoE 注入器并正确接地。使用 Cat5/6 线缆。
使用和安装该设备时，请注意最大允许暴露（MPE）安全距离：辐射体与人体之间至少保持 35 cm。

### 安装到桅杆或立柱上 {#mounting-on-the-mast-or-pole}

![RBFTC11 pole mounting diagram with numbered steps 1 to 6 for bracket, clamps and lid](/img/b21639053eb61552.webp)

**建议使用电工胶带增加材料之间的摩擦力。**

- 将塑料扎带安装到钢制支架上，使其穿过孔洞；
- 将支架安装到设备上；
- 用螺钉将其固定；
- 将设备安装到立杆或桅杆上并调整对齐；
- 将以太网线缆穿过开口并连接到以太网端口；
- 合上底部卡扣并用螺钉固定。

建议用扎带将以太网线缆固定在立柱上，位置距离设备约 30 cm。

![wAP 60G wall mounting diagram with numbered steps 1 to 8 for bracket, screws, cable and lid](/img/42ebcb18fdb0e686.webp)

### 将设备安装到墙上 {#mounting-unit-on-the-wall}

- 使用随附的模板标出钻孔位置，如有需要，同时标出以太网线缆的位置。根据最终安装位置对齐模板；
- 视墙体结构和材质，如有需要，插入膨胀胶塞；
- 将随附的钢制支架放置在墙面上；
- 使用螺钉将其固定到位；
- 将以太网线缆穿过开口并连接到以太网端口；
- 将设备安装到钢制支架上；
- 用螺钉将其固定到位；
- 合上底部锁扣。

不要将设备安装在过低的地面位置，否则将无法安装和合上底部锁扣。

### 安装到天花板上 {#mounting-on-the-ceiling}

![wAP 60G ceiling mounting diagram with numbered steps for the bracket and screws](/img/35cd19164cabfd89.webp)

包装中附带一个专用支架，用于安装到吊顶上。该支架由两部分组成，分别固定在吊顶板的两侧。

- 使用模板标记孔位；
- 将两个安装支架放在标记位置；
- 用螺丝将它们固定在一起。

按照与壁挂安装相同的方式继续组装：

- 将以太网线缆穿过开口，并连接到以太网端口；
- 将设备安装到钢制支架上；
- 用螺钉将其固定到位；
- 合上底部卡扣。

## 底部盖板 {#bottom-lid}

- 底盖由防脱螺钉固定到位；
- 使用 Philips PH2 螺丝刀拧松该螺钉，但不要将螺钉完全拆下。

![Bottom lid of the device with the retaining screw](/img/b67c9df3c35b1165.webp)

- 朝背离设备的方向拉动盖板，将其取下。

![Device with its lid open showing the SFP cage and Ethernet port](/img/d0e7ef380e30a578.webp)

- Reassemble.

## 供电 {#powering}

设备可通过电源插孔或以太网端口供电：

- 直连电源插孔（外径 5.5 mm、内径 2 mm，母头，正极插针）接受 12-57 V DC；
- 以太网端口接受 802.3af/at PoE。

最大负载下的功耗可达 3 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 **PoE + DATA** 端口；
- 将本地网络（LAN）的以太网线连接到 PoE 适配器；
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 扩展槽和端口 {#extension-slots-and-ports}

- 1 个 10/100/1000 Ethernet 端口，支持自动交叉/直通线缆校正（Auto MDI/X）。连接其他网络设备时，可使用直通线或交叉线；
- 1 个 1G SFP 端口。

## 操作系统支持 {#operating-system-support}

RBFTC11 是一款简洁的光纤转铜缆转换器，采用带锁定螺钉的户外防水外壳。它仅兼容千兆 SFP 连接，且没有自己的操作系统。

## LED indicators

该设备配有 LED 指示灯，包括 PWR LED（电源）、ETH 活动指示灯和 SFP 活动指示灯。

## 配件 {#accessories}

包装内包含以下配件：

- 24 V 0.2 A 电源适配器；
- K35 screw kit；
- 千兆 PoE injector；
- wAP 吸顶安装支架。

## 规格 {#specifications}

| Parameter | Value |
| --- | --- |
| **Product code** | RBFTC11 |
| **Switch chip model** | QCA8334-AL3C |
| **Input voltage** | 12-57 V |
| **PoE-in** | 802.3af/at |
| **Storage** | 1 KB, Flash |
| **10/100/1000 Ethernet ports** | 1 |
| **SFP ports** | 1 (Gigabit only) |
| **Max power consumption** | 3 W |
| **Cooling type** | Passive |
| **MTBF** | Approximately 100,000 hours at 25 °C |
| **Certification** | CE, EAC, ROHS |
| **IP rating** | IP54 |

有关本产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/RBFTC11

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。
