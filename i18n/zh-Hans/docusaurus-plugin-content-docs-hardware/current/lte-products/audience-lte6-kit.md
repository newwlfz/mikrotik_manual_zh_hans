---
title: "Audience LTE6 kit"
slug: /audience-lte6-kit
source: https://manual.mikrotik.com/hardware/audience-lte6-kit
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T20:27:22.131Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![Audience LTE6 kit](/img/3a70e73b88a06312.webp)

## [Audience LTE6 kit](https://mikrotik.com/product/audience_lte6_kit) (RBD25GR-5HPacQD2HPnD&R11e-LTE6)

Audience LTE6 kit 是一款内置 LTE 调制解调器的家用接入点。你可以通过向网络中添加更多 Audience 设备来扩展无线覆盖范围——这些设备会组成使用相同 SSID 的单一网络，因此你的设备可在其范围内自由漫游。

## 安全警告 {#safety-warnings}

- 操作任何设备前，请了解电路相关危险，并熟悉防止事故的标准操作规范。
- 本产品的最终处置应遵循所有国家法律法规。
- 设备的安装必须符合当地和国家电气规范。
- 本设备用于机架安装。开始安装前，请仔细阅读安装说明。未使用正确的硬件或未遵循正确的操作步骤，可能导致人员处于危险情况并损坏系统。
- 本产品用于室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商认可的电源和附件，这些可在本产品的原包装中找到。
- 将系统连接到电源前，请阅读安装说明。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 设备发生故障时，请断开其与电源的连接。最快的方法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家法规，包括在合法频段内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员进行安装。
- 本设备属于 A 类设备。在家庭环境中，本产品可能产生无线电干扰，此时用户可能需要采取适当措施。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 连接 {#connecting}

- 插入 Micro SIM 卡，参见（SIM 卡槽使用）。
- 插上随附的电源适配器以启动设备（参见“”）。
- 设备将启动，前部 LED 指示灯将呈蓝色常亮，无线网络将可供连接。
- 在 PC、手机或其他设备上打开网络连接，搜索 MikroTik 无线网络并连接到该网络。
- 连接到无线网络后，在 Web 浏览器中打开 http://192.168.88.1 开始配置；默认没有密码，因此会自动登录（对于某些型号，请查看贴纸上的用户名和无线密码）。手机请使用应用程序（参见“”）。
- 选择“Check for updates”按钮，并将 RouterOS 软件更新到最新版本；需要有效的 SIM 卡。
- 选择 WebFig 选项卡，在左侧菜单中选择 CAPsMAN。
- 选择 Security Cfg。
- 选择添加新项：选择 Authentication Type：WPA PSK、WPA2 PSK；Encryption：aes ccm；Passphrase：strongwirelesspassword；
![WinBox 安全配置文件 security1，使用 WPA PSK、WPA2 PSK、aes ccm、tkip 和密码短语](/img/447b6a0d58621531.webp)
- 选择 OK。
- 选择 Configurations 选项卡。
- 选择一个接口示例：cfg-2ghz。
- 找到 Security 并选择之前创建的配置文件：security1。
- 找到 Country 并设置你的国家/地区。
- 选择 OK。
- 对 cfg-5ghz-ac 接口执行相同操作。
- 在左侧菜单中选择 System>Password。
- 输入设备密码并选择 Change。
要将另一台 Audience 设备添加到网络（参见“”）。

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 扫描二维码并选择首选操作系统。
- 安装并打开应用程序。
- 默认情况下，IP 地址和用户名已预先填入。
- 选择“连接”以通过无线网络与设备建立连接。
- 选择“快速设置”，应用程序将通过几个简单步骤引导您完成所有基本配置设置。
- 高级菜单可用于完整配置所有必要设置。

## 供电 {#powering}

设备可通过电源插孔或以太网端口供电：

- 设备配备直接输入电源插孔（外径 5.5 mm、内径 2 mm，母头，中心正极插头），支持 12-57 V DC ⎓。
- Ethernet 1 端口支持 Passive PoE 24-57 V DC ⎓。
最大负载下的功耗可达 30 W。
**连接至 POE 适配器。** 包装内不含 POE 适配器；如需使用，请按以下步骤操作：

- 将 Ethernet 线缆从 Audience 连接到 POE 适配器的 POE 端口。
- 将 Ethernet 线缆从 LAN 连接到 POE 适配器的 LAN 端口，注意数据与电源流向箭头。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 安装 {#mounting}

该设备设计用于室内，放置在平坦表面上，所有所需线缆均连接至设备背面。IPX 防护等级为 IPX0。Audience 设备应使用 Cat6 屏蔽线缆。
*警告！本设备的安装和操作应与人体保持至少 50 cm 的距离。在住宅环境中操作本设备可能造成无线电干扰。*

## 配置 {#configuration}

登录后，应在 QuickSet 菜单中选择“Check for updates”按钮，因为将 RouterOS 软件更新到最新版本可确保获得最佳性能和稳定性。对于无线型号，请确保已选择设备将使用所在的国家/地区，以符合当地法规。
除本文档所述内容外，RouterOS 还包含许多配置选项。建议从此处开始熟悉各种功能：https://mt.lv/help 如果无法使用 IP 连接，可以使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，Internet 端口的所有访问均被阻止）。
出于恢复目的，可以引导设备以重新安装，请参阅章节。

## 扩展槽和端口 {#extension-slots-and-ports}

- 两个千兆以太网端口。
- 集成无线 2.4 GHz 802.11b/g/n，天线增益 3.5 dBi。
- 集成无线 5.0 GHz 802.11a/n/ac，天线增益 4.5 dBi。5180 – 5320 MHz。
- 集成无线 5.0 GHz 802.11a/n/ac，天线增益 4.5 dBi。5500 – 5825 MHz。
- Audience LTE6 套件 - 带出厂预装 R11e-LTE6 卡的 MiniPCIe 插槽和 SIM 插槽。

## 按钮和跳线 {#buttons-and-jumpers}

复位按钮的功能如下：

- 先按住此按钮再通电，通电 3 秒后松开，以加载备份引导加载程序。如果设备因 RouterBOOT 升级失败而无法运行，可能需要执行此操作。使用备份加载程序启动设备后，可以在 RouterBOARD 设置中将 RouterOS 设置为强制使用备份加载程序，或者有机会从 fwf 文件重新安装失败的 RouterBOOT（共 3 秒）。
- 若继续按住此按钮 2 秒，直到绿色 LED 开始闪烁，然后松开按钮，即可将 RouterOS 配置重置为默认值（共 5 秒）。
- 若要将此设备连接到由 CAPsMAN 管理的无线网络，请继续按住按钮 5 秒，LED 变为常亮绿色，此时松开即可开启 CAPs 模式（共 10 秒）。
- 或者继续按住按钮 5 秒，直到绿色 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器。也可以直接按住按钮不放，直到设备出现在 Windows 上的 Netinstall 程序中（共 15 秒）。
无论采用上述哪种方式，如果在设备通电前按下按钮，系统都会加载备份 RouterBOOT 加载程序。可用于 RouterBOOT 调试和恢复。

### WPS Sync 按钮 {#wps-sync-button}

使用 WPS Sync 按钮可将多台 Audience 设备加入无线中继网络，从而扩大网络覆盖范围。

- 在选定的 Audience AP 上按一次“WPS-Sync”按钮，开启 WPS 模式两分钟并使其等待 Audience 中继器。状态 LED 将闪烁绿色。
- Audience 中继器需要在按住“WPS-Sync”按钮的情况下启动，以便设备根据“WPS-Sync”模式进行自身配置并连接到 Audience AP。当状态 LED 闪烁琥珀色时松开“WPS-Sync”按钮。
- 如果 Audience 中继器未能连接到 Audience AP，可通过 RouterOS 重新连接，或按住“WPS-Sync”按钮并在 5 秒后松开，设备将开启“WPS-Sync”模式两分钟并搜索 Audience AP。状态 LED 将闪烁琥珀色。
- 要将第三台 Audience 中继器添加到网络，请按网络中的第二台 Audience 上的“WPS-Sync”按钮，然后在按住“WPS-Sync”按钮的情况下启动第三台设备。根据需要重复此操作，以向网络中添加更多设备。

## 正面状态 LED 行为 {#front-status-led-behavior}

- 蓝色常亮 – 设备已通电。
- 绿色闪烁 – 设备处于 Access Point 模式，等待另一台 Audience 设备连接。
- 琥珀色闪烁（红 + 绿）– 设备正在搜索并尝试连接到另一台 Audience 设备。
- 绿色常亮 – 设备已在 Audience 网络中建立连接。
- 红色闪烁 – 设备正在执行雷达检测，用于动态频率选择（DFS）。

## SIM 卡槽使用 {#sim-slot-usage}

SIM 卡槽设计用于 Micro SIM 卡。

- Nano SIM 卡厚度不同，不建议配合转接卡使用。
![三张 SIM 卡：转接卡中的小卡、带对勾的 Micro SIM 卡、带叉号的大卡](/img/a0db691ac4861274.webp)

## 配件 {#accessories}

![Accessories: 24 V 1.5 A white power adapter and Ethernet cable](/img/39548a32b05e93fa.webp)

## 规格 {#specifications}

有关本产品的详细信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/audience_lte6_kit

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 注意 {#notice}

- 5.470-5.725 GHz 频段不允许用于商业用途。
- 如果 WLAN 设备的工作范围超出上述规定，则必须向最终用户设备应用来自制造商/供应商的定制固件版本，同时防止最终用户重新配置。
- 室外使用：最终用户需要获得 NTRA 的批准/许可。
- 任何设备的数据表均可在制造商官方网站上获取。
- 序列号末尾带有字母“EG”的产品，其无线频率范围限制为 2.400 – 2.4835 GHz，TX 功率限制为 20dBm（EIRP）。
- 序列号末尾带有字母“EG”的产品，其无线频率范围限制为 5.150 – 5.250 GHz，TX 功率限制为 23dBm（EIRP）。
- 序列号末尾带有字母“EG”的产品，其无线频率范围限制为 5.250 – 5.350 GHz，TX 功率限制为 20dBm（EIRP）。

确保设备具有锁定软件包（制造商提供的固件版本），该软件包必须应用于终端用户设备，以防止终端用户重新配置。产品将标注国家代码“-EG”。需要将该设备升级至最新版本，以确保符合当地法规要求！终端用户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉所在地区将设备妥善运输至指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

| Model | FCC ID | Contains FCC ID |
| --- | --- | --- |
| RBD25GR-5HPacQD2HPnD-US&R11e-LTE6 | TV7D25-5HPQ2HP | TV7R11ELTE6 |

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备会产生、使用并可能辐射射频能量，如果未按照说明进行安装和使用，可能会对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和打开设备来判断），建议用户尝试通过以下一项或多项措施来纠正干扰：

- 调整接收天线的方向或位置。
- 增大设备与接收器之间的距离。
- 将设备连接到与接收器所连接电路不同的插座上。
- 咨询经销商或有经验的无线电/电视技术人员以寻求帮助。
FCC 警告：任何未经合规责任方明确批准的更改或修改都可能导致用户失去操作本设备的权限。

本设备符合 FCC 规则第 15 部分的规定。其运行须满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致意外运行的干扰。

注意：本设备已在外围设备上使用屏蔽电缆进行测试。必须使用屏蔽电缆连接本设备，以确保合规。

## Innovation, Science and Economic Development Canada

| Model | IC | Contains IC |
| --- | --- | --- |
| RBD25GR-5HPacQD2HPnD-US&R11e-LTE6 | 7442A-D255HPQ2HP | 7442A-R11ELTE6 |

本设备包含符合加拿大创新、科学和经济发展部免许可 RSS 标准的免许可发射器/接收器。操作须符合以下两个条件：(1) 本设备不得造成干扰。(2) 本设备必须接受任何干扰，包括可能导致设备运行异常的干扰。

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes: 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

本 B 类数字设备符合加拿大 ICES-003 标准。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

在 5150–5250 MHz 频段内工作的设备仅限室内使用，以降低对同信道移动卫星系统产生有害干扰的可能性。

在 5 150 至 5 250 MHz 频段内工作的设备仅限室内使用，以降低对使用相同信道的移动卫星系统造成有害干扰的风险。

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

Робоча частота (Максимальна вихідна потужність): 2400-2483.5 МГц (20 дБм), 5150-5250 МГц (23 дБм), 5250-5350 МГц (20 дБм), 5470-5725 МГц (27 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Mikrotīkls SIA 特此声明，无线电设备类型 RBD25GR-5HPacQD2HPnD&R11e-LTE6 符合指令 2014/53/EU。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/product/audience_lte6_kit

## WLAN / WCDMA / LTE / 5G

| Operating Frequency / Maximum output power Betriebsfrequenz / maximale Ausgangsleistung Fréquence de fonctionnement / puissance de sortie maximale Frequenza operativa / massima potenza di uscita Frecuencia de funcionamiento / potencia de salida máxima Рабочая частота / максимальная выходная мощность | WLAN | 2400-2483.5 MHz / 20 dBm |
| --- | --- | --- |
| 5150-5250 MHz / 23 dBm | | |
| 5250-5350 MHz / 20 dBm | | |
| 5470-5725 MHz / 27 dBm | | |
| E-GSM-900 | 900 MHz / 33 dBm | |
| DCS-1800 | 1800 MHz 30 dBm | |
| WCDMA Band I | 1922.4 MHz / 24 dBm ± 2.7 dB | |
| WCDMA Band VIII | 882.4 MHz / 24 dBm ± 2.7 dB | |
| LTE Band 1 | 2100 MHz / 23dBm ± 2.7 dB | |
| LTE Band 3 | 1800 MHz / 23dBm ± 2.7 dB | |
| LTE Band 7 | 2600 MHz / 23dBm ± 2.7 dB | |
| LTE Band 8 | 900 MHz / 23dBm ± 2.7 dB | |
| LTE Band 20 | 800 MHz / 23dBm ± 2.7 dB | |
| LTE Band 38 | 2600 MHz / 23dBm ± 2.7 dB | |
| LTE Band 40 | 2300 MHz / 23dBm ± 2.7 dB | |

本 MikroTik 设备符合 ETSI 法规规定的 WLAN 和 LTE 最大发射功率限制。有关详细信息，请参阅上方的符合性声明。 This MikroTik device meets Maximum WLAN and LTE transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen WLAN- und LTE-Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN et LTE conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN e LTE in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN y LTE de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN и LTE в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.

![Read the instructions pictogram](/img/0561b3ba8c95a35c.webp)

本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。
