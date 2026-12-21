---
title: "NetBox 5"
slug: /netbox-5
source: https://manual.mikrotik.com/hardware/netbox-5
captured_at: '2026-12-21T07:33:13.116Z'
translated_at: "2026-12-21T09:52:09.035Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

## [NetBox 5](https://mikrotik.com/product/RB911G-5HPacD-NB) (RB911G-5HPacD-NB)

## 安全警告 {#safety-warnings}

- 处理任何设备之前，请先了解电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应按照所有国家和地区的法律法规执行。
- 在任何墙面上安装接入点的所有安装方式均需获得当地管辖部门的认可。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计用于在室外立杆上安装。开始安装前，请仔细阅读安装说明。使用错误的硬件和配置，或未遵循正确的操作步骤，可能导致人员处于危险境地并损坏系统。
- 仅使用制造商批准且可在本产品原包装中找到的电源和附件。
- 将系统连接到电源之前，请先阅读安装说明。
- 我们无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 如果设备发生故障，请断开其电源。最快的断开方式是从电源插座上拔下电源插头。
- 客户有责任遵守当地国家的法规，包括在合法频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。
- 这是 A 类设备。在居住环境中，本产品可能造成无线电干扰，此时用户可能需要采取适当的措施。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

按照以下简要步骤设置设备：

- 取下上盖（参见[取下上盖](./hardware/netbox-5/#removing-upper-cover)）；
- 将外置天线连接到 SMA 连接器（参见[天线使用](./hardware/netbox-5/#antenna-usage)）；
- 打开底盖（参见[打开底盖](./hardware/netbox-5/#opening-bottom-cover)）；
- 使用以太网线将设备连接到随附的 PoE 供电器，接入 data+power 端；
- 将 PoE 供电器的 data 端连接到计算机；
- 将电源适配器连接到 PoE 供电器；
- 使用从 DHCP 服务器获取的 IP 地址连接到设备。用户名为“**admin**”，无密码（部分型号请查看贴纸上的用户和无线密码），通过 **WebFig** 或 **WinBox** 工具连接；
- 配置设备，使其具备可用的互联网连接 https://mt.lv/configuration；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件更新到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 在“QuickSet, PTP Bridge AP”菜单中设置以下内容：选择您的国家/地区，以应用国家/地区的法规设置；
- 根据所用天线设置天线增益；
- 在底部字段中设置路由器密码。

## 供电 {#powering}

设备可通过以下方式供电：

以太网端口支持 Passive PoE 8-30 V DC ⎓。
最大负载下的功耗可达 11.5 W。
连接到 PoE 适配器：

- 将设备的以太网线连接到 PoE 适配器的 PoE+DATA 端口。
- 将本地网络 (LAN) 的以太网线连接到 PoE 适配器。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 拆卸上盖 {#removing-upper-cover}

![NetBox 5 with the upper cover being removed, numbered arrows at the side clips and pull direction](/img/337855e5187dd025.webp)

- 拆卸上盖时，按压两侧卡扣。
- 握住机身，将上盖向侧面拉出。组装时请勿在上盖或参考标记上做标记。

## 打开底盖 {#opening-bottom-cover}

- 要打开底盖，请向上按卡扣将其松开。
- 将底盖从设备机身上轻轻拉开。

![NetBox 5 with the bottom cover lifted, numbered arrows at the clip and the pull direction](/img/6d2916bd171187aa.webp)

将其提升，但不要完全移除。

## 扩展槽和端口 {#extension-slots-and-ports}

- 千兆以太网端口，支持自动纠正交叉/直通线缆（Auto MDI/X）。连接其他网络设备时，可使用直通线或交叉线。
- 外部 SMA 天线接头。
- 集成 5 GHz 无线模块，支持 802.11a/n/ac 协议。

## 安装 {#mounting}

Netbox 5 专为户外使用而设计，可安装在立杆或 DIN 导轨上。安装时，请确保线缆出口朝下。
本设备的 IP 防护等级为 IP54。建议使用 Cat6 屏蔽线缆。
警告！本设备的安装和操作应确保设备与人体之间至少保持 240 cm 的距离。在住宅环境中使用本设备可能会造成无线电干扰。
*本设备的安装和配置应由具备资质的人员完成。*

### 立杆安装 {#mounting-on-the-pole}

包装内附带安装软管卡箍。

- 将卡箍穿入设备背面的开口，并将其固定到立杆上。
- 使用 PH2 螺丝刀对齐并拧紧卡箍螺钉。
- 设备应始终以 TOP 盖朝上的方式放置。
- 连接天线。
![NetBox 5 ax 安装在天线旁的立杆上，卡箍和天线线缆处有编号箭头](/img/906ecf02037cf996.webp)
- 天线不随设备提供，仅用于图示说明。

## 接地 {#grounding}

安装基础设施（铁塔和桅杆）必须正确接地。
请将所有松动的以太网线和天线线缆固定在立杆或桅杆上，距设备约 30cm 处，以免线缆的重量拉扯端口和连接器。

### 使用 DIN 导轨安装 {#mounting-using-din-rail}

![Back of the NetBox 5 with the DIN rail bracket and arrows at its four screws](/img/fe5138b7c8bd03de.webp)

使用 DIN 导轨安装时，请在包装中找到专用支架，并用四颗螺钉将其固定到设备背面。安装好支架后，即可将设备滑入 DIN 导轨。

## 正面状态 LED 行为 {#front-status-led-behavior}

RouterOS 允许用户按需配置每个 LED 的活动。可以将 LED 配置为显示无线信号强度、在接口流量活动时闪烁，以及许多其他选项。详情请参阅 [LEDs](./docs/hardware/leds/) 手册页。
该设备的默认出厂配置：

![Status LED panel: numbered LEDs 1 to 8 labeled PWR, USR, ETH and four signal strength bars](/img/7c85a8cc68fc9a22.webp)

- 常亮蓝色 – 设备已开机。
- 常亮绿色 – 用户自定义 LED。
- 常亮绿色 – 活动的以太网端口。
1. 常亮绿色 – 由五个绿色 LED 组成的指示灯组，显示信号强度。

## 配置 {#configuration}

建议在 QuickSet 菜单中点击“Check for updates”按钮，因为将 RouterOS 软件更新到最新版本可确保最佳的性能和稳定性。请确保已选择设备将要使用所在的国家/地区，以符合当地法规。
RouterOS 除本文档所述内容外还包含许多配置选项。建议从此处开始熟悉各项功能：https://mt.lv/help。如果无法使用 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自 Internet 端口的所有访问均被阻止）。请向本地培训师寻求更多帮助，或自己成为培训师。https://mikrotik.com/training/about
出于恢复目的，可以引导设备进行重新安装，请参阅相应章节。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 在启动期间按住此按钮，直到 LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置（总计 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开可开启 CAP 模式。设备现在将查找 CAPsMAN 服务器（总计 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（总计 15 秒）。
无论使用上述哪种选项，如果在设备通电前按下按钮，系统将加载备份 RouterBOOT 加载程序。可用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

- EU/US 开关电源 24 V DC ⎓，0.8 A，19.2 W。
- 喉箍 40/60 w2 A2 9 mm。
- 2 个 - 塑料扎带固定件（300 mm（长）7,6 mm（宽））。
- 带屏蔽连接器的千兆 PoE 注入器线缆（RBGPOE）。
- K-27 DIN 导轨支架安装套件。

## 天线使用 {#antenna-usage}

![Blue antenna cable with SMA connectors at both ends, coiled in a loop](/img/55046c863770027a.webp)

连接外部天线时，请使用 “Flex-guide”，该配件需单独购买。这是一根超低损耗、长 50cm 的 RPSMA 线缆，可实现出色的连接质量，适用于室内和室外环境，并具备优异的匹配与损耗指标。https://mikrotik.com/product/ACRPSMA
SMA 接口位于上盖下方，打开上盖即可接触（参见 [拆卸上盖](./hardware/netbox-5/#removing-upper-cover)）。

请在设备关闭时连接和断开天线！

有关配置信息，请参阅 [无线接口](./docs/wireless/abgn/wireless-interface/)。

## 规格 {#specifications}

有关本产品的更多信息、规格、图片、下载内容和测试结果，请访问产品网页：https://mikrotik.com/product/RB911G-5HPacD-NB

https://i.mt.lv/cdn/product_files/NetBox_190842.pdf

- RB911G-5HPacD-NB-US（美国）在出厂时已锁定 5170-5250MHz 和 5725-5835MHz 频率范围。该锁定无法解除。
- RB911G-5HPacD-NB（国际版）支持 5150MHz-5875MHz 频率范围（具体频率范围可能受国家/地区法规限制）。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

| Model | FCC ID |
| --- | --- |
| RBDisc-5nD | TV7RB922-5HPACTM |

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境提供合理保护，防止有害干扰。

本设备产生、使用并可辐射射频能量，如未按说明书安装和使用，可能对无线电通信造成有害干扰。在居住区使用本设备很可能造成有害干扰，在此情况下，用户需自行承担费用纠正干扰。

**FCC 警告：** 任何未经合规责任方明确批准的变更或修改，均可能导致用户无权操作本设备。
本设备符合 FCC 规则 Part 15 的规定。操作须满足以下两个条件：（1）本设备不得造成有害干扰；（2）本设备必须接受任何接收到的干扰，包括可能导致非预期操作的干扰。本设备及其天线不得与其他任何天线或发射器共址或联合运行。

**重要：射频辐射暴露。**

本设备符合 FCC 针对非受控环境规定的射频辐射暴露限值。安装和操作本设备时，辐射器与身体任何部位之间的最小距离应为 20 cm。

**天线安装。警告：** 安装人员有责任确保在美国（或适用 FCC 规则的地区）使用授权天线时，仅使用已获该产品认证的天线。根据 FCC 规则 CRF47 part 15.204，明确禁止使用除该产品认证天线以外的任何天线。安装人员应根据国家法规和天线类型配置天线的输出功率电平。
*带连接器的设备必须由专业人员安装，以确保符合健康和安全要求。*

**已批准的 5GHz 天线列表：**

- 8.5 dBi 全向天线（型号：MT-482016/N/A）
- 24 dBi 平板天线（型号：PA58-24-ANT）
- 32 dBi 碟形天线（型号：HDDA5W-32-DP2）
根据认证，也可以使用与上述类型相同且天线增益更低的天线。

## Innovation, Science and Economic Development Canada

| Model | IC |
| --- | --- |
| RBDisc-5nD | 7442A-9225HPACT |

本设备符合加拿大工业部免许可 RSS 标准。其运行须满足以下两个条件：(1) 本设备不得产生干扰；(2) 本设备必须接受任何干扰，包括可能导致本设备运行异常的干扰。
Le présent appareil est conforme aux CNR d'Industrie Canada applicables aux appareils radio exempts de licence. L'exploitation est autorisée aux deux conditions suivantes : (1) l'appareil ne doit pas produire de brouillage, et (2) l'utilisateur de l'appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d'en compromettre le fonctionnement.

在 5150–5250 MHz 频段内工作的设备仅限室内使用，以降低对同信道移动卫星系统产生有害干扰的可能性。

在 5 150 至 5 250 MHz 频段内工作的设备仅限室内使用，以降低对使用相同信道的移动卫星系统造成有害干扰的风险。

本 A 类数字设备符合加拿大 ICES-003。

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

天线安装警告：安装人员有责任确保在加拿大（或适用 IC 规则的地区）使用授权天线时，仅使用经本产品认证的天线。安装人员应根据国家法规和天线类型配置天线的输出功率级别。带连接器的设备需要由专业人员安装，以确保符合健康与安全要求。

**重要：射频辐射暴露。**

本设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间应保持至少 20 cm 的距离。

**已批准的 5GHz 天线列表：**

- 8.5 dBi 全向天线（型号：MT-482016/N/A）
- 24 dBi 平板天线（型号：PA58-24-ANT）
- 32 dBi 碟形天线（型号：HDDA5W-32-DP2）
根据认证，也可以使用与上述类型相同且天线增益更低的天线。

## UKCA marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

| Частотный диапазон | Мощность передатчика |
| --- | --- |
| 5650-5850 МГц | ≤100 мВт |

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

Робоча частота (Максимальна вихідна потужність): 5470-5725 МГц (27 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Mikrotīkls SIA 特此声明，无线电设备型号 RB911G-5HPacD-NB 符合指令 2014/53/EU。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products

### 频段使用条款 {#frequency-bands-terms-of-use}

| 频率范围（适用于相应型号） | 使用的信道 | 最大输出功率（EIRP） | 限制 |
| --- | --- | --- | --- |
| 5470-5725 MHz | 100 - 140 | 27 dBm | 在所有欧盟成员国使用均不受任何限制 |

**客户有责任遵守当地国家法规，包括在法律允许的频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装！**

本 MikroTik 设备符合 ETSI 规定中 WLAN 最大发射功率限值。详细信息请参阅上文的《符合性声明》。 / This MikroTik device meets Maximum WLAN transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen WLAN- Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.
