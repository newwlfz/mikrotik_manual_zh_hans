---
title: "SXTsq-series"
slug: /sxtsq-series
source: https://manual.mikrotik.com/hardware/sxtsq-series
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-20T00:21:49.328Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![SXTsq Lite5](/img/cc76e9d8f812a4f3.webp)

## [SXTsq 5 High Power](https://mikrotik.com/product/sxtsq_5_high_power) (RBSXTsq5HPnD)

SXTsq 是一款内置定向天线的室外无线路由器。可用作 CPE，或用于点对点链路（在点对点场景中作为单客户端 AP 使用时，请将 RouterOS 无线模式设为“bridge”）。系列产品列表：
**SXTsq Lite2**
**SXTsq Lite5**
**SXTsq 5 ac**
**SXTsq 5 High Power**

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，请了解与电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家法律法规。
- 将接入点安装到任何墙面的所有安装方法均须获得当地主管部门的认可。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计为安装在室外的立杆上。开始安装前请仔细阅读安装说明。未使用正确的硬件和配置，或未遵循正确的操作步骤，可能导致人员处于危险境地并损坏系统。
- 仅使用制造商认可的电源和配件，这些均可在本产品的原包装中找到。
- 将系统连接到电源之前，请阅读安装说明。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 设备发生故障时，请断开其电源。最快的断开方式是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家法规，包括在合法频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员进行安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

- 打开以太网门。
- 使用以太网线将设备连接到随附的 PoE 供电器上的数据+供电端；
- 将 PoE 供电器的数据端连接到计算机；
- 将电源适配器连接到 PoE 供电器；
- 通过 **WebFig** 使用网页浏览器，或使用 https://mt.lv/winbox 处的 **WinBox** 工具配置设备。**提供多种配置方式以确保可访问性；**
- 打开 http://192.168.88.1 即可访问 **WebFig**；对于 **WinBox**，请下载该工具，转到 **Neighbors** 选项卡，然后单击 MAC 地址。用户名为“**admin**”，无密码（对于某些型号，请查看贴纸上的用户和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，然后在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件更新到最新版本可确保获得最佳性能、稳定性和安全更新；
- 在“Quick Set”菜单中设置以下内容：选择您所在的国家/地区，以应用国家/地区法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

![MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 扫描二维码并选择所需操作系统。
- 安装并打开应用程序。
- 默认情况下，IP 地址和用户名已预先填入。
- 点击 Connect，通过无线网络建立与设备的连接。
- 选择 Quick setup，应用程序将通过几个简单步骤引导你完成所有基本配置设置。
- 可使用高级菜单全面配置所有必要设置。

## 配置 {#configuration}

该设备预配置为无线客户端（CPE）。只需选择要连接的 AP 并设置设备密码。可在默认加载的 quickSET 选项卡中执行此操作。如果无法通过 IP 连接，可使用 WinBox 连接到设备的 MAC 地址。
如需从网络启动设备（例如使用 MikroTik Netinstall），请在设备启动时按住 RESET 按钮，直到 LED 灯熄灭，然后设备将开始查找 Netinstall 服务器。
有关使用 RouterOS 和连接此设备的更多信息，请参阅文档：https://mt.lv/help## 安装

该设备的 IP 防护等级为 IP54。户外安装时，请确保所有电缆开口朝下。建议使用 POE 注入器并正确接地。安装和使用该设备时，请注意最大允许暴露（MPE）安全距离：辐射器与身体之间至少保持 20 cm。

设备附带一个金属安装环，可用于设备背面的三个安装槽之一。

- 使用十字螺丝刀松开金属安装环。
- 将其一端滑入三个安装槽中最方便的一个。
- 将设备放置到待安装的立杆上。
- 将安装环的松脱端滑回其闭合锁扣，并用螺丝刀拧紧。
- 随附的安装环可安装于直径 3-7 cm 的立杆上。

建议使用扎带将以太网线缆固定在杆上，与设备的距离约为 30 cm。
作为额外选项，可使用“quickMOUNT-X”——便于调节的安装支架，可单独购买。产品网页：https://mikrotik.com/product/qm_x

![Mounting bracket](/img/8f9318498c6d2b23.webp)

![Mounting bracket adjustment](/img/ea498c8ab83d7423.webp)

 专为 SQ 系列设计，支持在杆上进行垂直和水平调节。

## 供电 {#powering}

SQ 系列仅接受无源 PoE 注入器提供的 DC ⎓ 电源（随附一个电源和一个 PoE 注入器）
**SXTsq Lite2** 接受 10-30 V DC ⎓，最大负载下功耗为 5 W。
**SXTsq Lite5** 接受 10-30 V DC ⎓，最大负载下功耗为 6 W。
**SXTsq 5 ac** 接受 10-28 V DC ⎓，最大负载下功耗为 7 W。
**SXTsq 5 High Power** 接受 10-28 V DC ⎓，最大负载下功耗为 7 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 PoE+DATA 端口。
- 将本地网络 (LAN) 的以太网线连接到 PoE 适配器。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 扩展槽和端口 {#extension-slots-and-ports}

- 1 个 10/100 Mbit 以太网接口（**SXTsq 5 ac –** 千兆以太网），支持自动交叉/直通线缆校正（Auto MDI/X），因此可使用直通线或交叉线连接其他网络设备。
- 1 个集成无线接口：
- **SXTsq Lite22.4 GHz，802.11b/g/n，天线增益 10 dBi。**
- **SXTsq Lite55 GHz，802.11a/n，天线增益 16 dBi。**
- **SXTsq 5 ac5 GHz，802.11a/n/ac，天线增益 16 dBi。**
- **SXTsq 5 High Power5 GHz，802.11a/n，天线增益 16 dBi。**

## 按钮和跳线 {#buttons-and-jumpers}

routerBOOT 复位按钮具有以下功能。按住按钮并接通电源，然后：

- 当绿色 LED 开始闪烁时松开按钮，将 RouterOS 配置重置为默认值。
- 当 LED 变为绿色常亮时松开按钮，清除所有配置和默认设置。
- 当 LED 熄灭后（约 20 秒）松开按钮，使设备查找 Netinstall 服务器（通过网络重新安装 RouterOS 时需要）。
无论使用上述哪种选项，如果在设备通电前按下按钮，系统将加载备份 RouterBOOT 加载器。适用于 RouterBOOT 调试和恢复。

## 接地 {#grounding}

设备带有接地连接（标记为 ⏚），应将其连接到设备所在塔架或建筑物的接地装置。这样做可大幅降低静电放电和雷击造成损坏的风险。

## 配件 {#accessories}

包装包含随设备附带的以下配件：

- EU/US 开关电源 24V DC ⎓，0.38 A，9 W，线缆：1.5 m。
- SUS304 喉箍（Phillips 型；夹紧直径范围 30-70 mm）。
- 带屏蔽连接器的 POE 注入器/千兆 POE 注入器。

## 规格 {#specifications}

如需了解 SQ 系列产品的更多信息、规格、图片、下载和测试结果，请访问以下网页：
**SXTsq Lite2** https://mikrotik.com/product/sxtsq_lite2
**SXTsq Lite5** https://mikrotik.com/product/RBSXTsq5nD
**SXTsq 5 ac** https://mikrotik.com/product/sxtsq_5_ac
**SXTsq 5 High Power** https://mikrotik.com/product/sxtsq_5_high_power

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

| Model | FCC ID |
| --- | --- |
| SXTsq Lite5 | TV7LHG5NDM |
| SXTsq 5 | TV7LHG5HPND |
| SXTsq 5 ac | TV7LHG5ACD |
| SXTsq Lite2 | TV7SXTSQ-2ND |

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。

![FCC compliance badge](/img/ce6fc3eb10b9a1e6.webp)

本设备会产生、使用并可能辐射射频能量，如果未按说明安装和使用，可能会对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和开启设备来判断），建议用户尝试采取以下措施之一来纠正干扰：

- 调整接收天线的方向或位置。
- 增大设备与接收器之间的间距。
- 将设备连接到与接收器所接电路不同的插座上。
- 咨询经销商或有经验的无线电／电视技术人员以寻求帮助。

FCC 警告：未经合规负责方明确批准的任何变更或修改，均可能导致用户失去操作本设备的权限。
本设备符合 FCC 规则第 15 部分的规定。操作需满足以下两个条件：（1）本设备不得产生有害干扰；（2）本设备必须接受任何接收到的干扰，包括可能导致意外操作的干扰。本设备及其天线不得与任何其他天线或发射器置于同一位置，也不得与其共同运行。
**重要：射频辐射暴露。**
本设备符合 FCC 针对非受控环境规定的射频辐射暴露限值。安装和操作本设备时，辐射器与身体任何部位之间应保持至少 20 cm 的距离。

## Innovation, Science and Economic Development Canada

| Model | IC |
| --- | --- |
| SXTsq Lite5 | 7442A-LHG5NDM |
| SXTsq 5 | 7442A-LHG5HPND |
| SXTsq 5 ac | 7442A-LHG5ACD |
| SXTsq Lite2 | 7442A-SXTSQ2ND |

本设备符合 Industry Canada 免许可 RSS 标准。操作须满足以下两个条件：（1）本设备不得造成干扰；（2）本设备必须接受任何干扰，包括可能导致本设备非预期操作的干扰。
本设备符合加拿大工业部适用于免许可无线电设备的 CNR。本设备的使用须满足以下两个条件：（1）本设备不得产生干扰，且（2）本设备用户必须接受所受到的任何无线电干扰，即使该干扰可能影响其正常运行。

**重要提示：射频辐射暴露。**
本设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和使用本设备时，辐射体与身体任何部位之间应保持至少 20 cm 的距离。
本设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和使用本设备时，辐射体与身体任何部位之间应保持至少 20 cm 的距离。

本 B 类数字设备符合加拿大 ICES-003 标准。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

## UKCA marking

![UKCA compliance badge](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

| Частотный диапазон | Мощность передатчика |
| --- | --- |
| 2400-2483.5 МГц, 5150-5350 МГц, 5650-5850 МГц | ≤100 мВт |

*Доступные частотные каналы могут различаться в зависимости от модели продукта и сертификации.

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечаются знаком EAC, как показано ниже:

![EAC compliance badge](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

频率范围（最大输出功率）：2400-2483.5 MHz（20 dBm），5725-5850 MHz（30 dBm）。可用频率信道可能因型号和产品认证而异。

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

本设备的运行须满足以下两个条件：

- 本设备或装置可能不会造成有害干扰，并且。
- 本设备必须接受任何干扰，包括可能导致其非预期运行的干扰。

制造商：MikroTikls SIA，Brivibas gatve 214i，Riga，LV-1039，Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## 乌克兰国家通信与信息化监管委员会{#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

制造商：MikroTikls SIA，Brivibas gatve 214i，里加，拉脱维亚，LV1039。

Робоча частота (Максимальна вихідна потужність): 2400-2485.3 МГц (20 дБм), 5150-5250 МГц (23 дБм), 5250-5350 МГц (20 дБм), 5470-5725 МГц (27 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Mikrotīkls SIA 特此声明，无线电设备类型 RouterBOARD 符合指令 2014/53/EU 的要求。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products

### 频段使用条款 {#frequency-bands-terms-of-use}

| **频率范围（适用于相应型号）** | **使用的信道** | **最大输出功率（EIRP）** | **限制** |
| --- | --- | --- | --- |
| 2412-2472 MHz | 1 - 13 | 20 dBm | 在所有欧盟成员国使用不受任何限制 |
| 5150-5250 MHz | 26 - 48 | 23 dBm | 仅限室内使用* |
| 5250-5350 MHz | 52 - 64 | 20 dBm | 仅限室内使用* |
| 5470-5725 MHz | 100 - 140 | 27 dBm | 在所有欧盟成员国使用不受任何限制 |

**客户有责任遵守当地国家法规，包括在法律允许的频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装！**

本 MikroTik 设备符合 ETSI 规定中 WLAN 最大发射功率限值。详细信息请参阅上文的《符合性声明》。 / This MikroTik device meets Maximum WLAN transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen WLAN- Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.
