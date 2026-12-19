---
title: "GPEN11"
slug: /gpen11
source: https://manual.mikrotik.com/hardware/gpen11
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T14:36:35.545Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/gpen11-383c2ea3bcb6c39f09559ea70f36a9ac.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![GPEN11](/img/e2ab6f94abe17c70.jpg)

## [GPEN11](https://mikrotik.com/product/gpen11)

一款可安装在墙上的电源注入器，用于通过 PoE 供电为上行链路设备供电。GPEN11 是 GPEN（Gigabit Passive Ethernet Network）概念的一部分，该概念旨在以成本更低、部署更简便的以太网方案替代 GPON 安装。其正面还设有专门用于粘贴 ISP 标签的区域。完整规格和宣传册请参阅 [GPEN11 产品页面](https://mikrotik.com/product/gpen11)。

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，应了解电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵守所有国家法律法规。
- 设备的安装必须符合当地和国家电气规范。
- 本产品设计用于室内安装。请将本产品远离水、火、潮湿或高温环境。
- 仅使用制造商认可的电源和配件，它们可在本产品的原包装中找到。
- 将系统连接到电源前，请阅读安装说明。
- 无法保证设备使用不当不会导致事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请将其断电。最快的方法是从电源插座中拔出电源插头。
- 客户有责任遵守当地国家法规。所有 MikroTik 设备必须由专业人员安装。

## 快速入门 {#quickstart}

- 用 PH2 螺丝刀卸下盖板螺丝并取下盖板；
- 钻孔，必要时插入膨胀管，然后用螺丝将设备固定到墙上；
- 插入连接到待供电设备的以太网线缆；
- 插入 GPEN11 的电源；
- 重新装回盖板，用螺丝固定，并用贴纸遮盖螺丝位置；
- 该设备没有操作系统，也没有配置界面。链路连通后，设备即传输电源和数据。

## 供电 {#powering}

设备可通过直接输入电源插孔（外径 5.5 mm、内径 2 mm，母头，中心正极插头）接受 12-57 V DC 供电。

## 电源输出 {#power-output}

设备支持通过位于盖板下方的 Ethernet 端口提供 PoE-out。可为支持通过 Ethernet 被动供电的 MikroTik 设备供电。

Ether2 提供被动 PoE，低压限流为 2 A，最大总输出为 2 A。

## 安装 {#mounting}

**Step 1:**

- 使用 PH2 螺丝刀卸下盖板螺丝；
- 取下盖板以露出安装孔位。

**Step 2:**

- 使用钻头钻孔；
- 如有需要，插入膨胀管；
- 将设备贴靠墙面并使用螺丝固定。

步骤 1。步骤 2。

![GPEN11 mounting steps 1 and 2 with numbered callouts for screws and wall holes](/img/64ade5d4c5537024.webp)

**Step 3:**

- 插入连接至待供电设备的以太网线缆；
- 插入 GPEN11 的电源；
- 引出的以太网线缆可沿位置 A 或 B 穿出，以便走线进入墙内。

**Step 4:**

- 重新装回盖板；
- 用螺钉固定盖板；
- 使用贴纸遮盖螺钉位置。

步骤 3。步骤 4。

![GPEN11 mounting steps 3 and 4 with numbered callouts for cable connection and cover](/img/e29f374574a869a7.webp)

壁挂安装时，确保线缆入口朝下。
该设备的 IP 等级为 IPX0。使用 Cat6 屏蔽网线。

## 扩展槽和端口 {#extension-slots-and-ports}

- 两个 10/100/1000 以太网端口；
- 一个支持 PoE-out 的 1G 以太网端口。

## 配件 {#accessories}

包装内包含以下配件：

- K-62 螺丝套件。

## 规格 {#specifications}

| Parameter | Value |
| --- | --- |
| **Product code** | GPEN11 |
| **Number of DC inputs** | 1 (DC jack) |
| **DC jack input voltage** | 12-57 V |
| **PoE-out ports** | Ether2 |
| **PoE out** | Passive PoE |
| **Low voltage PoE-out current limit** | 2 A |
| **Max total out** | 2 A |
| **10/100/1000 Ethernet ports** | 2 |
| **1G Ethernet ports with PoE-out** | 1 |
| **Cooling type** | Passive |
| **Operating temperature** | -40 °C to +70 °C |
| **MTBF** | Approximately 100,000 hours at 25 °C |
| **Certification** | CE, EAC, ROHS |
| **IP rating** | IPX0 |

有关本产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/gpen11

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

制造商：MikroTikls SIA，Unijas 2，Riga，LV-1039，Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## CE Declaration of Conformity

![CE mark](/img/11c193d259139a77.webp)

制造商：MikroTikls SIA，Unijas iela 2，Riga，Latvia，LV1039。

欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products
