---
title: "LDF 5-series"
slug: /ldf-5-series
source: https://manual.mikrotik.com/hardware/ldf-5-series
captured_at: '2026-12-21T07:33:13.116Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![LDF 5-series](/img/83cf6b346ad1683b.webp)

## [LDF 5 ac](https://mikrotik.com/product/ldf_5_ac) (RBLDFG-5acD)

LDF（Lite dish feed）是一种内置天线的室外无线系统，用于安装在卫星偏置天线（offset dish）上。

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，请了解电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计用于户外安装在杆上。开始安装前请仔细阅读安装说明。未使用正确的硬件和配置或未遵循正确的操作步骤，可能对人员造成危险并损坏系统。
- 仅使用制造商认可的电源和配件，这些可在本产品的原包装中找到。
- 将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 设备出现故障时，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。
- 本设备为 A 类设备。在住宅环境中，本产品可能造成无线电干扰，此时用户可能需要采取适当的措施。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 组装 {#assembly}

该设备兼容标准偏馈天线，这类天线常用于卫星电视。偏馈支架为通用型，直径 40 mm，LDF 可轻松放入其中。要将以太网线连接到 LDF 设备，请按以下步骤操作：

- 按图示组装所有组件。如果使用预制线缆，请在一侧剪开橡胶密封圈，以便将其套到线缆上。自行压接的线缆应在套上密封圈后再进行压接；
- 将以太网线连接到 LDF 上的以太网接口；
- 顺时针旋转，将外壳螺母安装到 LDF 主体上；
- 将橡胶密封圈滑入外壳螺母，然后顺时针旋转压紧螺母以密封防水接头。

![Drawing of the LDF 2 cable gland parts: Ethernet connector, housing nut, rubber seal and compression nut](/img/4697c94b5539fc15.webp)

## 安装到天线 {#assembling-on-dish}

请确保按右侧图片所示，将 LDF 设备安装到偏馈支架上的正确位置。设备朝上，面向天线。

![LDF 2 mounted on a satellite-style dish](/img/1a2a13170697f321.webp)

![LDF 2 unit on the mounting arm of a dish, facing the dish, with the cable attached](/img/28d101453837d87d.webp)

 天线盘将充当反射器，放大信号。请按左图所示，将组件放置并安装到立杆或墙面上。

## 安装 {#mounting}

该设备的 IP 防护等级为 IP54。
该设备专为户外使用而设计，请确保所有电缆开口朝下。使用 PoE 注入器和 Cat6 电缆。安装基础设施（塔架和桅杆）以及路由器本身必须正确接地。

*该设备的安装和配置应由具备资质的人员完成。*
*警告！安装和操作本设备时，设备与人体之间应保持至少 28 cm 的距离。在住宅环境中操作本设备可能导致无线电干扰。*

## 供电 {#powering}

设备接受来自无源 PoE 供电器的 10-28 V ⎓ DC 输入。设备不支持符合 IEEE802.3af 标准的 48 V 供电器。包装内附带 PoE 供电器。
最大功耗：

- LDF 5, 6 W;
- LDF 5 ac, 8 W.

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将以太网线从设备连接到 PoE 适配器的 PoE+DATA 端口；
- 将以太网线从本地网络 (LAN) 连接到 PoE 适配器；
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 快速入门 {#quickstart}

按照以下简要步骤设置设备：

- 使用以太网线缆将设备连接到随附 PoE 注入器的 data+power 端；
- 将 PoE 注入器的 data 端连接到计算机；
- 将电源适配器连接到 PoE 注入器；
- 使用网页浏览器通过 **WebFig** 配置设备，或从 [https://mt.lv/WinBox](https://mt.lv/WinBox) 获取 **WinBox** 工具进行配置；提供多种配置方式以确保可访问性；
- 打开 http://192.168.88.1 即可访问 **WebFig**；对于 **WinBox**，请下载该工具，进入 **Neighbors** 选项卡，然后单击 MAC 地址。用户名为“**admin**”，密码为空（某些型号请查看贴纸上的用户名和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择型号，并在“Downloads”部分找到所需软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件更新到最新版本可确保最佳性能、稳定性和安全更新；
- 在“Quick Set”菜单中设置以下内容：选择所在国家/地区，以应用该国家/地区的法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## 配置 {#configuration}

登录后，建议在 QuickSet 菜单中点击“Check for updates”按钮，因为将 RouterOS 软件更新到最新版本可确保最佳的性能和稳定性。对于无线型号，请确保已选择设备使用所在的国家/地区，以符合当地法规。
除本文档所述内容外，RouterOS 还包含许多配置选项。建议从这里开始熟悉各项功能：https://mt.lv/help 如果无法建立 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接设备的 MAC 地址（默认情况下，来自 Internet 端口的所有访问均被阻止）。
为便于恢复，可以引导设备进行重新安装，请参阅章节 。

## 扩展槽和端口 {#extension-slots-and-ports}

- 集成无线：
 LDF 5，5 GHz，802.11a/n；
 LDF 5 ac，5 GHz，802.11a/n/ac。

- 一个以太网端口，支持自动纠正交叉/直通网线（Auto MDI/X），因此可使用直通线或交叉线连接其他网络设备。

## 按钮和跳线 {#buttons-and-jumpers}

`reset` 按钮有三种功能：

- 在启动期间按住此按钮，直到 LED 开始闪烁，松开按钮即可重置 RouterOS 配置（总计 5 秒）；
- 继续按住 5 秒，LED 常亮，此时松开可开启 CAP 模式。设备将开始寻找 CAPsMAN 服务器（总计 10 秒）；
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 寻找 Netinstall 服务器（总计 15 秒）；
无论使用上述哪种方式，如果在设备通电之前按下按钮，系统将加载备份 RouterBOOT 引导程序。适用于 RouterBOOT 调试和恢复。

## 规格 {#specifications}

有关本产品的详细信息、规格、图片、下载和测试结果，请访问我们的网页：

- LDF 5 - https://mikrotik.com/product/rbldf_5nd
- LDF 5 ac - https://mikrotik.com/product/ldf_5_ac

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机 App 在现场配置路由器，或为 MikroTik 家庭接入点应用最基本的初始设置：

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 扫描二维码并选择所需操作系统。
- 安装并打开应用程序。
- 点击 Connect，通过无线网络与设备建立连接（请查看贴纸上的无线密码）。
- 用户名为“**admin**”，没有密码（部分型号请查看贴纸上的用户名和无线密码）。
- 选择 Quick Setup，应用程序将通过几个简单步骤引导完成所有基本配置设置。
- 高级菜单可用于完整配置所有必要的设置。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

| Model | FCC ID |
| --- | --- |
| LDF 5 | TV7LHG5NDM |
| LDF 5 ac | TV7LHG5ACD |

该设备已通过测试 a

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

并认定其符合 FCC Rules 第 15 部分中关于 Class A 数字设备的限值要求。这些限值旨在为商业安装环境中的有害干扰提供合理防护。

本设备产生、使用并可辐射射频能量，如未按说明书安装和使用，可能对无线电通信造成有害干扰。在居住区使用本设备很可能造成有害干扰，在此情况下，用户需自行承担费用纠正干扰。

FCC 警告：未经合规责任方明确批准的任何更改或改装都可能导致用户操作本设备的权限失效。
本设备符合 FCC 规则第 15 部分的规定。操作须满足以下两个条件：(1) 本设备不得产生有害干扰；(2) 本设备必须接受接收到的任何干扰，包括可能导致意外操作的干扰。
本设备及其天线不得与其他任何天线或发射器放置在同一位置，也不得与其协同运行。
**重要：射频辐射暴露。**
天线与职业使用者之间必须保持至少 20 cm 的距离，与公众之间必须保持至少 28 cm 的距离。在此类配置下，可满足 FCC 针对人群/非受控环境规定的辐射暴露限值。
**天线安装。警告：** 安装者有责任确保在美国（或适用 FCC 规则的地区）使用授权天线时，仅使用经本产品认证的天线。根据 FCC 规则 CFR47 第 15.204 部分的规定，明确禁止使用任何未经本产品认证的天线。安装者应根据国家/地区法规并按照天线类型配置天线的输出功率电平。带连接器的设备需要由专业人员安装，以确保符合健康与安全要求。
经批准的天线：

- MikroTik 双极化定向天线（9.0 dBi 和 16.0）；
- 短背射定向天线（21 dBi）；
- 抛物面天线（24.5 dBi 和 27.0 dBi）。

## OEM 声明 {#oem-statement}

本模块仅用于 OEM 安装。因此，OEM 集成商负责确保最终用户没有用于拆卸、安装或修改本模块的手册说明。本模块仅限于移动或固定应用中的安装。OEM 集成商可以使用增益等于或低于本文档所列天线增益的天线（有关此主题的更多信息，请参阅 47 CFR 第 15.204(c)(4) 段）。MikroTik OEM RF 模块符合 FCC 规则与条例第 15 部分的要求。
OEM 模块已获 FCC 认证，可与其他产品配合使用而无需进一步认证（依据 FCC 第 2.1091 节）。其他工作配置（包括涉及 47CFR 第 2.1093 段的便携式配置）以及不同的天线配置需要单独批准。OEM 必须遵守所有 47CFR 标签说明以及成品的要求。
未经 MikroTik 明确批准的更改或改装可能使 OEM 安装或操作该设备的权限失效。在声明最终产品符合 FCC 规则第 15 部分之前，OEM 必须测试其最终产品以符合无意辐射体要求（FCC 第 15.107 节和 15.109 节）。
**警告**：OEM 必须确保满足 FCC 标签要求。这包括在 OEM 外壳外部粘贴可见标签，标明适用于本产品的 MikroTik OEM RF 模块 FCC 标识符，以及上述任何其他必需的 FCC 声明。
本封闭设备符合 FCC 规则与条例 47CFR 第 15 C 段的规定。操作须满足以下两个条件：(1) 本设备不得产生有害干扰；(2) 本设备必须接受接收到的任何干扰，包括可能导致意外操作的干扰。
标签和文字信息的字体大小应足够大以便于阅读，并与设备及标签的尺寸相称。

## Innovation, Science and Economic Development Canada

| Model | IC |
| --- | --- |
| LDF 5 | 7442A-LHG5NDM |
| LDF 5 ac | 7442A-LHG5ACD |

本设备符合加拿大工业部免许可 RSS 标准。操作须满足以下两个条件：(1) 本设备不得产生干扰；(2) 本设备必须接受任何干扰，包括可能导致本设备意外操作的干扰。
本设备符合加拿大工业部适用于免许可无线电设备的 CNR。本设备的使用须满足以下两个条件：（1）本设备不得产生干扰，且（2）本设备用户必须接受所受到的任何无线电干扰，即使该干扰可能影响其正常运行。

本 A 类数字设备符合加拿大 ICES-003。

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

在 5150–5250 MHz 频段内工作的设备仅限室内使用，以减少对同信道移动卫星系统产生有害干扰的可能性。
还应告知用户，高功率雷达被分配为 5250-5350 MHz 和 5650-5850 MHz 频段的主要用户（即优先用户），且这些雷达可能对 LE-LAN 设备造成干扰和/或损坏。
在 5 150 至 5 250 MHz 频段内工作的设备仅限室内使用，以降低对使用相同信道的移动卫星系统造成有害干扰的风险。
还应告知用户，一方面，高功率雷达被指定为 5 250 至 5 350 MHz 和 5 650 至 5 850 MHz 频段的主要用户（即具有优先权）；另一方面，这些雷达可能对 RL-EL 设备造成干扰和/或损坏。

## UKCA Marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

| Частотный каналы | Мощность передатчика |
| --- | --- |
| 5150-5350 МГц, 5650-5850 МГц | ≤10 Вт |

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

本设备或装置可能不会造成有害干扰，并且。
本设备必须接受任何干扰，包括可能导致其非预期操作的干扰。

制造商：MikroTikls SIA，Brivibas gatve 214i，Riga，LV-1039，Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## 乌克兰国家通信与信息化监管委员会{#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

制造商：MikroTikls SIA，Brivibas gatve 214i，里加，拉脱维亚，LV1039。

Робоча частота (Максимальна вихідна потужність): 5150-5250 МГц (23 дБм), 5250-5350 МГц (20 дБм), 5470-5725 МГц (27 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

### CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Mikrotīkls SIA 特此声明，无线电设备类型 RouterBOARD 符合指令 2014/53/EU 的要求。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products

### 频段使用条款 {#frequency-bands-terms-of-use}

| 频率范围（适用于相应型号） | 使用信道 | 最大输出功率（EIRP） | 限制 |
| --- | --- | --- | --- |
| 5150-5250 MHz | 26 - 48 | 23 dBm | 仅限室内使用* |
| 5250-5350 MHz | 52 - 64 | 20 dBm | 仅限室内使用* |
| 5470-5725 MHz | 100 - 140 | 27 dBm | 在所有欧盟成员国使用不受限制 |

**客户有责任遵守当地国家法规，包括在法律允许的频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装！**

本 MikroTik 设备符合 ETSI 规定中 WLAN 最大发射功率限值。详细信息请参阅上文的《符合性声明》。 / This MikroTik device meets Maximum WLAN transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen WLAN- Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.
