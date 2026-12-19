---
title: "TG-LR82"
slug: /tg-lr82
source: https://manual.mikrotik.com/hardware/tg-lr82
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T19:58:53.778Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/tg-lr82-69720aecca1b4446c1872862e03183cb.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![TG-LR82](/img/644b30fc44ce8252.jpg)

双频（868MHz 和 2.4GHz）。有关完整规格和宣传册，请参阅 [TG-LR82 产品页面](https://mikrotik.com/product/tg_lr82)。
LoRa® 高精度、可追溯至 NIST 的
温度传感器节点

## 文档 {#documentation}

- [TG-LR82 / TG-LR92 User Manual](./hardware/tg-lr-setup-guide/)
- [Quick Start Guide](./hardware/tg-lr-setup-guide/#quickstart-guide)
- [Device Commands](./hardware/tg-lr-setup-guide/#device-commands)
- [Hardware Specifications](./hardware/tg-lr82/#overview)
- [Safety Warnings](./hardware/tg-lr82/#safety-warnings)
- [Regulatory Information](./hardware/tg-lr82/#ce-declaration-of-conformity)

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，应了解电气电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵守所有国家法律法规。
- 将接入点安装到任何墙面的所有安装方法均须获得当地管辖部门的认可。
- 设备的安装必须符合当地和国家的电气规范。
- 未使用正确的硬件和配置或未遵循正确步骤，可能导致人员处于危险境地并损坏系统。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，并自行承担操作风险！
- 客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求和动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合欧盟针对非受控环境规定的辐射暴露限制。无论职业用户还是公众，本 MikroTik 设备在安装和操作时，与身体的距离不得小于 20 厘米。

## 概述 {#overview}

| | TG-LR82 |
| --- | --- |
| 温度范围 | -10°C 至 +70°C |
| IP 等级 | IP67 |
| 电池 | 1100mAh LiMn02 |
| 安装方式 | 绑带固定，M4 螺丝安装 |
| 温度传感器精度 | 在 -20°C 至 +70°C 范围内为 +/-0.3°C（最大值），具备 NIST 可追溯性 |
| 传感器 | TMP116N、HDC2010、LIS2DW12 |
| 内置加速度计 | 是 |
| 磁体激活 | 是 |
| 尺寸 | 74 x 45 x 19mm |
| LoRa® 868MHz | 863.0 - 869.0 MHz |
| LoRa® 2.4GHz | 是 |

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## UKCA marking

![UKCA marking](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу.

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![Eurasian Conformity mark](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

本设备的运行须满足以下两个条件：

- 本设备或装置可能不会造成有害干扰，且。
- 本设备必须接受任何干扰，包括可能导致其非预期操作的干扰。
制造商：MikroTikls SIA, Unijas 2, Riga, LV-1039, Latvia.

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

![Ukraine regulatory mark](/img/7182f05dc1a2f3bc.webp)

乌克兰国家通信与信息化监管委员会
制造商：MikroTikls SIA，Unijas 2，里加，拉脱维亚，LV1039。

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

制造商：MikroTikls SIA，Unijas 2，里加，拉脱维亚，LV1039。

Mikrotīkls SIA 特此声明，TG-LR82 型无线电设备符合 Directive 2014/53/EU。欧盟符合性声明全文可在以下互联网地址获取：https://mikrotik.com/products

| (EN) Operating Frequency / Maximum output power (DE) Betriebsfrequenz / maximale Ausgangsleistung (FR) Fréquence de fonctionnement / puissance de sortie maximale (IT) Frequenza operativa / massima potenza di uscita (ES) Frecuencia de funcionamiento / potencia de salida máxima (RU) Рабочая частота / максимальная выходная мощность | LoRa | 2400-2483.5 MHz / 14 dBm |
| --- | --- | --- |
| LoRa | 863-870 MHz / 14 dBm | |
