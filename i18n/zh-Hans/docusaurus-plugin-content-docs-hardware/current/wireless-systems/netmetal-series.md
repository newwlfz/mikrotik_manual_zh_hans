---
title: "NetMetal 系列"
slug: /netmetal-series
source: https://manual.mikrotik.com/hardware/netmetal-series
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-20T00:21:49.328Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "NetMetal 系列"
---

![NetMetal-series](/img/3904c50029506789.jpg)

## [NetMetal 5](https://mikrotik.com/product/RB922UAGS-5HPacD-NM) (RB922UAGS-5HPacD-NM)

:::info[本文涵盖]

- **[NetMetal 5](https://mikrotik.com/product/RB922UAGS-5HPacD-NM)**
- **[NetMetal 5SHP](https://mikrotik.com/product/RB921UAGS-5SHPacD-NM)**
- **[NetMetal 5 triple](https://mikrotik.com/product/RB922UAGS-5HPacT-NM)**
- **[NetMetal 5SHP triple](https://mikrotik.com/product/RB921UAGS-5SHPacT-NM)**
:::

NetMetal 是一款坚固且防水的室外设备。它具有一个高功率无线接口和一个千兆以太网端口，后者支持 MDI-X 自动检测。该设备配有两个或三个用于连接外部天线的 RP-SMA 接头（取决于型号）。设备包装内附带一个 24 V 电源适配器、一个 PoE 注入器和两个安装环。共有四种型号可供选择——两款三链设备（分别带和不带 miniPCIe 插槽）以及两款双链型号（分别带和不带 miniPCIe 插槽）。这种情况下，设备上还留有额外的位置，可用于安装更多 RP-SMA 接头。

## 快速入门 {#quickstart}

- 使用 Ethernet 网线将设备连接到随附 PoE 注入器的 data+power 端；
- 将 PoE 注入器的 data 端连接到计算机；
- 将电源适配器连接到 PoE 注入器；
- 使用 Web 浏览器通过 **WebFig** 或位于 https://mt.lv/winbox 的 **WinBox** 工具配置设备。**提供多种配置方法以确保可访问性；**
- 打开 http://192.168.88.1 以访问 **WebFig**；对于 **WinBox**，请下载该工具，转到 **Neighbors** 选项卡，然后单击 MAC 地址。用户名为“**admin**”，无密码（对于某些型号，请在标签上查看用户和无线密码）；
- 在网桥上启用 DHCP Client；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件更新到最新版本可确保最佳性能、稳定性和安全更新；
- 在“QuickSet, CPE”菜单中设置以下内容：选择您所在的国家/地区，以应用国家/地区法规设置；
- 根据所使用的天线设置天线增益；
- 在底部字段中设置路由器密码。

## 安装 {#mounting}

NetMetal 专为户外使用设计，可安装在立杆或 DIN 导轨上。

安装时，请确保线缆入口朝下。
本设备的 IP 防护等级为 IP66。建议使用 Cat6 屏蔽线缆。
警告！本设备安装和运行时，设备与人体之间的最小距离应为 20 cm。在住宅环境中操作本设备可能产生无线电干扰。本设备的安装和配置应由具备资质的人员完成。包装内附有安装软管卡箍。

![NetMetal ax on a pole with a hose clamp, TOP and BOTTOM marked](/img/888d0d7f203dd8db.webp)

- 将软管卡箍穿过设备背面的开口。
- 固定到立杆或桅杆上。
- 使用 HEX3 螺丝刀对齐并用软管卡箍螺钉固定。
- 设备应始终以 TOP 盖朝上的方式放置。
![立杆上的 NetMetal ax，软管卡箍穿过设备背面的开口](/img/f15a01cb176e5195.webp)
- 安装在 DIN 导轨上时，请在包装中找到专用支架，并用四颗螺钉将其固定到设备背面。

![Back of the NetMetal ax with the DIN rail bracket secured by four screws](/img/40aa019a9c63ef9b.webp)

- 使用随附的安装支架，即可将设备滑入 DIN 导轨。

## 供电 {#powering}

以太网端口支持无源 PoE 供电，电压范围为 8–30 V DC。包装内含一个 24 V 电源适配器和 PoE 注入器。设备在 24 V 下的最大功耗为 21 W。

## 配置 {#configuration}

该设备配置为网桥，所有接口均已加入网桥，并已启用 DHCP Client。
除本文档所述内容外，RouterOS 还包含许多配置选项。建议从此处开始熟悉各种可能性：https://mt.lv/help 若无法建立 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自互联网端口的所有访问均被阻止）。

## 扩展槽和端口 {#extension-slots-and-ports}

- 内置 5GHz 802.11ac/a/n 无线，支持 AP/station/bridge 模式（适用于 CPE、AP、PtP 模式）
- 一个 10/100/1000 Gigabit Ethernet 端口，支持自动交叉/直连网线校正（Auto MDI/X），因此可使用直连或交叉网线连接其他网络设备。该 Ethernet 端口可由无源 PoE 注入器提供 8-30 V DC 供电。
- 一个 USB 2.0 或 3.0 端口（取决于型号），用于额外存储或 3G/4G 调制解调器

## 按钮和跳线 {#buttons-and-jumpers}

`reset` 按钮有三种功能：

- 启动时按住此按钮，直到 LED 灯开始闪烁，松开按钮以重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开按钮以开启 CAPs 模式，用于从 CAPsMAN 服务器管理该设备（共 10 秒）。
- 或者继续按住按钮 5 秒直到 LED 熄灭，然后松开按钮以使 RouterBOARD 查找 Netinstall 服务器（共 15 秒）。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本列于 `/system resource` 中。其他操作系统尚未经过测试。
建议单击“Check for updates”按钮，将 RouterOS 软件更新到最新版本，以确保获得最佳性能和稳定性。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境提供合理保护，防止有害干扰。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备产生、使用并可辐射射频能量，如未按说明书安装和使用，可能对无线电通信造成有害干扰。在居住区使用本设备很可能造成有害干扰，在此情况下，用户需自行承担费用纠正干扰。

FCC 警告：未经合规责任方明确批准的任何变更或改装，都可能导致用户失去操作本设备的权限。

本设备符合 FCC 规则第 15 部分的规定。其运行须满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致意外运行的干扰。

注意：本设备已在外围设备上使用屏蔽电缆进行测试。必须使用屏蔽电缆连接本设备，以确保合规。

天线安装警告：安装人员有责任确保在美国（或适用 FCC 规则的地区）使用经授权的天线时，仅使用已通过该产品认证的天线。安装人员应根据所在国家或地区的规定以及天线类型，配置天线的输出功率水平。带连接器的设备必须由专业人员安装，以确保符合健康与安全要求。

经批准的天线表：

| Antenna Model | Type | Antenna gain, dBi |
| --- | --- | --- |
| **UNII-1 (5150-5250 MHz) and UNII-3 (5725-5850MHz)** | | |
| MT-482016/N/A | Omnidirectional | 8.5 |
| PA58-24-ANT | Panel | 24 |
| HDDA5W-32-DP2 | Dish | 32 |
| **UNII-2A (5250-5350 MHz) and UNII-2C (5470-5725MHz)** | | |
| HGO-antenna-OUT | Omnidirectional | 7 |
| MTAS-5G-19D120 | Sector | 19 |

**上表中列出的同类型天线以及增益低于表中数值的天线，也可根据认证要求使用。*

## Innovation, Science and Economic Development Canada

本设备包含符合加拿大创新、科学和经济发展部免许可 RSS 标准的免许可发射器/接收器。操作须符合以下两个条件：(1) 本设备不得造成干扰。(2) 本设备必须接受任何干扰，包括可能导致设备运行异常的干扰。

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes : 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

本 A 类数字设备符合加拿大 ICES-003。

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

在 5150–5250 MHz 频段内工作的设备仅限室内使用，以降低对同信道移动卫星系统产生有害干扰的可能性。

在 5 150 至 5 250 MHz 频段内工作的设备仅限室内使用，以降低对使用相同信道的移动卫星系统产生有害干扰的风险。

天线安装警告：安装人员有责任确保，在加拿大（或 IC 规则适用的地区）使用授权天线时，仅使用经该产品认证的天线。安装人员应根据国家法规和天线类型配置天线的输出功率级别。带连接器的设备需要由专业人员安装，以确保符合健康与安全要求。

核准天线表：

| Antenna Model | Type | Antenna gain, dBi |
| --- | --- | --- |
| **UNII-1 (5150-5250 MHz) and UNII-3 (5725-5850MHz)** | | |
| MT-482016/N/A | Omnidirectional | 8.5 |
| PA58-24-ANT | Panel | 24 |
| HDDA5W-32-DP2 | Dish | 32 |
| **UNII-2 (5250-5350 MHz) and UNII-2-Extended (5490-5600 MHz, 5650-5730 MHz)** | | |
| HGO-antenna-OUT | Omnidirectional | 7 |
| MTAS-5G-19D120 | Sector | 19 |

**也可使用与上述所列天线相同类型且天线增益更低的天线，但须符合认证要求。*

## UKCA marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

| Частотный диапазон | Мощность передатчика |
| --- | --- |
| 5150-5350 МГц, 5650-5850 МГц | ≤100 мВт |

*Доступные частотные каналы могут различаться в зависимости от модели продукта и сертификации.

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

频率范围（最大输出功率）：5725-5850 MHz（30 dBm）。可用频率信道因型号和产品认证而异。

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

本设备的运行须满足以下两个条件：

- 该设备可能不会产生有害干扰，并且
- 该设备必须接受任何干扰，包括可能导致其非预期运行的干扰。
制造商：MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## 乌克兰国家通信与信息化监管委员会{#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

制造商：MikroTikls SIA，Brivibas gatve 214i，里加，拉脱维亚，LV1039。

Робоча частота (Максимальна вихідна потужність): 5150-5250 МГц (23 дБм), 5250-5350 МГц (20 дБм), 5470-5725 МГц (27 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Mikrotīkls SIA 特此声明，无线电设备类型 RouterBOARD 符合指令 2014/53/EU 的要求。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products

## WLAN

| Operating Frequency / Maximum output power Betriebsfrequenz / maximale Ausgangsleistung Fréquence de fonctionnement / puissance de sortie maximale Frequenza operativa / massima potenza di uscita Frecuencia de funcionamiento / potencia de salida máxima Рабочая частота / максимальная выходная мощность | 5470-5725 MHz / 27 dBm |
| --- | --- |

本 MikroTik 设备符合 ETSI 法规规定的最大发射功率限制。详细信息请参阅上方的符合性声明。 / This MikroTik device meets Maximum TX power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen Sendeleistungsgrenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben in der Konformitätserklärung. Nähere Informationen finden Sie oben in der Konformitätserklärung / Cet appareil MikroTik respecte les limites de puissance TX maximale via les réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik soddisfa i limiti di potenza massima TX tramite le normative ETSI. Per informazioni più dettagliate consultare la Dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia TX a través de las normas ETSI. Para obtener información más detallada, consulte la Declaración de conformidad anterior / Это устройство MikroTik соответствует ограничениям максимальной мощности передачи согласно правилам ETSI. Для получения более подробной информации см. Декларацию соответствия выше.
