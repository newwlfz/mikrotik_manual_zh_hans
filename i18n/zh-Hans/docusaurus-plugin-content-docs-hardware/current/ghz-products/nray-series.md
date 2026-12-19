---
title: "nRAY series"
slug: /nray-series
source: https://manual.mikrotik.com/hardware/nray-series
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T15:35:10.587Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/nray-series-8b1c8f47fdd8ce1e1b232581c0108acf.pdf" target="_blank" rel="noopener">PDF 文件</a>。

## [Wireless Wire nRAY](https://mikrotik.com/product/wireless_wire_nray) (nRAYG-60adpair)

![Wireless Wire nRAY pair mounted on two poles, one dish with cable](/img/13fadc3ec23f304e.jpg)

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，请了解电路相关的危险，并熟悉防止事故的标准做法。完整规格和手册请参阅 [nRAY 系列产品页面](https://mikrotik.com/product/wireless_wire_nray)。
- 本产品的最终处置应遵循所有国家和地区的法律法规。
- 在任意墙面安装接入点的所有安装方法均须获得当地管辖部门的认可。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计用于在室外立杆上安装，也可在室内安装。开始安装前请仔细阅读安装说明。使用错误的硬件和配置或未遵循正确的操作流程，可能导致人员危险和系统损坏。
- 仅使用制造商认可的电源和附件，这些均可在此产品的原包装中找到。
- 在将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 如果设备出现故障，请断开其电源。最快的方法是拔下电源插座上的电源插头。
- 用户有责任遵守当地国家的法规，包括在合法频率信道内运行、输出功率、线缆要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。
- 本设备为 A 类设备。在居住环境中，本产品可能产生无线电干扰，此时用户可能需要采取适当的措施。

## 快速入门 {#quickstart}

按照以下简要步骤设置设备：

- 拧下盖子以露出以太网端口；
- 将以太网线穿过开口；
- 插入以太网端口并顺时针拧紧，以确保防水；
- 将 PoE 注入器连接到计算机；
- 将电源适配器连接到 PoE 注入器；
- 下载 WinBox 配置工具 https://mt.lv/winbox，或使用 Web 浏览器；
- 默认 IP：`192.168.88.2` 和 `192.168.88.3`，用户名：**admin**，密码请查看标签；
- 设备默认配置为 W60G Bridge；
- 连接后配置设备，使其具有可用的互联网连接 https://mt.lv/configuration，或继续执行下一步以手动升级软件；
- 将 RouterOS 软件升级到最新版本 https://mt.lv/upgrade；
- 重新连接并选择 Region，可在 Wireless 菜单的 W60G 选项卡中完成；
- 双击 W60G 接口，进入 Wireless 选项卡并选择 Region。

## 供电 {#powering}

设备支持 802.3af/at PoE 供电输入，电压为 12 – 57 V DC ⎓。
最大负载下的功耗可达 6 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 PoE+DATA 端口。
- 将本地网络 (LAN) 的以太网线连接到 PoE 适配器。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 安装 {#mounting}

该设备设计用于户外，并安装在立杆上。
安装时，请确保排水孔朝下。
该设备的 IP 防护等级为 IP54。建议使用 Cat6 屏蔽线缆。
警告！设备安装和运行时，设备与人体之间应保持至少 60 cm 的距离。在住宅环境中运行本设备可能会造成无线电干扰。
*本设备的安装和配置应由具备资质的人员完成。*

- 使用安装支架组装设备。
![nRAY 安装步骤 1 和 2：使用 M5 螺钉固定支架](/img/4d07761fb35c6ef7.webp)
- 使用 M5 螺钉固定安装支架，并用 HEX3 工具拧紧，该工具未随包装提供。
- 插入 U 型螺栓，顺序如附图所示。
![nRAY 安装步骤 3：插入 U 型螺栓，编号箭头 1 和 2 表示顺序](/img/ad91bad55da92d23.webp)
- 将组件安装到立杆上。
![nRAY 安装步骤 4：将组件安装到立杆上](/img/11b701c0c3d9bdda.webp)
- 装上安装支架，并使用两个 13 mm 螺母固定设备。
![nRAY 安装步骤 5：立杆上的支架和两个螺母，编号箭头 1 和 2](/img/64d3710a74ea5103.webp)

## 对准工具的使用 {#aim-tool-usage}

![Three-step drawing of attaching the aim tool to the device](/img/733707fa84b1658d.webp)

设备背面带有 LED 箭头。使用这些箭头可实现精确对准。

![Rear of the nRAY with PoE in port and aim arrow indicators, red arrow pointing at the indicators](/img/b9d380f70a9cb9a7.webp)

箭头会亮起，指示设备的转动方向。目标是达到 0.4 - 0.8 度的范围，此时信号处于峰值。

## 接地 {#grounding}

安装基础设施（铁塔和桅杆）必须正确接地。
请将所有松动的以太网线和天线线缆固定在立杆或桅杆上，距设备约 30cm 处，以免线缆的重量拉扯端口和连接器。

## 配置 {#configuration}

建议在 QuickSet 菜单中点击“Check for updates”按钮，因为将 RouterOS 软件更新至最新版本可确保最佳性能和稳定性。请确保已选择设备将使用的国家/地区，以符合当地法规。
除本文档所述内容外，RouterOS 还包含许多配置选项。建议从这里开始熟悉各项功能：https://mt.lv/help 如果无法建立 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自 Internet 端口的所有访问均被阻止）。请向当地培训师寻求更多帮助，或自行成为培训师。https://mikrotik.com/training/about
出于恢复目的，可以引导设备以重新安装，请参阅 一节。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 启动期间按住此按钮，直到 LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开即可开启 CAP 模式。设备随后将查找 CAPsMAN 服务器（共 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（共 15 秒）。
无论使用上述哪种方式，如果在给设备通电之前按下按钮，系统将加载备份 RouterBOOT 加载器。适用于 RouterBOOT 调试和恢复。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 备注 {#notes}

This device meets the Maximum TX power limit per ETSI regulations. An Operational mode in the 60 GHz band: 58.32 GHz, 60.48 GHz, 62.64 GHz, 64.80 GHz. This device is certified for outdoor use in Point to Multipoint applications. In the following countries this device cannot be used in Fixed Point-to-Point applications:

![Restriction pictogram with the countries it applies to: AT, BE, BG, CH, CY, CZ, DE, DK, EE, EL, ES, FI, FR, HR, HU, IE, IS, IT, LI, LT, LU, LV, MT, NL, NO, PL, PT, RO, SE, SI, SK, TR and UK (NI)](/img/01438e2d9209ce7d.webp)

## Federal Communication Commission Interference Statement

FCC ID: TV7RAY60

This equipment has been tested and found to comply with the limits for a Class A digital device, pursuant to Part 15 of the FCC Rules. These limits are designed to provide reasonable protection against harmful interference in a commercial installation.

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

This equipment generates, uses, and can radiate radio frequency energy and, if not installed and used in accordance with the instruction manual, may cause harmful interference to radio communications. Operation of this equipment in a residential area is likely to cause harmful interference in which case the user will be required to correct the interference at his own expense.

**FCC Caution:** Any changes or modifications not expressly approved by the party responsible for compliance could void the user's authority to operate this equipment.
This device complies with Part 15 of the FCC Rules. Operation is subject to the following two conditions: (1) This device may not cause harmful interference, and (2) this device must accept any interference received, including interference that may cause undesired operation. This device and its antenna must not be co-located or operation in conjunction with any other antenna or transmitter.

**IMPORTANT: Exposure to Radio Frequency Radiation.**
This equipment complies with the FCC RF radiation exposure limits set forth for an uncontrolled environment. This equipment should be installed and operated with a minimum distance of 60 cm between the radiator and any part of your body.

## Innovation, Science and Economic Development Canada

IC: 7442A-RAY60

This device contains license-exempt transmitter(s)/receiver(s) that comply with Innovation, Science, and Economic Development Canada's license-exempt RSS(s). Operation is subject to the following two conditions:

- This device may not cause interference;
- This device must accept any interference, including interference that may cause undesired operation of the device.
L'émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d'Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L'exploitation est autorisée aux deux conditions suivantes:

- L'appareil ne doit pas produire de brouillage;
- L'appareil doit accepter tout brouillage radioélectrique subi, mźme si le brouillage est.
**IMPORTANT: Exposure to Radio Frequency Radiation.**
This equipment complies with the IC radiation exposure limits set forth for an uncontrolled environment. This equipment should be installed and operated with a minimum distance of 60 cm between the radiator and any part of your body.
Cet equipement est conforme aux limites d'exposition au rayonnement IC definies pour un environnement non controle. Cet equipement doit etre installe et utilise a une distance minimale de 60 cm entre le radiateur et toute partie de votre corps.

This device is not to be operated on aircraft except for the conditions listed on ISED RSS-210 Annex J.1.
Cet appareil ne doit pas être utilisé sur un avion, sauf dans les conditions énumérées ISED RSS-210 Annex J.1.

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

Hereby, Mikrotīkls SIA declares that the radio equipment type nRAYG-60adpair is in compliance with Directive 2014/53/EU. The full text of the EU declaration of conformity is available at the following internet address: https://mikrotik.com/products

### WiGig

| Operational channels / Maximum output power Betriebskanäle / maximale Ausgangsleistung Canaux opérationnels / puissance de sortie maximale Canali operativi / massima potenza di uscita Canales operacionales / potencia de salida máxima Операционные каналы / максимальная выходная мощность | 58.32 GHz / &lt;40 dBm |
| --- | --- |
| 60.48 GHz / &lt;40 dBm | |
| 62.64 GHz / &lt;40 dBm | |
