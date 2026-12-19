---
title: "APA-1"
slug: /apa-1
source: https://manual.mikrotik.com/hardware/apa-1
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T14:36:35.545Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/apa-1-46b4045123399ec6545e14f1fd6ce9a0.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![APA-1](/img/d8c6ffdcc1e351be.jpg)

## [APA-1](https://mikrotik.com/product/apa_1)

APA-1 是一款汽车电源适配器，具备过压保护及其他安全功能，可保护您的 LtAP 和其他设备免受恶劣车载环境的影响。有关完整规格和产品手册，请参阅 [APA-1 产品页面](https://mikrotik.com/product/apa_1)。

## 安全警告 {#safety-warnings}

- 在处理任何 MikroTik 设备之前，应了解电路相关的危险，并熟悉防止事故的标准做法。安装人员应熟悉网络结构、术语和概念。
- 本设备须由经过培训的合格人员按照本安装说明进行安装。安装人员负责确保设备安装符合当地和国家的电气规范。请勿尝试拆卸、维修或改装设备。
- 无法保证因不当使用本设备而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 设备发生故障时，请断开电源。

## 供电 {#powering}

设备通过 3 针端子 DC 输入供电：

- 最小输入电压 12 V；
- 最大输入电压 48 V；
- 带附件时最大功耗 100 W。

## 安装 {#installation}

输入和输出连接方案：

- GND — 直流负极端子；
- IN — 直流正极端子；
- EN — 使能降压转换器。高电平（9-60 V DC）将其开启，低电平（0-1.2 V DC）将其关闭。可将其连接至车辆点火装置以使能转换器。跳线默认使能降压转换器。

![APA-1 block diagram with input, protection, filter, DC/DC converter and 5 V, 12 V, 24 V, pass and out outputs](/img/9f6d9f00f651daba.webp)

- PASS — 直通模式，即保护电路之后的输入电压。EN 输入不影响 PASS 输出。可同时使用 OUT 和 PASS 输出，但 3 A 输入保险丝会限制电流，因此输出功率预算取决于输入电压水平。

电压选择跳线方案：

![APA-1 voltage selection jumper positions for 5 V, 12 V and 24 V](/img/bd28cf5cd22c2c38.webp)

根据需要设置的电压，按图示放置跳线。

## 安装 {#mounting}

- 使用随附的钢制支架将设备固定到墙上，然后将设备固定在支架中；
- 尺寸：86 × 16 × 31 mm；
- 工作温度：-40 °C 至 +85 °C。

![APA-1 with wall bracket, screw and dowel](/img/a6722750b90f425f.webp)

## 配件 {#accessories}

该包装包含：

- 紧固件套装。

## 规格 {#specifications}

| Parameter | Value |
| --- | --- |
| **Product code** | APA-1 |
| **Number of DC inputs** | 1 (3-pin terminal) |
| **Minimum input voltage** | 12 V |
| **Maximum input voltage** | 48 V |
| **Max power consumption** | 100 W, with attachment |
| **Cooling type** | Passive |
| **Dimensions** | 86 × 16 × 31 mm |
| **Operating temperature** | -40 °C to +85 °C |
| **Certification** | CE, E-MARK, EAC, ROHS |
| **IP rating** | IP20 |

有关本产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/apa_1

## 产品上的符号 {#symbols-on-the-product}

![APA-1 top view with input 12-48 VDC label, CE mark and symbols](/img/34b0a3ea7ac8712d.webp)

产品上可能显示以下符号：

- 表面可能发热。
- CE 标志。
- 请勿将电子设备作为未分类的城市垃圾丢弃。请使用专门的回收设施，或联系购买本设备的供应商。

![WEEE crossed-out wheeled bin symbol](/img/b8ac70bab39acb56.webp)

## Federal Communication Commission Interference Statement

本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境提供合理保护，防止有害干扰。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备产生、使用并可辐射射频能量，如未按说明书安装和使用，可能对无线电通信造成有害干扰。在居住区使用本设备很可能造成有害干扰，在此情况下，用户需自行承担费用纠正干扰。

**FCC 警告：** 任何未经合规责任方明确批准的变更或修改，均可能导致用户无权操作本设备。

本设备符合 FCC 规则 Part 15 的规定。操作须满足以下两个条件：（1）本设备不得造成有害干扰；（2）本设备必须接受任何接收到的干扰，包括可能导致非预期操作的干扰。本设备及其天线不得与其他任何天线或发射器共址或联合运行。

## Innovation, Science and Economic Development Canada

本设备符合 Industry Canada 免许可 RSS 标准。操作须满足以下两个条件：（1）本设备不得造成干扰；（2）本设备必须接受任何干扰，包括可能导致本设备非预期操作的干扰。

本设备符合加拿大工业部适用于免许可无线电设备的 CNR。本设备的使用须满足以下两个条件：（1）本设备不得产生干扰，且（2）本设备用户必须接受所受到的任何无线电干扰，即使该干扰可能影响其正常运行。

本 A 类数字设备符合加拿大 ICES-003。

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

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

![CE mark](/img/6296cd0d81e0e5d3.webp)

制造商：MikroTikls SIA，Unijas iela 2，Riga，Latvia，LV1039。

欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products
