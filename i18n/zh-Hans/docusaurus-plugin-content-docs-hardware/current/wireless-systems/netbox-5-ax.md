---
title: "NetBox 5 ax"
slug: /netbox-5-ax
source: https://manual.mikrotik.com/hardware/netbox-5-ax
captured_at: '2026-12-21T07:33:13.116Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![NetBox 5 ax](/img/e1dfd2faec31c861.jpg)

## [NetBox 5 ax](https://mikrotik.com/product/netbox_5_ax) (L11UG-5HaxD-NB)

NetBox 5 的 Wi-Fi 6 升级版。AP、CPE、点对点——全部胜任！PoE 供电输入、DC 插孔、千兆以太网、耐用的室外外壳、现代双核 ARM CPU、Wi-Fi 6 5GHz 无线。完整规格和宣传册请参阅 [NetBox 5 ax 产品页面](https://mikrotik.com/product/netbox_5_ax)。

## 安全警告 {#safety-warnings}

- 在操作任何 MikroTik 设备之前，请了解电路相关的危险，并熟悉预防事故的常规做法。安装人员应熟悉网络结构、术语和概念。
- 仅使用制造商批准的电源和附件，这些电源和附件可在本产品的原包装中找到。
- 本设备须由经过培训且具备资质的人员按照本安装说明进行安装。安装人员负责确保设备安装符合当地和国家的电气规范。请勿尝试拆卸、维修或改装设备。
- 本产品设计用于在户外杆上安装。开始安装前请仔细阅读安装说明。未使用正确的硬件和配置或未遵循正确的操作步骤，可能对人员造成危险并导致系统损坏。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的方法是将电源适配器从电源插座中拔出。
- 为避免污染环境，请将设备与生活垃圾分开，并以安全的方式处置，例如在指定区域处置。请熟悉将设备妥善运送至所在地区指定收集点的相关程序。
- 本产品为 A 类产品。在居住环境中，本产品可能产生无线电干扰，此时用户可能需要采取适当的措施

**射频辐射暴露：** 本 MikroTik 设备符合欧盟针对非受控环境规定的辐射暴露限制。无论职业用户还是公众，本 MikroTik 设备在安装和操作时，与身体的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

按照以下简要步骤设置设备：

- 取下上盖（参见[取下上盖](./hardware/netbox-5-ax/#removing-upper-cover)）；
- 连接电源前，将天线连接到 SMA 接口（参见[天线使用](./hardware/netbox-5-ax/#antenna-usage)）；
- 打开底部盖板（参见[打开底部盖板](./hardware/netbox-5-ax/#opening-bottom-cover)）；
- 使用以太网线缆将设备连接到随附 PoE injector 的 data+power 端；
- 将 PoE injector 的 data 端连接到计算机；
- 将电源适配器连接到 PoE injector；
- 通过网页浏览器使用 **WebFig** 或 **WinBox** 工具配置设备，WinBox 下载地址：https://mt.lv/winbox。**提供多种配置方式以确保可访问性；**
- 打开 http://192.168.88.1 访问 **WebFig**；使用 **WinBox** 时，下载该工具，转到 **Neighbors** 选项卡，然后单击 MAC 地址。用户名为 “**admin**”，无密码（某些型号请查看贴纸上的用户和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在 “Downloads” 部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的 “**Files**” 菜单，然后重启设备；
- 将 RouterOS 软件更新到最新版本可确保获得最佳性能、稳定性和安全更新；
- 在 “Quick Set” 菜单中设置以下内容：选择国家/地区，以应用国家/地区法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## 供电 {#powering}

设备可通过以下方式供电：

以太网端口支持 Passive PoE 18-28 V DC ⎓。
设备在不接附件时最大功耗为 6W。在最大负载下，功耗可达 15W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 使用以太网线缆将设备连接到随附的 PoE 注入器，将其连接到 data+power 或 PoE-out 端口；
- 将 PoE 注入器的数据端连接到计算机；
- 将电源适配器连接到 PoE 注入器。

## 拆卸上盖 {#removing-upper-cover}

![NetBox 5 ax upper cover with numbered arrows at the release points](/img/2eda41655896d023.webp)

- 拆卸上盖时，按压两侧卡扣。
- 握住机身，将上盖向侧面拉出。组装时请勿在上盖或参考标记上做标记。

## 打开底盖 {#opening-bottom-cover}

- 打开底盖时，拧下锁定螺钉。
- 将底盖从设备机身轻轻拉出。

![NetBox 5 ax bottom cover with numbered arrows at the locking screw and the pull direction](/img/f16854c33d3acfab.webp)

![NetBox 5 ax bottom cover lifted open, numbered arrow 3](/img/11ca542b5f33e0e8.webp)

将其提升，但不要完全移除。

## 扩展槽和端口 {#extension-slots-and-ports}

- 千兆以太网端口，支持自动纠正直连/交叉网线（Auto MDI/X）。连接其他网络设备时，直连网线或交叉网线均可使用。
- USB type A 端口。
- 2 个外置 SMA 天线接头。
- 集成无线模块，工作于 5 GHz，支持 802.11a/n/ac/ax 协议。

## 安装 {#mounting}

NetBox 5 ax 专为户外使用而设计，可安装在立杆或 DIN 导轨上。安装时，请确保线缆接口朝下。
该设备的 IP 防护等级为 IP54。建议使用 Cat6 屏蔽线缆。
警告！安装和操作本设备时，设备与人体之间的最小距离应为 240 cm。在住宅环境中操作本设备可能产生无线电干扰。
*本设备的安装和配置应由具备资质的人员完成。*

### 立杆安装 {#mounting-on-the-pole}

包装内附带安装软管卡箍。

- 将软管卡箍穿过设备背面的开口，并将其固定到立杆上。
- 对齐并使用 PH2 螺丝刀拧紧软管卡箍螺钉进行固定。
- 设备应始终以顶部盖板朝上的方式放置。

![NetBox 5 ax on a pole with TOP and BOTTOM marked, detail of the mounting clamp screw](/img/165c32108e3b52e8.webp)

- 连接天线。
![NetBox 5 ax 安装在天线旁的立杆上，夹具和天线线缆处带有编号箭头](/img/906ecf02037cf996.webp)

- 天线不随设备提供，仅用于示意。

## 接地 {#grounding}

安装基础设施（铁塔和桅杆）必须正确接地。
请将所有松动的以太网线和天线线缆固定在立杆或桅杆上，距设备约 30cm 处，以免线缆的重量拉扯端口和连接器。

### 使用 DIN 导轨安装 {#mounting-using-din-rail}

![Back of the NetBox 5 ax with red arrows at the four screws of the DIN rail bracket](/img/9557df4fd23ac02e.webp)

使用 DIN 导轨安装时，请在包装中找到专用支架，并用四颗螺钉将其固定到设备背面。安装好支架后，即可将设备滑入 DIN 导轨。

## 正面状态 LED 行为 {#front-status-led-behavior}

LED 位于底部盖板下方。

![Drawing of the NetBox 5 ax bottom with the cover open, LED row outlined in red beside the Ethernet port](/img/ecec391ed34e87dd.webp)

RouterOS 允许按用户意愿配置每个 LED 的活动状态。可将 LED 配置为显示无线信号强度、在接口有流量活动时闪烁，以及许多其他选项。详情请参阅 [LEDs](./docs/hardware/leds/) 页面。
该设备的出厂默认配置：

![Status LED panel: numbered LEDs 1 to 8 labeled PWR, USR, ETH and four signal strength bars](/img/7c85a8cc68fc9a22.webp)

- 蓝色常亮 – 设备已通电。
- 绿色常亮 – 指示设备在启动进入不同模式时的状态，例如重置配置或为 Netinstall 工具启动设备。
- 绿色常亮 – 以太网端口处于活动状态。
- 4-8 个绿色常亮 – 由五个绿色 LED 组成的灯组，显示信号强度。

## 配置 {#configuration}

建议在 QuickSet 菜单中单击“Check for updates”按钮。将 RouterOS 软件更新到最新版本可确保获得最佳性能和稳定性。请确保已选择设备使用所在的国家/地区，以符合当地法规。
除本文档所述内容外，RouterOS 还包含许多配置选项。建议从以下地址开始了解各种可能性：https://mt.lv/help 如果无法建立 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，Internet 端口的所有访问均被阻止）。可向当地培训讲师寻求更多帮助，或自行成为讲师。https://mikrotik.com/training/about
为便于恢复，可引导设备进行重新安装，请参阅章节 。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 在启动期间按住此按钮，直到 LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置（总计 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开可开启 CAP 模式。设备现在将查找 CAPsMAN 服务器（总计 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（总计 15 秒）。
无论使用上述哪种选项，如果在设备通电前按下按钮，系统将加载备份 RouterBOOT 加载程序。可用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

- EU/US 开关电源 24 V DC ⎓，1.2 A，28.8 W。
- 软管卡箍 35/70 w4 A2 9 mm。
- 带屏蔽连接器的千兆 POE 注入器线缆（RBGPOE）。
- K-27 din-rail 支架安装套件。

## 天线使用 {#antenna-usage}

![Blue antenna cable with SMA connectors at both ends, coiled in a loop](/img/55046c863770027a.webp)

连接外部天线时，请使用 “Flex-guide”，该配件需单独购买。这是一根超低损耗、长 50cm 的 RPSMA 线缆，可实现出色的连接质量，适用于室内和室外环境，并具备优异的匹配与损耗指标。https://mikrotik.com/product/ACRPSMA
SMA 接口位于上盖下方，打开上盖即可接触（参见 [拆卸上盖](./hardware/netbox-5-ax/#removing-upper-cover)）。

请在设备关闭时连接和断开天线！

有关配置信息，请参阅 [无线接口](./docs/wireless/abgn/wireless-interface/)。

## 规格 {#specifications}

有关本产品的详细信息、规格、图片、下载和测试结果，请访问我们的网页：https://mikrotik.com/product/netbox_5_ax#fndtn-specifications

https://i.mt.lv/cdn/product_files/NetBox5ax_240425.pdf

L11UG-5HaxD-NB-US (USA) 在出厂时锁定 5170-5330MHz、5490-5730MHz 和 5735-5835MHz 频率。此锁定无法解除。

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
