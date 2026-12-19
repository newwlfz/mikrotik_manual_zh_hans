---
title: "wsAP ac lite"
slug: /wsap-ac-lite
source: https://manual.mikrotik.com/hardware/wsap-ac-lite
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T18:59:40.157Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/wsap-ac-lite-3f9a145be3a31603c0b3f520a35e5d55.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![wsAP ac lite](/img/a9c85afd7f002e42.webp)

## [wsAP ac lite](https://mikrotik.com/product/wsap_ac_lite) (RBwsAP-5Hac2nD)

wsAP 是墙面插座式无线接入点。它已完成配置，只需连接网线即可开始使用无线网络。请设置密码以保护设备。完整规格和宣传册请参阅 [wsAP ac lite 产品页面](https://mikrotik.com/product/wsap_ac_lite)。
与任何 MikroTik 无线接入点一样，也可以使用 CAPsMAN 无线接入点管理服务器进行管理。此时，所有配置均在 CAPsMAN 中完成。关于如何将该设备设置为受管 CAP，请参阅[按钮和跳线](./hardware/wsap-ac-lite/#buttons-and-jumpers)。

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，应了解电气电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应按照所有国家法律和法规处理。
- 设备的安装必须符合当地和国家的电气规范。
- 本设备设计用于机架安装。开始安装前请仔细阅读安装说明。使用错误的硬件或未遵循正确的操作步骤，可能导致人员处于危险境地并损坏系统。
- 本产品设计用于室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商批准且可在本产品原包装中找到的电源和附件。
- 将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的方法是拔下电源插座上的电源插头。
- 用户有责任遵守当地国家法规，包括在合法频率信道内操作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 安装 {#mounting}

将设备安装在已铺设以太网布线的标准电气墙盒上。随附的安装板适配大多数全球通用的墙盒标准。将壁挂安装板对准墙盒上方，并使用最适合墙盒螺孔的螺钉进行固定。安装板就位后，将所需线缆插入 wsAP 设备，然后把设备挂到安装板的挂钩上并略微向下拉，使其固定到位。

## 供电 {#powering}

该设备仅支持通过 E1 端口以 PoE 供电，因此必须使用无源 PoE 注入器（未随附），或确保交换机支持无源或 802.3af/at PoE 输出。最大负载下的功耗可达 8 W。

## 快速入门 {#quickstart}

- 确保 Internet 服务提供商（ISP）允许硬件变更并自动分配 IP 地址；
- 将 ISP 线缆连接到 E1 端口；
- 通过除 E1 以外的任意端口或无线网络“MikroTik-...”连接到设备（请查看贴纸上的无线密码）；
- 使用移动应用程序建立连接。或者，在网页浏览器中使用 WebFig，或使用 https://mt.lv/winbox 上的“WinBox”配置工具。**提供多种配置方法以确保可访问性；**
- 在所选工具中使用默认 IP 地址 192.168.88.1 开始配置。如果该 IP 地址不可用，请使用 WinBox 并选择“Neighbors”选项卡查找设备；
- 继续使用 MAC 地址进行连接。用户名为“admin”，没有密码（对于某些型号，请查看贴纸上的用户密码和无线密码）；
- 选择“Check for updates”按钮，将 RouterOS 更新到最新版本；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 在“QuickSet”菜单中设置以下内容：选择您的国家/地区，以应用国家/地区法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

E3 端口支持 PoE 输出，因此可以从该端口为 IP 电话供电。E3 会自动检测所连接的设备是否支持 PoE 输入，因此也可以安全地连接不支持 PoE 供电的设备。

## 配置 {#configuration}

默认情况下，设备配置为无线接入点，第一个以太网端口（E1）配置为 DHCP Client，E2 / E3 接口与无线接口桥接在一起。网桥接口上已配置 DHCP Server。RJ11 电话端口仅为无源直通，用于将线路连接到设备背面，并将 RJ11 兼容电话连接到设备正面，以便更好地管理线缆。

RouterOS 除本文档所述内容外还包含许多配置选项。有关概览，请参阅 [RouterOS 文档](https://mt.lv/help)。如果没有可用的 IP 连接，请使用 **WinBox** 工具 (https://mt.lv/winbox) 从 LAN 侧连接到设备的 MAC 地址。默认情况下，来自 Internet 端口的所有访问均被阻止。

如需恢复，请从网络引导设备，参见[复位按钮](./hardware/wsap-ac-lite/#reset-button)。

## 扩展槽和端口 {#extension-slots-and-ports}

- 三个 RJ45 以太网端口，支持自动交叉/直通线缆校正（Auto MDI/X），因此可使用直通线或交叉线连接其他网络设备。E3 端口可通过被动式 PoE 和 802.3af/at PoE 为另一台 RouterBOARD 设备供电。使用低于 30 V 为本设备供电时，最大输出电流为 500 mA；使用高于 30 V 时，为 420 mA。
- 两个直接连通（直通）的 RJ11 端口。
- 一个 USB Type A 接口，5 V 时最大输出 0.5 A。
- 集成无线模块，支持 AP/CPE/P2P/Repeater 模式。

## 按钮和跳线 {#buttons-and-jumpers}

### 复位按钮 {#reset-button}

`reset` 按钮有三种功能：

- 在启动期间按住此按钮，直到绿色 LED 指示灯开始闪烁，然后松开按钮以重置 RouterOS 配置。
- 继续按住复位按钮，直到 LED 变为常亮，然后松开以启用 CAP 模式。设备随后将开始搜索 CAPsMAN 服务器。
- 如需使用 [Netinstall](./docs/getting-started/installation-and-upgrade/netinstall/) 工具重新安装 RouterOS，请将设备进入 BOOTP 模式。提供两种 booter 选项：**Regular Booter** 和 **Backup Booter**。建议验证这两个选项，以防其中一个无法工作。
  - **Regular Booter:** 要进入 etherboot 模式，请在设备通电并等待 1–2 秒后按下 **Reset** 按钮。
  - **Backup Booter:** 关闭设备电源。按住 **Reset** 按钮，然后给设备通电。等待 **LED** 序列（闪烁 → 常亮 → 熄灭），然后松开按钮。设备将启动进入 **BOOTP** 模式，准备好使用 **Netinstall** 重新安装 RouterOS。具体取决于型号，这可能会通过 **USR, USER, System** 或 **ACT** LED 指示，或通过 SFP 端口 LED 指示。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

## 模式按钮 {#mode-button}

mode 按钮的操作可以通过 RouterOS 软件进行配置，以执行任意用户提供的 RouterOS 脚本。也可以禁用该按钮。默认情况下，该按钮将运行一个脚本，用于关闭所有 LED 灯。在连接所有设备之后、将设备安装到墙上之前，这一功能很有用。

## LED indicators

设备上有八个 LED 灯，可以在 RouterOS 软件中进行控制，也可以将其全部禁用。

- 5G 和 2G 指示 5 GHz 和 2 GHz 无线接口上的无线活动。
- E1、E2 和 E3 指示相应以太网端口的端口活动。
- 当路由器通过 E1 端口供电时，电源 LED 点亮。
- 用户 LED 可以通过 RouterOS 进行配置。

## 规格 {#specifications}

| Parameter | Value |
| --- | --- |
| **Product code** | RBwsAP-5Hac2nD |
| **Architecture** | MIPSBE |
| **CPU** | QCA9531, 1 core, 650 MHz |
| **Switch chip model** | QCA9531 |
| **Operating system** | RouterOS, license 4 |
| **RAM** | 64 MB |
| **Storage** | 16 MB FLASH |
| **MTBF** | Approximately 100'000 hours at 25 °C |
| **Wi-Fi speed** | AC750 |
| **Wireless 2.4 GHz** | 802.11b/g/n, 2x2, 1.5 dBi, Wi-Fi 4, 300 Mbit/s |
| **Wireless 5 GHz** | 802.11a/n/ac, 1x1, 3 dBi, Wi-Fi 5, 433 Mbit/s |
| **Ethernet** | 3 × 10/100 |
| **USB** | 1, USB type A |
| **DC inputs** | 1 (PoE-IN) |
| **PoE in** | 802.3af/at |
| **PoE in voltage** | 18-57 V |
| **PoE-out ports** | Ether3 |
| **PoE-out** | Passive PoE |
| **PoE-out max current** | 420 mA |
| **Max USB current** | 0.5 A |
| **Max power consumption** | 20 W |
| **Max power consumption without attachments** | 6 W |
| **Cooling type** | Passive |
| **Dimensions** | 112 × 126 × 30 mm |
| **Operating temperature** | -40 °C to +60 °C |
| **IP rating** | IP20 |
| **Mode button** | Yes |
| **Certification** | CE, FCC, IC, EAC, ROHS |

有关该产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/wsap_ac_lite

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## 注意 {#notice}

- 5.470-5.725 GHz 频段不允许用于商业用途。
- 如果 WLAN 设备的工作范围与上述规定不同，则必须对终端用户设备应用制造商或供应商提供的定制固件版本，并且必须防止终端用户重新配置。
- 用于室外时，终端用户需要获得 NTRA 的批准或许可。
- 任何设备的数据手册均可在制造商的官方网站上获取。
- 序列号末尾带有字母“EG”的产品，其无线频率范围限制为 2.400-2.4835 GHz，TX 功率限制为 20 dBm（EIRP）。
- 序列号末尾带有字母“EG”的产品，其无线频率范围限制为 5.150-5.250 GHz，TX 功率限制为 23 dBm（EIRP）。
- 序列号末尾带有字母“EG”的产品，其无线频率范围限制为 5.250-5.350 GHz，TX 功率限制为 20 dBm（EIRP）。

设备必须对终端用户设备应用锁定软件包（来自制造商的固件版本），以防止终端用户重新配置。产品标注有国家代码“-EG”。将设备更新到最新版本，以确保符合当地监管机构的规定。终端用户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。

## Federal Communication Commission Interference Statement

**FCC ID:** TV7WSAP5HAC2ND
![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。
本设备会产生、使用并可能辐射射频能量，如果未按说明安装和使用，可能会对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和开启设备来判断），建议用户尝试采取以下措施之一来纠正干扰：

- 调整接收天线的方向或位置。
- 增大设备与接收器之间的间距。
- 将设备连接到与接收器所接电路不同的插座上。
- 咨询经销商或有经验的无线电／电视技术人员以寻求帮助。

**FCC 警告：** 任何未经合规责任方明确批准的变更或修改，均可能导致用户无权操作本设备。
本设备符合 FCC 规则 Part 15 的规定。操作须满足以下两个条件：（1）本设备不得造成有害干扰；（2）本设备必须接受任何接收到的干扰，包括可能导致非预期操作的干扰。本设备及其天线不得与其他任何天线或发射器共址或联合运行。

**重要：射频辐射暴露。**

本设备符合 FCC 针对非受控环境规定的射频辐射暴露限值。安装和操作本设备时，辐射器与身体任何部位之间的最小距离应为 20 cm。

天线安装。警告：安装人员有责任确保在美国（或适用 FCC 规则的地方）使用授权天线时，仅使用随产品认证的天线。根据 FCC 规则 CFR47 part 15.204，严禁使用任何未经产品认证的天线。安装人员应根据国家/地区法规并按照天线类型配置天线的输出功率级别。带有连接器的设备需要专业安装，以确保符合健康与安全要求。

## Innovation, Science and Economic Development Canada

**IC:** 7442A-WSAP5HAC2ND
本设备符合加拿大工业部免许可 RSS 标准。操作须符合以下两个条件：(1) 本设备不得产生干扰；(2) 本设备必须承受任何干扰，包括可能导致设备运行异常的干扰。
Le présent appareil est conforme aux CNR d'Industrie Canada applicables aux appareils radio exempts de licence. L'exploitation est autorisée aux deux conditions suivantes : (1) l'appareil ne doit pas produire de brouillage, et (2) l'utilisateur de l'appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d'en compromettre le fonctionnement.

本 B 类数字设备符合加拿大 ICES-003 标准。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

在 5150–5250 MHz 频段内工作的设备仅限室内使用，以降低对同信道移动卫星系统产生有害干扰的可能性。

在 5 150 至 5 250 MHz 频段内工作的设备仅限室内使用，以降低对使用相同信道的移动卫星系统产生有害干扰的风险。

**重要：射频辐射暴露。**

本设备符合 IC 针对非受控环境所规定的辐射暴露限值。安装和使用本设备时，辐射器与身体任何部位之间应保持至少 20 cm 的距离。
本设备符合 IC 针对非受控环境所规定的辐射暴露限值。安装和使用本设备时，辐射器与身体任何部位之间应保持至少 20 cm 的距离。

## UKCA Marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

| Частотный каналы | Мощность передатчика |
| --- | --- |
| 2400-2483.5 МГц, 5150-5350 МГц, 5650-5850 МГц | ≤10 Вт |

*Доступные частотные каналы могут различаться в зависимости от модели продукта и сертификации.

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

频率范围（最大输出功率）：2400-2483.5 MHz（30 dBm），5725-5850 MHz（30 dBm）。可用频道可能因型号和产品认证而异。

本设备的运行须满足以下两个条件：

本设备或装置可能不会造成有害干扰，并且。
本设备必须接受任何干扰，包括可能导致其非预期操作的干扰。

制造商：MikroTikls SIA，Brivibas gatve 214i，Riga，LV-1039，Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## 乌克兰国家通信与信息化监管委员会{#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

制造商：MikroTikls SIA，Brivibas gatve 214i，里加，拉脱维亚，LV1039。

Робоча частота (Максимальна вихідна потужність): 2400-2483.5 МГц (20 дБм), 5150-5250 МГц (23 дБм), 5250-5350 МГц (20 дБм), 5470-5725 МГц (27 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Mikrotīkls SIA 特此声明，无线电设备型号 RB962UiGS-5HacT2HnT 符合 Directive 2014/53/EU 的要求。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products

### 频段使用条款 {#frequency-bands-terms-of-use}

| **频率范围（适用于相应型号）** | **使用的信道** | **最大输出功率（EIRP）** | **限制** |
| --- | --- | --- | --- |
| 2400-2483.5 MHz | 1 - 13 | 20 dBm | 在所有欧盟成员国使用不受任何限制 |
| 5150-5250 MHz | 26 - 48 | 23 dBm | 仅限室内使用* |
| 5250-5350 MHz | 52 - 64 | 20 dBm | 仅限室内使用* |
| 5470-5725 MHz | 100 - 140 | 27 dBm | 在所有欧盟成员国使用不受任何限制 |

**客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。**

:::warning
本 MikroTik 设备符合 ETSI 法规规定的最大 WLAN 发射功率限值。详细信息请参阅上方的符合性声明。 / This MikroTik device meets Maximum WLAN transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen WLAN Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.

![Read the instructions pictogram](/img/0561b3ba8c95a35c.webp)

本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内工作时仅限于室内使用。 / The WLAN function for this device is restricted to indoor use only when operating in the 5150 to 5350 MHz frequency range. / Die WLAN-Funktion dieses Geräts ist nur für die Verwendung in Innenräumen im Frequenzbereich 5150 bis 5350 MHz beschränkt. / La fonction WLAN de cet appareil est limitée à une utilisation en intérieur uniquement lorsqu'il fonctionne dans la gamme de fréquences 5150 à 5350 MHz. / La funzione WLAN per questo dispositivo è limitata all'uso interno solo quando si opera nella gamma di frequenza da 5150 a 5350 MHz. / La función WLAN para este dispositivo está restringida al uso en interiores solo cuando se opera en el rango de frecuencia de 5150 a 5350 MHz. / Функция WLAN для этого устройства ограничена использованием внутри помещения только при работе в диапазоне частот от 5150 до 5350 МГц.
:::
