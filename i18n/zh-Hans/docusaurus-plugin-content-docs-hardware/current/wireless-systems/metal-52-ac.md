---
title: "Metal 52 ac"
slug: /metal-52-ac
source: https://manual.mikrotik.com/hardware/metal-52-ac
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T23:52:51.719Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![Metal 52 ac](/img/fa3177f820e53e92.jpg)

## [Metal 52 ac](https://mikrotik.com/product/RBMetalG-52SHPacn) (RBMetalG-52SHPacn)

RBMetalG-52SHPacn Metal 出厂时已预装在室外机壳中，内置一个无线接口、一个 N-Male 天线接头和一个支持 MDI-X 自动检测的 10/100/1000 以太网接头。设备包装内附带 24 V 电源适配器、一个 PoE 注入器和两个安装环。提供多种型号（双频、单频、AP 和 CPE 版本）。

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，请了解与电路相关的危险，并熟悉防止事故的常规做法。
- 本产品的最终处置应遵循所有国家法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计用于户外安装在立杆上。开始安装前请仔细阅读安装说明。未使用正确的硬件和配置或未遵循正确的操作步骤，可能导致人员危险和系统损坏。
- 仅使用制造商批准且可在本产品原包装中找到的电源和配件。
- 将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 设备发生故障时，请断开其电源。最快的方法是拔下电源插座上的电源插头。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

- 将天线连接到 N-Male 连接器（请参阅 [天线使用](./hardware/metal-52-ac/#antenna-usage)）；
- 打开以太网端口的盖板（请参阅 [打开以太网盖板](./hardware/metal-52-ac/#opening-ethernet-cover)）；
- 将线缆穿过盖板并连接到以太网端口（请参阅 [打开以太网盖板](./hardware/metal-52-ac/#opening-ethernet-cover)）；
- 设备接受来自 PoE 注入器的 10-30 V Passive PoE 供电。随附的注入器应将“Data”端连接到 PC，“Data + Power”端口应使用所需长度的以太网线（不随附）连接到设备；
- 使用随附的橡胶绝缘套套在以太网线上，并将其推入机壳开口处，使开口紧密封闭；
- 使用以太网线将设备连接到随附 PoE 注入器的 Data + Power 端；
- 将 PoE 注入器的 Data 端连接到计算机；
- 将电源适配器连接到 PoE 注入器；
- 使用 Web 浏览器通过 **WebFig** 或 **WinBox** 工具（https://mt.lv/winbox）配置设备。**提供多种配置方式以确保可访问性；**
- 打开 http://192.168.88.1 访问 **WebFig**；对于 **WinBox**，请下载该工具，进入 **Neighbors** 选项卡，然后单击 MAC 地址。用户名为“**admin**”，无密码（或者对于某些型号，请查看贴纸上的用户和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件更新到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 在“Quick Set”菜单中设置以下内容：选择所在国家/地区，以应用该国家/地区的法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 扫描二维码并选择所需操作系统。
- 安装并打开应用程序。
- 默认情况下，IP 地址和用户名已预先填入。
- 单击 Connect，通过无线网络与设备建立连接。
- 选择 Quick setup，应用程序将通过几个简单步骤引导您完成所有基本配置设置。
- 高级菜单可用于完整配置所有必要设置。

## 供电 {#powering}

该设备可通过以太网端口供电（Passive PoE）。在最大负载下，该设备的功耗为 11 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 PoE+DATA 端口。
- 将本地网络 (LAN) 的以太网线连接到 PoE 适配器。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 配置 {#configuration}

RouterOS 除了本文档所述内容外，还包含许多配置选项。建议从这里开始熟悉各种可能性：https://mt.lv/help 如果无法建立 IP 连接，可以使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自互联网端口的所有访问均被阻止）。

## 安装 {#mounting}

设备应垂直安装，使以太网线缆朝下。

*该设备的安装和配置应由具备资质的人员完成。*

如果要将设备固定到立杆上，可以使用随附的安装环。设备随附两个安装环——将安装环穿过设备上提供的边缘标记引导至设备周围，并环绕在将要安装的立杆上。

可以使用电工胶带增加材料之间的摩擦力，将其缠绕在夹具和安装表面之间。这有助于将设备固定在位。包装中随附安装喉箍。

![Metal 52 ac antenna on a pole with two hose clamps, arrows at the clamps and cable](/img/a6b1a7f28ce9b084.webp)

- 将喉箍穿过设备背面的开口。
- 固定到立杆或桅杆上。
- 使用 PH2 螺丝刀对准并用喉箍螺丝固定。
设备放置时应使天线朝上。避免将松散的以太网线连接到以太网端口，应将线缆固定在墙壁或立杆上，以免线缆的重量拉扯端口。建议将以太网线固定在距设备小于 2 m 的位置。这可确保线缆不会因自身重量损坏端口，也不会脱落。

安装时，请确保线缆馈线朝下。
本设备的 IP 防护等级为 IP54。建议使用 Cat6 屏蔽线缆。
警告！本设备安装和运行时，设备与人体之间至少保持 20 cm 的距离。在住宅环境中运行本设备可能会造成无线电干扰。

## 打开以太网接口盖 {#opening-ethernet-cover}

![Metal 52 ac with the Ethernet cover opened](/img/3e5c964590f9b4e3.webp)

- 要打开盖子，松开两个紧固件的卡扣，盖子即可打开。
- 将以太网线穿过盖子开口处的橡胶密封圈。
- 在网线上压接 RJ-45 连接器，然后连接到以太网端口。

## 天线使用 {#antenna-usage}

将天线旋接到设备上的接头即可完成安装。

![Metal 52 ac antenna connector on the device](/img/27e497f2e7a39c3c.webp)

请在设备关闭时连接和断开天线！

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 启动时按住此按钮，直到 LED 灯开始闪烁，松开按钮即可重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开即可开启 CAP 模式。设备将开始查找 CAPsMAN 服务器（共 10 秒）。
- 或继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RBMetalG-52SHPacn 查找 Netinstall 服务器（共 15 秒）。
无论使用上述哪种方式，如果在设备通电前按住按钮，系统将加载备份 RouterBOOT 加载程序。可用于 RouterBOOT 调试和恢复。

## 规格 {#specifications}

有关本产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/RBMetalG-52SHPacn
RBMetalG-52SHPacn-US (USA) 在出厂时锁定在 2412-2462MHz、5170-5250MHz 和 5725-5835MHz 频率。此锁定无法移除。
RBMetalG-52SHPacn (International) 支持 2412-2484MHz 和 5150MHz-5875MHz 范围（具体频率范围可能受到国家/地区法规的限制）。

## 配件 {#accessories}

包装包含随设备附带的以下配件：

- EU/US 开关电源 24 V ⎓ 0.8A，19.2 W。
- 2.4Ghz/5Ghz 双频 OMNI 天线 6 dBi，N FEMALE 接口，灰色，PVC 外壳，长 285 mm。
- 千兆 PoE 注入器。
- 塑料扎带扣件 2 个。
- 喉箍 50 / 70 2 个。
- N-Male 转 N-Female 直角转接头。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

| Model | FCC ID |
| --- | --- |
| RBMetalG-52SHPacn | TV7MTLG52SHPN |

本设备已经过测试，确认符合

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

B 类数字设备的限值，依据 FCC 规则第 15 部分制定。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。
本设备会产生、使用并可能辐射射频能量，如未按照说明安装和使用，可能对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和开启设备来确定），则建议用户尝试采取以下措施之一来纠正干扰：

- 调整接收天线的方向或位置。
- 增大设备与接收机之间的距离。
- 将设备连接到与接收机所连电路不同的插座上。
- 咨询经销商或有经验的无线电/电视技术人员以获取帮助。
**FCC 警示：** 任何未经合规责任方明确批准的更改或修改，都可能使用户丧失操作本设备的权限。
本设备符合 FCC 规则第 15 部分。其操作须满足以下两个条件：（1）本设备不得造成有害干扰；（2）本设备必须接受所接收的任何干扰，包括可能导致意外操作的干扰。本设备及其天线不得与任何其他天线或发射器共址放置或结合使用。

**天线安装。警告：** 安装人员有责任确保：在美国（或适用 FCC 规则的地区）使用授权天线时，仅使用经该产品认证的天线。根据 FCC 规则 CFR47 part 15.204，严禁使用任何未经该产品认证的天线。安装人员应根据所在国家/地区的规定以及天线类型，配置天线的输出功率级别。带连接器的设备必须由专业人员安装，以确保符合健康与安全要求。
**经批准的 2.4 GHz 天线列表：**
• 24 dBi Dish DC 24-HD-PFIP
• 20 dBi Panel WLP-2450-20
• 17 dBi Sector SA 24-90-17-WB
• 15 dBi Omni Directional (pole) WL0-2450-15
• 13 dBi Omni Directional (hor. Polarization) HP, 0DH 24-13
**经批准的 5GHz 天线列表：**
• 8.5 dBi Omni MTI Wireless MT-482016NA
• 24 dBi Panel Pacific Wireless PA58-24
• 32 dBi Dish Pacific Wireless HDDA5W-32-DP
可使用与上述类型相同且增益更低的天线，以符合认证要求。

## Innovation, Science and Economic Development Canada

| Model | IC |
| --- | --- |
| RBMetalG-52SHPacn | 7442A-MG52SHPAC |

本设备符合 Industry Canada 免许可 RSS 标准。操作须满足以下两个条件：（1）本设备不得造成干扰；（2）本设备必须接受任何干扰，包括可能导致本设备非预期操作的干扰。
本设备符合加拿大工业部适用于免许可无线电设备的 CNR。本设备的使用须满足以下两个条件：（1）本设备不得产生干扰，且（2）本设备用户必须接受所受到的任何无线电干扰，即使该干扰可能影响其正常运行。

本 B 类数字设备符合加拿大 ICES-003 标准。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

在 5150–5250 MHz 频段内工作的设备仅限室内使用，以降低对同信道移动卫星系统产生有害干扰的可能性。

在 5 150 至 5 250 MHz 频段内工作的设备仅限室内使用，以降低对使用相同信道的移动卫星系统产生有害干扰的风险。

## UKCA marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

| Частотный диапазон | Мощность передатчика |
| --- | --- |
| 2400-2483.5 МГц, 5150-5350 МГц, 5650-5850 МГц | ≤100 мВт |

*Доступные частотные каналы могут различаться в зависимости от модели продукта и сертификации.

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

频率范围（最大输出功率）：2400-2483.5 MHz（30 dBm），5725-5850 MHz（30 dBm）。可用频道可能因型号和产品认证而异。

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

本设备的运行须满足以下两个条件：

- 该设备可能不会产生有害干扰，并且
- 该设备必须接受任何干扰，包括可能导致其非预期运行的干扰。
制造商：MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## 乌克兰国家通信与信息化监管委员会{#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

制造商：MikroTikls SIA，Brivibas gatve 214i，里加，拉脱维亚，LV1039。

Робоча частота (Максимальна вихідна потужність): 2400-2483.5 МГц (30 дБм), 5150-5250 МГц (23 дБм), 5250-5350 МГц (20 дБм), 5470-5725 МГц (27 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Mikrotīkls SIA 特此声明，无线电设备类型 RBMetalG-52SHPacn 符合指令 2014/53/EU。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products

### 频段使用条款 {#frequency-bands-terms-of-use}

| 频率范围（适用于相应型号） | 使用的信道 | 最大输出功率（EIRP） | 限制 |
| --- | --- | --- | --- |
| 2412-2472 MHz | 1 - 13 | 20 dBm | 在欧盟所有成员国使用不受任何限制 |
| 5150-5250 MHz | 26 - 48 | 23 dBm | 仅限室内使用* |
| 5250-5350 MHz | 52 - 64 | 20 dBm | 仅限室内使用* |
| 5470-5725 MHz | 100 - 140 | 27 dBm | 在欧盟所有成员国使用不受任何限制 |

**客户有责任遵守当地国家法规，包括在法律允许的频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装！**

本 MikroTik 设备符合 ETSI 规定中 WLAN 最大发射功率限值。详细信息请参阅上文的《符合性声明》。 / This MikroTik device meets Maximum WLAN transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen WLAN- Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.

![Read the instructions pictogram](/img/0561b3ba8c95a35c.webp)

本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。
