---
title: "R11e 系列"
slug: /r11e-series
source: https://manual.mikrotik.com/hardware/r11e-series
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T20:57:25.311Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "R11e 系列"
---

![R11e-LTE-US modem, top view](/img/12c9810b3d1b4f4a.webp) ![R11e-LTE-US modem, top and bottom view](/img/87aa80d03beafd23.webp)
R11e-LTE-US is a Cat-4 modem. It can be integrated into any MikroTik product that has a miniPCI-e slot.

:::info[本文涵盖]

- **R11e-LTE-US**
- **R11e-LTE**
- **R11e-4G**
- **R11e-LTE6**
:::

## 规格 {#specifications}

- 接口——Mini-PCIe；
- 工作温度：-30°C .. +70°C
- LTE 信道带宽：1.4/3/5/10/15/20 MHz
- LTE 类别：4（下行 150Mbps，上行 50Mbps）
- 3G 类别：R7（Cat14——下行 21.1Mbps）
- LTE（FDD）频段：2/4/5/12（1900/1700/850/700）
- 3G 频段：2/5（1900/850）

## 在设备中安装模块 {#installing-the-module-in-your-device}

R11e-TE-US 供专业用途使用。每块卡均采用 ESD 防护包装。处理电气设备时，请遵守以下安全注意事项：

- 拆包及操作电气组件时，请使用手腕接地带，以避免静电放电（ESD）损坏；
- 拆包后，请将卡放置在防静电垫上；
- 安装时，请确保没有可能损坏或接触 PCB 板的物体；
- 可使用 PCB 板上出厂预留的螺孔，将卡安装到所需设备中；
- 在设备上找到 miniPCIe 插槽；
- 拧下出厂固定的两颗螺丝；
- 可选：将散热垫放置在卡下方使用，散热垫不包含在包装内；
- 将模块安装到 miniPCIe 插槽，并用之前拧下的螺丝固定。拧紧扭矩为 0,3 Nm；
- 将天线线缆连接到模块上的接头：
![R11e-LTE-US 调制解调器，两个天线接头处有红色箭头](/img/9130264c604e84bd.webp)

在户外安装时，请确保设备外壳防水且专为户外使用而设计。
*本设备的安装和配置应由具备资质的人员完成。*

## 配置 {#configuration}

在 MikroTik RouterOS 驱动的设备中使用时，该设备将被自动识别。可在“Wireless”菜单中进行配置。有关 LTE 配置的详细信息，请参阅文档：[LTE/5G manual](./docs/mobile-networking/lte-5g/)

该设备已使用 RouterOS v6 及以上版本进行测试。它可能与其他操作系统兼容，但网卡不附带驱动程序。

## 操作系统支持 {#operating-system-support}

该模块支持 RouterOS。其他操作系统尚未经过测试。

## Federal Communication Commission Interference Statement

| Model | FCC ID |
| --- | --- |
| R11e-LTE-US | TV7R11ELTE |
| R11e-LTE | None |
| R11e-4G | TV7R11E4G |
| R11e-LTE6 | TV7R11ELTE6 |

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。
本设备会产生、使用并可能辐射射频能量，如果未按说明安装和使用，可能对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭再打开设备来确定），建议用户尝试采取以下措施之一来消除干扰：

- 重新调整接收天线的方向或位置。
- 增加设备与接收器之间的距离。
- 将设备连接到与接收器所在电路不同的插座上。
- 向经销商或有经验的无线电/电视技术人员寻求帮助。
FCC 警告：未经合规责任方明确批准的任何更改或改装，可能导致用户失去操作该设备的权限。
本设备符合 FCC 规则第 15 部分的规定。其运行需满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致意外运行的干扰。本设备及其天线不得与任何其他天线或发射器位于同一地点或同时运行。

**重要：射频辐射暴露。**

天线与职业用户之间必须保持 0.29m 的最小距离，与普通公众之间必须保持 0.64m 的最小距离。在此配置下，可满足 FCC 针对人口/非受控环境规定的辐射暴露限值。

**天线安装警告**

安装人员有责任确保：在美国（或适用 FCC 规则的地区）使用授权天线时，仅使用与本产品一同认证的天线。根据 FCC 规则 CFR47 part 15.204，明确禁止使用任何未与本产品一同认证的天线。安装人员应根据各国法规并按天线类型配置天线的输出功率级别。

## Innovation, Science and Economic Development Canada

| Model | FCC ID |
| --- | --- |
| R11e-LTE-US | 7442A-R11ELTE |
| R11e-LTE | None |
| R11e-4G | 7442A-R11E4G |
| R11e-LTE6 | 7442A-R11ELTE6 |

本设备符合加拿大工业部的免许可 RSS 标准。本设备的操作须符合以下两个条件：（1）本设备不得造成干扰；（2）本设备必须接受任何干扰，包括可能导致本设备意外操作的干扰。
本设备符合加拿大工业部适用于免许可无线电设备的 CNR 标准。其使用须满足以下两个条件：（1）本设备不得产生干扰；（2）设备用户必须接受所受到的任何无线电干扰，即使该干扰可能影响设备的正常运行。

本 B 类数字设备符合加拿大 ICES-003 标准。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

## 致 OEM 集成商的重要通知 {#important-notice-to-oem-integrators}

1. 本模块仅限 OEM 安装。

2. 根据 Part 2.1091(b)，本模块仅限安装于移动或固定应用。

3. 所有其他运行配置均需单独审批，包括符合 Part 2.1093 的便携式配置以及不同的天线配置

## UKCA marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## Norma Oficial Mexicana

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

本设备的运行须满足以下两个条件：

- 该设备可能不会产生有害干扰，并且
- 该设备必须接受任何干扰，包括可能导致其非预期运行的干扰。
制造商：MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Mikrotīkls SIA 特此声明，无线电设备类型 RouterBOARD 符合指令 2014/53/EU 的要求。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products

| Operating Frequency / Maximum output power Betriebsfrequenz / maximale Ausgangsleistung Fréquence de fonctionnement / puissance de sortie maximale Frequenza operativa / massima potenza di uscita Frecuencia de funcionamiento / potencia de salida máxima Рабочая частота / максимальная выходная мощность | E-GSM-900 | 900 MHz / 33dB |
| --- | --- | --- |
| DCS-1800 | 1800 MHz / 30dB | |
| WCDMA Band I | 1922.4 MHz / 24dB ± 2.7 dB | |
| WCDMA Band VIII | 882.4 MHz / 24dB ± 2.7 dB | |
| LTE Band 1 | 2100 MHz / 23dB ± 2.7 dB | |
| LTE Band 3 | 1700 MHz / 23dB ± 2.7 dB | |
| LTE Band 7 | 2600 MHz / 23dB ± 2.7 dB | |
| LTE Band 8 | 900 MHz / 23dB ± 2.7 dB | |
| LTE Band 20 | 800 MHz / 23dB ± 2.7 dB | |
| LTE Band 38 | 2600 MHz / 23dB ± 2.7 dB | |
| LTE Band 40 | 2300 MHz / 23dB ± 2.7 dB | |

本 MikroTik 设备符合 ETSI 法规规定的最大 LTE 发射功率限值。详细信息请参阅上方的符合性声明。 This MikroTik device meets Maximum LTE transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen LTE-Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission LTE conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione LTE in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión LTE de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи LTE в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.
