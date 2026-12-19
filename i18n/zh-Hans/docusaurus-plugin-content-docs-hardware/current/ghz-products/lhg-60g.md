---
title: "LHG 60G"
slug: /lhg-60g
source: https://manual.mikrotik.com/hardware/lhg-60g
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T15:35:10.587Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/lhg-60g-d834c6f77e358b33f6d3fd47663765b4.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![LHG 60G](/img/bec66097fc732862.jpg)

## [LHG 60G](https://mikrotik.com/product/lhg_60g) (RBLHGG-60ad)

LHG 60G 设备工作在 60 GHz 无线频谱，其工作温度范围为 -40°C 至 +70°C。每台设备具有一个千兆以太网端口，并且可通过 PoE 供电。

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，应了解电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵守所有国家法律和法规。
- 在任何墙面上安装接入点的所有安装方法均须经当地主管部门认可。
- 设备的安装必须符合当地和国家的电气法规。
- 本产品适用于在室外杆上安装。开始安装前，请仔细阅读安装说明。未使用正确的硬件和配置，或未遵循正确的操作步骤，可能对人员造成危险并损坏系统。
- 仅使用制造商批准且可在本产品原包装中找到的电源和配件。
- 将系统连接到电源之前，请阅读安装说明。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。
- 这是 A 类设备。在家庭环境中，本产品可能造成无线电干扰，此时用户可能需采取适当措施。

## 快速入门 {#quickstart}

- 组装设备。安装说明请参阅 [LHG 60G 产品页面](https://mikrotik.com/product/lhg_60g)；
设备包含接地连接（标记为 ⏚），应将其连接至设备使用地点所在塔架或建筑物的接地装置。这可大幅降低 ESD 和雷击损坏的风险。包装内含接地连接器。

警告！本设备安装和操作时，设备与人体之间应保持至少 95 cm 的距离。在住宅环境中操作本设备可能会造成无线电干扰。
本设备的 IP 防护等级为 IP54。
*本设备的安装和配置应由具备资质的人员完成。*

## 扩展槽和端口 {#extension-slots-and-ports}

- 一个以太网端口，支持自动交叉/直通线缆纠正（Auto MDI/X），因此可使用直通线或交叉线连接到其他网络设备。
- WiGig，802.11ad。

## 供电 {#powering}

设备支持通过以太网端口供电。以太网端口接受 PoE 输入 12-57 V DC（无源和 802.3af/at）。包装内含电源适配器和无源 PoE 注入器。使用 PoE 注入器时，务必使用“Power + Data”接口连接设备，使用“Data”接口连接 PC、路由器或交换机。
**连接到 POE 适配器：**

- 将设备的以太网线连接到 POE 适配器的 POE+DATA 端口。
- 将以太网线从本地网络（LAN）连接到 POE 适配器。
- 将电源线连接到适配器，然后将电源线插入电源插座。
最大功耗 5 W。

## 配置 {#configuration}

建议点击“Check for updates”按钮并将 RouterOS 软件更新至最新版本，以确保获得最佳性能和稳定性。RouterOS 除了本文档所述内容外，还包含许多配置选项。建议从此处开始，熟悉各项功能：https://mt.lv/help 如果无法通过 IP 连接，可以使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址。
请熟悉 [W60G interface](./docs/wireless/w60g/) 上的其他信息。
出于恢复目的，可以将设备引导以进行重新安装，请参阅章节 。

## 按钮和跳线 {#buttons-and-jumpers}

routerBOOT 复位按钮具有以下功能。按住该按钮并接通电源，然后：

- 当绿色 LED 开始闪烁时松开按钮，将 RouterOS 配置重置为默认值。
- 当 LED 变为常亮绿色时松开按钮，清除所有配置和默认设置。
- 当 LED 熄灭（约 20 秒）后松开按钮，使设备查找 Netinstall 服务器（通过网络重新安装 RouterOS 时需要）。
无论使用上述哪种选项，如果在设备接通电源之前按住了该按钮，系统都将加载备份的 RouterBOOT 加载器。适用于 RouterBOOT 调试和恢复。

## LED status

设备包含使用 LED 的精确定向引导。从天线背面朝链路另一端观察时，指示灯以箭头形式指示调整天线盘的方向。当定向 LED 熄灭、仅剩“链路已建立”LED 时，表示定向已完成。各 LED 指示灯含义如下：

![LHG 60G LED panel with tilt up, tilt down, rotate right, rotate left, wireless, ETH, USR and PWR indicators](/img/81b844d3fdf5b5cd.webp)

- 向上倾斜。
- 向下倾斜。
- 向右旋转。
- 向左旋转。
- 链路已建立时 LED 点亮。
- 以太网已连接时 LED 点亮。
- 用户可配置的 LED。
- 电源状态开启。

## 配件 {#accessories}

包装包含随设备附带的以下配件：

| 包装内容 |
| --- |
| 千兆 PoE 注入器 |
| 欧盟/美国开关电源 24 V ⎓，0.38 A，9 W，VI 级，线缆：1.5 m |
| LHG-5G-390 mm 碟形天线（网孔尺寸 0.5 t x1.0 wx1.4 mm） |
| K-LHG 螺丝套件/紧固套件 |
| BRAC1_ LHG 安装组件 |
| DynaDish U 型螺栓 M8（A2 不锈钢） |
| 软管卡箍 SUS304（十字型；夹紧直径范围 35-70 mm） |
| QuickMount AIM |

## 规格 {#specifications}

有关 LHG 产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/lhg_60g

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机 App，可在现场配置路由器，或为 MikroTik 家庭接入点应用最基本的初始设置。扫描 QR 码并选择所需操作系统。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

![MikroTik mobile app icon](/img/8d294e5cd375c591.webp)

本设备符合 ETSI 法规规定的最大发射功率限制。欧盟范围内的频率和最大发射功率如下：57-66GHz：34.92 dBm。60 GHz 频段的工作模式：58.32 GHz、60.48 GHz、62.64 GHz。本设备已获准在点对多点应用中户外使用。在以下国家/地区，本设备不能用于固定点对点应用：

![Restriction pictogram with the countries it applies to: AT, BE, BG, CH, CY, CZ, DE, DK, EE, EL, ES, FI, FR, HR, HU, IE, IS, IT, LI, LT, LU, LV, MT, NL, NO, PL, PT, RO, SE, SI, SK, TR and UK (NI)](/img/01438e2d9209ce7d.webp)

## Federal Communication Commission interference statement

| Model | FCCID |
| --- | --- |
| RBLHGG-60ad | TV7LHGG60AD |

本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境提供合理保护，防止有害干扰。

本设备产生、使用并可辐射射频能量，如未按说明书安装和使用，可能对无线电通信造成有害干扰。在居住区使用本设备很可能造成有害干扰，在此情况下，用户需自行承担费用纠正干扰。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

**FCC 警告：** 任何未经合规责任方明确批准的变更或修改，均可能导致用户无权操作本设备。
本设备符合 FCC 规则 Part 15 的规定。操作须满足以下两个条件：（1）本设备不得造成有害干扰；（2）本设备必须接受任何接收到的干扰，包括可能导致非预期操作的干扰。本设备及其天线不得与其他任何天线或发射器共址或联合运行。

**重要：射频辐射暴露**
天线与职业用户/一般公众之间必须保持至少 95 cm 的距离。在此配置下，可满足 FCC 针对一般人群/非受控环境规定的辐射暴露限值。

**天线安装。警告：** 安装人员有责任确保：在美国（或适用 FCC 规则的地区）使用授权天线时，仅使用经该产品认证的天线。根据 FCC 规则 CFR47 part 15.204，明确禁止使用任何未经该产品认证的天线。安装人员应根据国家/地区法规及天线类型，配置天线的输出功率水平。带连接器的设备必须由专业人员安装，以确保符合健康与安全要求。

## Innovation, Science and Economic Development Canada

| Model | IC |
| --- | --- |
| RBLHGG-60ad | 7442A-LHGG60AD |

本设备符合加拿大工业部免许可 RSS 标准。操作须满足以下两个条件：(1) 本设备不得产生干扰；(2) 本设备必须承受任何干扰，包括可能导致设备异常运行的干扰。
本设备符合加拿大工业部适用于免许可无线电设备的 CNR 标准。操作须满足以下两个条件：(1) 设备不得产生干扰；(2) 设备用户必须接受任何无线电干扰，即使该干扰可能导致设备运行异常。

本 A 类数字设备符合加拿大 ICES-003。

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

This device is not to be operated on aircraft except for the conditions listed on ISED RSS-210 Annex J.1.
Cet appareil ne doit pas être utilisé sur un avion, sauf dans les conditions énumérées ISED RSS-210 Annex J.1.

**IMPORTANT NOTE: IC Radiation Exposure Statement:**
This equipment complies with IC RSS-102 radiation exposure limits set forth for an uncontrolled environment. This equipment should be installed and operated with minimum distance 95 cm between the radiator & your body.
Cet équipement est conforme aux limites d'exposition aux rayonnements IC établies pour un environnement non contrôlé. Cet équipement doit être installé et utilisé avec un minimum de 95 cm de distance entre la source de rayonnement et votre corps.

## UKCA marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## Eurasian Conformity Mark

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

Изготовитель: MikroTikls SIA, Aizkraukles iela 23, Riga, LV-1006, Латвия, support@mikrotik.com. Сделано в Китае, Латвии или Литве. Cм. на упаковке.

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

La operacion de este equipo esta sujeta a las siguientes dos condiciones:

- Es posible que este equipo o dispositivo no cause interferencia perjudicial y.
- Este equipo debe aceptar cualquier interferencia, incluyendo la que pueda causar su operacion no deseada.
Fabricante: MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia.

País De Origen: Letonia; Lituania; China (Republica Popular); Estados Unidos De America; Mexico.

Por favor contacte a su distribuidor local para preguntas regionales específicas. La lista de importadores se puede encontrar en nuestra página de inicio – https://mikrotik.com/buy/latinamerica/mexico.

## The National Commission for the State Regulation of Communications and Informatization by Ukraine

Виробник: MikroTikls SIA, Brivibas gatve 214i Рига, Латвія, LV1039.

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

Manufacturer: MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039.

Hereby, Mikrotīkls SIA declares that the radio equipment type RBLHGG-60ad is in compliance with Directive 2014/53/EU. The full text of the EU declaration of conformity is available at the following internet address: https://mikrotik.com/products

### WiGig

| Operational channels / Maximum output power Betriebskanäle / maximale Ausgangsleistung Canaux opérationnels / puissance de sortie maximale Canali operativi / massima potenza di uscita Canales operacionales / potencia de salida máxima Операционные каналы / максимальная выходная мощность | 58.32 GHz / &lt;40 dBm |
| --- | --- |
| 60.48 GHz / &lt;40 dBm | |
| 62.64 GHz / &lt;40 dBm | |
