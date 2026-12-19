---
title: "MTP250 系列"
slug: /mtp250-series
source: https://manual.mikrotik.com/hardware/mtp250-series
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T14:36:35.545Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "MTP250 系列"
---

本指南可下载为 <a href="/assets/files/mtp250-series-4ca4134f44535a47cb68803a93922e88.pdf" target="_blank" rel="noopener">PDF 文件</a>。

:::info[本文涵盖]

- **[MTP250-53V47-OD](https://mikrotik.com/product/mtp250_53v47_od)**
- **[MTP250-26V94-OD](https://mikrotik.com/product/mtp250_26v94_od)**
:::

![MTP250 series](/img/2b4511965afb07cb.jpg)

MikroTik netPower 产品系列的户外 250 W AC/DC 电源，适用于需要更高功率的户外交换机和接入点。两款型号均采用防风雨 IP67 外壳，可安装在杆上或墙上。

## 安全警告 {#safety-warnings}

- 在处理任何 MikroTik 设备之前，请了解电路相关的危险，并熟悉防止事故的标准做法。安装人员应熟悉网络结构、术语和概念。
- 本设备应由经过培训的合格人员按照这些安装说明进行安装。安装人员负责确保设备的安装符合当地和国家的电气规范。切勿尝试拆卸、维修或改装设备。
- 我们无法保证不会因不当使用设备而发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 如果设备发生故障，请断开其电源。最快的方法是将电源适配器从电源插座上拔下。
- 接触 PSU 的时间为（> 1 s 且 < 10 s）。

## 供电 {#powering}

![MTP250 wire color table: output red V+, black V-; input green-yellow ground, brown phase, blue neutral](/img/8edf2db501c0252c.webp)

设备接受来自交流电源的供电：

- 交流输入：100-240 V ~ 50/60 Hz。

![DC voltage symbol](/img/eac93f8f752cbbf0.webp)

Output:

| Parameter | MTP250-26V94-OD | MTP250-53V47-OD |
| --- | --- | --- |
| DC output voltage | 26 V | 53 V |
| DC output current | 9.4 A | 4.7 A |
| DC output power | 244 W | 249 W |

请选择与所供电设备的直流输入电压范围相匹配的型号。例如，专为 12-30 V 设计的家用接入点使用 MTP250-26V94-OD，而需要更高电压的 PTZ 安防摄像头网络可使用 MTP250-53V47-OD。

## 安装 {#installation}

- DC 输出请使用至少 1.2 mm² 的铜线；
- 在输入侧，将 MTP250 系列 PSU 连接到 RCD（剩余电流装置）。

![MTP250 power supply connected to 230 VAC input and an electronic load on the DC output](/img/deb8f3ee0fe10f8b.webp)

## 安装 {#mounting}

- 使用随附的钢制卡箍，将其穿过孔洞，并将设备固定到桅杆上；

![MTP250 mounting bracket with a red arrow at the steel clamp slot](/img/ba5899411a242e56.webp)

- 或使用随附的螺丝将设备固定到墙面上，并根据墙体材质选用膨胀胶塞。

## 配件 {#accessories}

该包装包含：

- CLAMP1-2 软管卡箍 SUS304（Philips 型，9 mm，夹持直径范围 25-70 mm），装于 EPE 袋中；
- SET1 K-77 紧固套件。

## 规格 {#specifications}

| Parameter | MTP250-26V94-OD | MTP250-53V47-OD |
| --- | --- | --- |
| **Product code** | MTP250-26V94-OD | MTP250-53V47-OD |
| **AC input** | 100-240 V ~ 50/60 Hz | 100-240 V ~ 50/60 Hz |
| **DC output voltage** | 26 V | 53 V |
| **DC output current** | 9.4 A | 4.7 A |
| **DC output power** | 244 W | 249 W |
| **Operating temperature** | -40 °C to +70 °C | -40 °C to +70 °C |
| **Certification** | CE, EAC, ROHS | CE, EAC, ROHS |
| **IP rating** | IP67 | IP67 |

有关该产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/mtp250_53v47_od

## 产品上的符号 {#symbols-on-the-product}

![General warning symbol, exclamation mark in a triangle](/img/03de8c5343a96761.webp)

警告。警告声明用于说明可能导致人身伤害或死亡的情况或操作。

产品上可能显示以下符号：

- HIGH VOLTAGE：该符号表示高压。它提醒您注意可能对您和其他操作该设备的人员造成危险的物品或操作。请仔细阅读提示信息并遵守相关说明。

![Electric shock warning symbol, lightning bolt in a yellow triangle](/img/eba5b3f64c552590.webp)

- 请勿将电子设备作为未分类的城市生活垃圾处置。请使用单独的收集设施，或联系购买该设备的供应商。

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

## Інформація для користувачів в Україні

Цей пристрій відповідає вимогам Технічного регламенту електромагнітної сумісності обладнання та Технічного регламенту низьковольтного електричного обладнання.

![Ukrainian conformity mark](/img/7182f05dc1a2f3bc.webp)

Виробник гарантує, що даний пристрій безпечний при правильному використанні згідно з інструкцією.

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
