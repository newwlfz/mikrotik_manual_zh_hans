---
title: "hAP ac lite TC"
slug: /hap-ac-lite-tc
source: https://manual.mikrotik.com/hardware/hap-ac-lite-tc
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T17:59:39.669Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

本指南可下载为 <a href="/assets/files/hap-ac-lite-tc-3927676c98141e2438f64896790d8395.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![hAP ac lite TC](/img/ae778f17923632db.jpg)

## [hAP ac lite TC](https://mikrotik.com/product/RB952Ui-5ac2nD-TC) (RB952Ui-5ac2nD-TC)

hAP ac lite TC 是一款简单的家用无线接入点。出厂已完成配置，只需插入网线即可开始使用无线网络。请按照以下步骤设置密码以保护设备。完整规格和产品手册请参阅 [hAP ac lite TC 产品页面](https://mikrotik.com/product/RB952Ui-5ac2nD-TC)。

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作前，应了解电路相关危险，并熟悉防止事故的标准操作规范。
- 本产品的最终处置应遵循所有国家法律法规。
- 设备安装必须符合当地和国家电气规范。
- 本设备设计用于安装到机架中。开始安装前，请仔细阅读安装说明。未使用正确硬件或未遵循正确步骤，可能对人员造成危险并损坏系统。
- 本产品设计用于室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商认可且可在本产品原包装中找到的电源和附件。
- 将系统连接到电源前，请阅读安装说明。
- 无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，操作风险由您自行承担！
- 设备发生故障时，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

确保您的 ISP 允许硬件变更并自动分配 IP 地址，然后按以下步骤操作：

- 确保您的互联网服务提供商（ISP）允许硬件变更并自动分配 IP 地址；
- 将 ISP 线缆连接到 Ethernet1 端口；
- 将设备连接到电源；
- 通过除 Ethernet1 以外的任意端口或无线网络“MikroTik-...”连接到设备（请务必查看标签上的无线密码）；
- 使用移动应用程序建立连接。或者，在网页浏览器中使用 WebFig，或使用位于 https://mt.lv/winbox 的“WinBox”配置工具。**提供多种配置方式以确保可访问性；**
- 在所选工具中使用默认 IP 地址 192.168.88.1 开始配置。如果该 IP 地址不可用，请使用 WinBox 并选择“Neighbors”选项卡查找设备；
- 使用 MAC 地址继续连接。用户名为“admin”，密码为空（对于某些型号，请查看标签上的用户名和无线密码）；
- 选择“Check for updates”按钮，将 RouterOS 更新到最新版本；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保最佳性能、稳定性和安全更新；
- 在“QuickSet”菜单中设置以下内容：选择您所在的国家/地区，以应用国家/地区法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 扫描二维码并选择你需要的操作系统。
- 安装并打开应用程序。
- 默认情况下，IP 地址和用户名已预先填入。
- 选择 **Connect**，通过无线网络与设备建立连接。
- 选择 Quick setup，应用程序将通过几个简单步骤引导你完成所有基本配置设置。
- 高级菜单可用于完整配置所有必要设置。

## 供电 {#powering}

设备可由电源插孔或第一个以太网端口（Passive PoE）供电：

- 直接输入电源插孔（外径 5.5 mm、内径 2 mm，母头，中心插针为正极）支持 10-30 V DC。
- 第一个以太网端口支持无源 PoE 供电，支持 12-30 V DC。
最大负载下功耗可达 5 W。
Ether5 端口支持 PoE 输出，可为其他 RouterBOARD 设备供电。该端口具有自动检测功能，因此可连接笔记本电脑及其他非 PoE 设备而不会损坏设备。Ether5 的 PoE 输出电压比输入电压低约 2 V，最大支持 0.58 A（因此随附的 24 V PSU 将为 Ether5 PoE 端口提供 22 V/0.58 A 的输出）。

## 配置 {#configuration}

登录后，在 QuickSet 菜单中选择“Check for updates”按钮。将 RouterOS 更新到最新版本可获得最佳性能和稳定性。

对于无线型号，请确保已选择设备使用所在的国家/地区，以符合当地法规。

除本文档所述内容外，RouterOS 还包含许多配置选项。概览请参阅 [RouterOS 文档](https://mt.lv/help)。如果无法建立 IP 连接，请使用 **WinBox** 工具（https://mt.lv/winbox）从 LAN 侧连接设备的 MAC 地址。默认情况下，来自 Internet 端口的所有访问均被阻止。

如需恢复，请从网络启动设备，请参阅 [Buttons and jumpers](./hardware/hap-ac-lite-tc/#buttons-and-jumpers)。

## 安装 {#mounting}

本设备设计用于室内，需放置在平坦表面上，所有需要的线缆均连接至设备正面。
或者，也可将设备安装在墙上，安装点位于设备底部，包装中不包含螺钉。4x25 mm 的螺钉适用；根据墙体结构，必要时可使用 6x30 mm 的胶塞和 6 mm 钻头。
 安装在墙上时，确保线缆出线方向朝下。
使用 Cat6 屏蔽线缆。
警告！本设备的安装和运行应与人体保持至少 20 cm 的距离。在住宅环境中运行本设备可能会造成无线电干扰。

## 扩展槽和端口 {#extension-slots-and-ports}

- 5 个独立的 10/100 以太网端口，支持自动纠正交叉线/直通线（Auto MDI/X），因此可以使用直通线或交叉线连接其他网络设备。
- 集成 2.4 GHz 和 5 GHz 802.11 a/b/g/n/ac 无线，支持同步双频无线，配备板载 PIF 天线，最大增益 1.5 dBi。

## 按钮和跳线 {#buttons-and-jumpers}

`reset` 按钮有三种功能：

- 在启动时按住该按钮，直到绿色 LED 灯开始闪烁，松开按钮即可重置 RouterOS 配置。
- 继续按住重置按钮，直到 LED 变为常亮，然后松开以启用 CAP 模式。设备随后将开始搜索 CAPsMAN 服务器。
- 要使用 [Netinstall](./docs/getting-started/installation-and-upgrade/netinstall/) 实用程序重新安装 RouterOS，请将设备进入 BOOTP 模式。有两种 booter 选项可用：**Regular Booter** 和 **Backup Booter**。建议同时验证这两个选项，以防其中一个无法使用。
  - **Regular Booter：** 要进入 etherboot 模式，请在设备通电并等待 1–2 秒后按下 **Reset** 按钮。
  - **Backup Booter：** 关闭设备电源。按住 **Reset** 按钮，然后打开设备电源。等待 **LED** 序列（闪烁 → 常亮 → 熄灭），然后松开按钮。设备将启动进入 **BOOTP** 模式，可使用 **Netinstall** 重新安装 RouterOS。根据型号不同，这可能会通过 **USR**、**USER**、**System** 或 **ACT** LED，或通过 SFP 端口 LED 进行指示。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装包含随设备附带的以下配件：

- 欧盟开关电源 24 V。

## 规格 {#specifications}

| Parameter | Value |
| --- | --- |
| **Product code** | RB952Ui-5ac2nD-TC |
| **Architecture** | MIPSBE |
| **CPU** | QCA9531, 1 core, 650 MHz |
| **Switch chip model** | QCA9531 |
| **Operating system** | RouterOS, license 4 |
| **RAM** | 64 MB |
| **Storage** | 16 MB FLASH |
| **MTBF** | Approximately 100'000 hours at 25 °C |
| **Wi-Fi speed** | AC750 |
| **Wireless 2.4 GHz** | 802.11b/g/n, 2x2, 1.5 dBi, Wi-Fi 4, 300 Mbit/s |
| **Wireless 5 GHz** | 802.11a/n/ac, 1x1, 2 dBi, Wi-Fi 5, 433 Mbit/s |
| **Ethernet** | 5 × 10/100 |
| **USB** | 1, USB type A |
| **DC inputs** | 2 (DC jack, PoE-IN) |
| **DC jack input voltage** | 10-28 V |
| **PoE in** | Passive PoE |
| **PoE in voltage** | 10-28 V |
| **PoE-out ports** | Ether5 |
| **PoE-out** | Passive PoE |
| **PoE-out max current** | 500 mA |
| **Max USB current** | 1 A |
| **Max power consumption** | 20 W |
| **Max power consumption without attachments** | 8 W |
| **Cooling type** | Passive |
| **Dimensions** | 34 × 119 × 98 mm |
| **Operating temperature** | -30 °C to +70 °C |
| **IP rating** | IP20 |
| **Certification** | CE, FCC, IC, EAC, ROHS |

如需了解有关该产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/RB952Ui-5ac2nD-TC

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

**FCC ID:** TV7RB952-5AC2ND
本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理保护。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备会产生、使用并可能辐射射频能量，如果未按说明安装和使用，可能会对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和开启设备来判断），建议用户尝试采取以下措施之一来纠正干扰：

- 重新调整接收天线的方向或位置。
- 增加设备与接收器之间的距离。
- 将设备连接到与接收器所在电路不同的插座上。
- 向经销商或有经验的无线电/电视技术人员寻求帮助。
FCC 警告：未经合规责任方明确批准的任何更改或改装，可能导致用户失去操作该设备的权限。
本设备符合 FCC 规则第 15 部分的规定。其运行需满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致意外运行的干扰。本设备及其天线不得与任何其他天线或发射器位于同一地点或同时运行。

**重要提示：射频辐射暴露。**
本设备符合 FCC 针对非受控环境规定的射频辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间应保持至少 20 cm 的距离。

**天线安装。警告：** 安装人员有责任确保，在美国（或适用 FCC 规则的地区）使用授权天线时，仅使用经本产品认证的天线。根据 FCC 规则 CFR47 part 15.204，严禁使用未经本产品认证的任何其他天线。安装人员应根据国家法规和天线类型配置天线的输出功率电平。带连接器的设备必须由专业人员安装，以确保符合健康与安全要求。

## Innovation, Science and Economic Development Canada

**IC:** 7442A-9525AC
本设备包含符合加拿大创新、科学和经济发展部免许可 RSS 的免许可发射器/接收器。操作须满足以下两个条件：

- 本设备不得造成干扰；
- 本设备必须接受任何干扰，包括可能导致设备非预期运行的干扰。
本设备中包含的免许可发射器/接收器符合加拿大创新、科学和经济发展部适用于免许可无线电设备的 CNR。操作须满足以下两个条件：

- 设备不得产生干扰；
- 设备必须接受任何无线电干扰，即使该干扰可能影响设备的正常运行。
本 B 类数字设备符合加拿大 ICES-003。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

在 5150–5250 MHz 频段内运行的设备仅限室内使用，以降低对同频段移动卫星系统造成有害干扰的潜在风险。
les dispositifs fonctionnant dans la bande de 5150 ą 5250 MHz sont réservés uniquement pour une utilisation ą l'intérieur afin de réduire les risques de brouillage préjudiciable aux systčmes de satellites mobiles utilisant les mźmes canaux.

**重要：射频辐射暴露。**

本设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间的最小距离应为 20 cm。
Cet equipement est conforme aux limites d'exposition au rayonnement IC definies pour un environnement non controle. Cet equipement doit etre installe et utilise a une distance minimale de 20 cm entre le radiateur et toute partie de votre corps.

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

频率范围（最大输出功率）：2400-2483.5 MHz（30 dBm），5725-5850 MHz（30 dBm）。可用频率信道可能因型号和产品认证而异。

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

Mikrotīkls SIA 特此声明，无线电设备类型 RB952Ui-5ac2nD-TC 符合指令 2014/53/EU。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products

### 频段使用条款 {#frequency-bands-terms-of-use}

| **频率范围（适用于相应型号）** | **使用的信道** | **最大输出功率（EIRP）** | **限制** |
| --- | --- | --- | --- |
| 2400-2483.5 MHz | 1 - 13 | 20 dBm | 在所有欧盟成员国使用均无任何限制 |
| 5150-5250 MHz | 26 - 48 | 23 dBm | 仅限室内使用* |
| 5250-5350 MHz | 52 - 64 | 20 dBm | 仅限室内使用* |
| 5470-5725 MHz | 100 - 140 | 27 dBm | 在所有欧盟成员国使用均无任何限制 |

**客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。**

:::warning
本 MikroTik 设备符合 ETSI 法规规定的最大 WLAN 发射功率限值。详情请参阅上方的符合性声明 / Dieses MikroTik-Gerät erfüllt die maximalen WLAN Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.

![Read the instructions pictogram](/img/0561b3ba8c95a35c.webp)

本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内工作时仅限室内使用。 / Die WLAN-Funktion dieses Geräts ist nur für die Verwendung in Innenräumen im Frequenzbereich 5150 bis 5350 MHz beschränkt. / La fonction WLAN de cet appareil est limitée à une utilisation en intérieur uniquement lorsqu'il fonctionne dans la gamme de fréquences 5150 à 5350 MHz. / La funzione WLAN per questo dispositivo è limitata all'uso interno solo quando si opera nella gamma di frequenza da 5150 a 5350 MHz. / La función WLAN para este dispositivo está restringida al uso en interiores solo cuando se opera en el rango de frecuencia de 5150 a 5350 MHz. / Функция WLAN для этого устройства ограничена использованием внутри помещения только при работе в диапазоне частот от 5150 до 5350 МГц.
:::
