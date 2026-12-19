---
title: "GPeR"
slug: /gper
source: https://manual.mikrotik.com/hardware/gper
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T14:36:35.545Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/gper-65963f0b650b7c470090a801ba100088.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![GPeR](/img/e8f113e9ffa4a9cf.jpg)

## [GPeR](https://mikrotik.com/product/gper)

千兆无源以太网中继器。它可将以太网线缆延长一个额外跳段（连接普通网络设备时小于 100-150 m，连接另一台 GPeR 设备时最远可达 210 m），总长度最远可达 1,500 m。完整规格和宣传册请参阅 [GPeR 产品页面](https://mikrotik.com/product/gper)。

## 安全警告 {#safety-warnings}

- 在操作任何 MikroTik 设备之前，请了解电路相关的危险，并熟悉预防事故的标准做法。安装人员应熟悉网络结构、术语和概念。
- 本产品的最终处置应遵循所有国家法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计用于室内安装。请将本产品远离水、火、潮湿或高温环境。
- 仅使用制造商批准且包含在本产品原包装中的电源和附件。
- 将系统连接到电源之前，请阅读安装说明。
- 无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备故障时，请断开其电源。最快的方法是从电源插座中拔出电源插头。
- 客户有责任遵守当地国家法规。所有 MikroTik 设备必须由专业人员安装。

## 快速入门 {#quickstart}

- 将带电的网络线缆连接到 PoE-in 以太网端口，并通过 PoE-out 进行扩展；
- 将线缆连接到下一台 GPeR 设备或其他设备；
- 检查线路末端设备的 PoE 兼容性，如不需要 PoE-out，可使用跳线手动禁用，请参阅 [Jumper usage](./hardware/gper/#jumper-usage)。

## 供电 {#powering}

设备需要通过以太网端口供电：

- 以太网端口支持被动 PoE 或 802.3af/at 24-57 V DC。

最大负载下的功耗可达 2 W。

GPeR 与电源或路由器之间的 Cat6 以太网线缆最大允许长度为 100 m（使用高质量线缆时可达 150 m）。两台 GPeR 设备之间的 Cat6 线缆最大允许距离为 210 m，具体取决于线缆质量。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 **PoE + DATA** 端口；
- 将本地网络（LAN）的以太网线连接到 PoE 适配器；
- 将电源线连接到适配器，然后将电源线插入电源插座。

### 跳线使用 {#jumper-usage}

如果目标设备不支持 PoE 供电，可以手动移除“**PoE out**”一侧的两个跳线，以禁用电力直通。仅当“PoE in”由无源 PoE 电源供电时，此方法才有效，因为 802.3af/at 交换机无法为 GPeR 本身供电。

![GPeR with the jumpers removed from the PoE out side, horizontal jumper placement marked by an asterisk](/img/40a38cccc4464fb0.webp)

重新安装跳线时，请注意图中所示的水平放置方式。当四个跳线全部连接时，GPeR 可在两个方向上工作。

## 安装 {#mounting}

该设备专为室内使用而设计，其防护等级为 IPX0。可使用设备安装支架上提供的螺孔将设备固定到墙壁上。

在室外安装设备时，请使用 [GPeR IP67 Case](https://mikrotik.com/product/gper_ip67_case)。

![GPeR with the wall bracket, screw and dowel](/img/b5d6e1d2bbe79b6f.webp)

使用 Cat5/6 网线。

*本设备的安装和配置应由具备资质的人员完成。*

## 扩展槽和端口 {#extension-slots-and-ports}

两个千兆以太网端口。

## LED status

设备上有两个 LED，用于指示每个已连接以太网端口的活动状态。

## 配件 {#accessories}

The package includes the following accessories:

- 带螺钉和膨胀管的安装支架。

## 规格 {#specifications}

| Parameter | Value |
| --- | --- |
| **Product code** | GPeR |
| **10/100/1000 Ethernet ports** | 2 |
| **PoE-in** | 802.3af/at |
| **PoE-in input voltage** | 24-57 V |
| **PoE-out** | 802.3af/at |
| **Low voltage PoE-out current limit** | 2 A |
| **High voltage PoE-out current limit** | 0.7 A |
| **Operating temperature** | -40 °C to +70 °C |
| **IP rating** | IPX0, with the optional GPeR IP67 Case IP68 |

尺寸单位为毫米。

![GPeR dimensions in millimeters, side and top views with PoE in and PoE out](/img/8cd493f0b55ddbba.webp)

IP68 外壳可单独购买：https://mikrotik.com/product/gper_ip67_case

![GPeR IP67 case dimensions in millimeters, 178.5 long](/img/5bef20a42d5210de.webp)

有关本产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/gper

## MikroTik 移动应用 {#mikrotik-mobile-app}

![MikroTik mobile app icon](/img/8d294e5cd375c591.webp)

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

使用 MikroTik 智能手机应用，可通过 GPeR 在现场配置路由器，也可为 MikroTik 家庭接入点应用最基本的初始设置。扫描二维码并选择所需操作系统。

## Federal Communication Commission Interference Statement

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境提供合理的有害干扰防护。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备会产生、使用并可能辐射射频能量，如果未按说明安装和使用，可能对无线电通信造成有害干扰。但是，并不保证特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭再打开设备来确定），建议用户尝试通过以下措施之一来消除干扰：

- 调整接收天线的方向或位置。
- 增大设备与接收器之间的距离。
- 将设备连接到与接收器所连接电路不同的插座上。
- 咨询经销商或有经验的无线电/电视技术人员以寻求帮助。

FCC 警告：任何未经合规责任方明确批准的更改或修改，都可能导致用户无权操作本设备。
本设备符合 FCC 规则第 15 部分的规定。其运行须满足以下两个条件：（1）本设备不得造成有害干扰；（2）本设备必须接受收到的任何干扰，包括可能导致意外操作的干扰。
注意：本设备已使用连接外设的屏蔽线缆进行测试。为确保合规，必须使用屏蔽线缆连接本设备。

## Innovation, Science and Economic Development Canada

本设备符合加拿大工业部免许可 RSS 标准。其运行须满足以下两个条件：（1）本设备不得造成干扰；（2）本设备必须接受任何干扰，包括可能导致本设备工作异常的干扰。
本设备符合加拿大工业部适用于免许可无线电设备的 CNR 标准。其运行须满足以下两个条件：（1）本设备不得产生干扰；（2）本设备用户必须接受其所受到的任何无线电干扰，即使该干扰可能影响本设备的正常运行。

本 B 类数字设备符合加拿大 ICES-003 标准。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

## UKCA marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу.

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

本设备的运行须满足以下两个条件：

- 本设备或装置可能不会造成有害干扰，并且。
- 本设备必须接受任何干扰，包括可能导致其非预期运行的干扰。

制造商：MikroTikls SIA, Unijas iela 2, Riga, LV-1039, Latvia.

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## CE Declaration of Conformity

制造商：MikroTikls SIA，Unijas iela 2，Riga，Latvia，LV1039。

欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products
