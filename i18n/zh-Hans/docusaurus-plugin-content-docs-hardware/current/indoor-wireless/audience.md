---
title: "Audience"
slug: /audience
source: https://manual.mikrotik.com/hardware/audience
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T17:59:39.669Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

本指南可下载为 <a href="/assets/files/audience-de6583aeeb88b7ba6f3171c23bb296e9.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![Audience](/img/e6d36a61a309ffd5.jpg)

## [Audience](https://mikrotik.com/product/audience) (RBD25G-5HPacQD2HPnD)

Audience 是一款用于构建 mesh 网络的家用接入点。添加更多 Audience 设备以扩展无线覆盖范围，它们会组成一个具有单一 SSID 的网络，使客户端可以在它们之间移动。完整规格和手册请参阅 [Audience 产品页面](https://mikrotik.com/product/audience)。

## 安全警告 {#safety-warnings}

- 在处理任何设备之前，请了解与电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家和地区的法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本设备适用于安装在机架中。开始安装前，请仔细阅读安装说明。未使用正确的硬件或未遵循正确的操作步骤，可能导致人员处于危险境地并对系统造成损坏。
- 本产品适用于室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商认可的电源和附件，这些电源和附件可在本产品的原包装中找到。
- 在将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 如果设备出现故障，请断开其电源。最快的方法是从电源插座中拔出电源插头。
- 客户有责任遵守当地国家的法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员进行安装。
- 本设备为 A 类设备。在家庭环境中，本产品可能造成无线电干扰，此时用户可能需要采取相应的措施。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

Audience 已预配置为家庭接入点。按照以下步骤设置无线网络：

- 确保互联网服务提供商（ISP）允许硬件更改并自动分配 IP 地址；
- 将 ISP 线缆连接到 ETH1 端口；
- 将设备连接到电源；
- 通过任意以太网端口或无线网络“MikroTik-...”连接到设备（务必查看贴纸上的无线密码）；
- 使用移动应用程序建立连接。或者，在 Web 浏览器中使用 WebFig，或使用位于 https://mt.lv/winbox 的“WinBox”配置工具。**提供多种配置方式以确保可访问性；**
- 使用默认 IP 地址 192.168.88.1 在所选工具中开始配置。如果该 IP 地址不可用，请使用 WinBox 并选择“Neighbors”选项卡查找设备；
- 继续使用 MAC 地址进行连接。用户名为“admin”，无密码（或者，对于某些型号，请查看贴纸上的用户密码和无线密码）；
- 选择“Check for updates”按钮，将 RouterOS 更新到最新版本；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 在“QuickSet”菜单中设置以下内容：选择您的国家/地区，以应用国家/地区法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

要将另一台 Audience 设备添加到网络中，请参阅 [WPS Sync 按钮](./hardware/audience/#wps-sync-button)。

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 扫描二维码并选择所需操作系统。
- 安装并打开应用。
- 默认情况下，IP 地址和用户名已预先填入。
- 选择 **Connect**，通过无线网络建立与设备的连接。
- 选择 Quick setup，应用将通过几个简单步骤引导你完成所有基本配置。
- 可通过高级菜单完整配置所有必要设置。

## 供电 {#powering}

设备可通过电源插孔或以太网端口供电：

- 提供的直连电源插孔（外径 5.5 mm、内径 2 mm，母头，正极插针）支持 12-57 V DC ⎓。
- Ethernet 1 端口支持 Passive PoE 24-57 V DC ⎓。
最大负载下的功耗可达 30 W。
**连接 PoE 适配器。** 包装中不包含 PoE 适配器。如需使用，请按以下步骤操作：

- 将 Audience 的以太网线连接到 POE 适配器的 POE 端口。
- 将来自局域网的以太网线连接到 POE 适配器的 LAN 端口。按箭头方向匹配数据和供电流向。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 安装 {#mounting}

 该设备设计用于室内，放置在平坦表面上，所有需要的线缆均连接至设备背面。该设备的 IP 等级为 IPX0。Audience 设备请使用 Cat6 屏蔽线缆。
*警告！本设备的安装和运行应与人体保持至少 20 cm 的距离。在住宅环境中运行本设备可能会造成无线电干扰。*

## 配置 {#configuration}

登录后，在 QuickSet 菜单中选择“Check for updates”按钮。将 RouterOS 更新到最新版本可获得最佳性能和稳定性。

对于无线型号，请确保已选择设备使用所在的国家/地区，以符合当地法规。

除本文档所述内容外，RouterOS 还包含许多配置选项。有关概览，请参阅 [RouterOS 文档](https://mt.lv/help)。如果无法建立 IP 连接，请使用 **WinBox** 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址。默认情况下，来自 Internet 端口的所有访问均被阻止。

如需恢复，请从网络引导设备，请参阅 [Buttons and jumpers](./hardware/audience/#buttons-and-jumpers)。

## 扩展槽和端口 {#extension-slots-and-ports}

- 两个千兆以太网端口。
- 集成 2.4 GHz 无线 802.11b/g/n，天线增益 3.5 dBi。
- 集成 5.0 GHz 无线 802.11a/n/ac，天线增益 4.5 dBi。5180 – 5320 MHz。
- 集成 5.0 GHz 无线 802.11a/n/ac，天线增益 4.5 dBi。5500 – 5825 MHz。

## 按钮和跳线 {#buttons-and-jumpers}

`reset` 按钮有三种功能：

- 在启动过程中按住此按钮，直到绿色 LED 开始闪烁，然后松开按钮以重置 RouterOS 配置。
- 继续按住复位按钮，直到 LED 变为常亮，然后松开按钮以启用 CAP 模式。设备随后将开始搜索 CAPsMAN 服务器。
- 要使用 [Netinstall](./docs/getting-started/installation-and-upgrade/netinstall/) 实用工具重新安装 RouterOS，请使设备进入 BOOTP 模式。有两种 booter 选项可用：**Regular Booter** 和 **Backup Booter**。建议对两种选项都进行验证，以防其中一种无法使用。
  - **Regular Booter：** 要进入 etherboot 模式，请在设备通电后等待 1–2 秒，然后按下 **Reset** 按钮。
  - **Backup Booter：** 关闭设备电源。按住 **Reset** 按钮，然后给设备通电。等待 **LED** 闪烁序列（闪烁 → 常亮 → 熄灭），然后松开按钮。设备将启动进入 **BOOTP** 模式，可使用 **Netinstall** 重新安装 RouterOS。根据型号不同，这一状态可能由 **USR**、**USER**、**System** 或 **ACT** LED，或 SFP 端口 LED 指示。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

### WPS Sync 按钮 {#wps-sync-button}

使用 WPS Sync 按钮可将多台 Audience 设备加入无线中继网络，从而扩大网络覆盖范围。

- 在选定的 Audience AP 上按一次“WPS-Sync”按钮，开启为期两分钟的 WPS 模式，并等待 Audience 中继设备接入。状态 LED 将呈绿色闪烁。
- Audience 中继设备需要在按住“WPS-Sync”按钮的状态下启动，设备才能根据“WPS-Sync”模式自行配置并连接到 Audience AP。当状态 LED 呈琥珀色闪烁时，松开“WPS-Sync”按钮。
- 如果 Audience 中继设备未能连接到 Audience AP，可通过 RouterOS 重新连接，或按住“WPS-Sync”按钮并在 5 秒后松开，设备将开启为期两分钟的“WPS-Sync”模式并搜索 Audience AP。状态 LED 将呈琥珀色闪烁。
- 要向网络中添加第三台 Audience 中继设备，请在网络中的第二台 Audience 上按“WPS-Sync”按钮，然后在按住“WPS-Sync”按钮的状态下启动第三台设备。根据需要重复此操作，将更多设备加入网络。

## 正面状态 LED 行为 {#front-status-led-behavior}

- 蓝色常亮 – 设备已通电。
- 绿色闪烁 – 设备处于 Access Point 模式，等待另一台 Audience 设备连接。
- 琥珀色闪烁（红 + 绿）– 设备正在搜索并尝试连接到另一台 Audience 设备。
- 绿色常亮 – 设备已在 Audience 网络中建立连接。
- 红色闪烁 – 设备正在执行雷达检测，用于动态频率选择（DFS）。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

![Accessories: 24 V 1.5 A white power adapter and Ethernet cable](/img/39548a32b05e93fa.webp)

## 规格 {#specifications}

| Parameter | Value |
| --- | --- |
| **Product code** | RBD25G-5HPacQD2HPnD |
| **Architecture** | ARM 32bit |
| **CPU** | IPQ-4019, 4 cores, 448-896 (auto) MHz |
| **Switch chip model** | IPQ-4019 |
| **Operating system** | RouterOS, license 4 |
| **RAM** | 256 MB |
| **Storage** | 128 MB NAND |
| **MTBF** | Approximately 200'000 hours at 25 °C |
| **Wireless 2.4 GHz** | 802.11b/g/n, 2x2, 3.5 dBi, Wi-Fi 4, 300 Mbit/s |
| **Wireless 5 GHz** | 802.11a/n/ac, 2 / 4x2 / 4, 4.5 dBi, Wi-Fi 5, 867 Mbit/s / 1733 Mbit/s |
| **Ethernet** | 2 × 1G |
| **DC inputs** | 2 (DC jack, PoE-IN) |
| **DC jack input voltage** | 12-57 V |
| **PoE in** | Passive PoE |
| **PoE in voltage** | 24-57 V |
| **Max power consumption** | 27 W |
| **Max power consumption without attachments** | 27 W |
| **Cooling type** | Passive |
| **Dimensions** | 100 × 235 × 97 mm |
| **Operating temperature** | -40 °C to +60 °C |
| **IP rating** | IP20 |
| **Certification** | CE, FCC, IC, EAC, ROHS |

有关本产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/audience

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

| Model | FCC ID |
| --- | --- |
| RBD25G-5HPacQD2HPnD-US | TV7D25-5HPQ2HP |

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。

本设备会产生、使用并可能辐射射频能量，如果未按照说明进行安装和使用，可能会对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和打开设备来判断），建议用户尝试通过以下一项或多项措施来纠正干扰：

- 调整接收天线的方向或位置。
- 增大设备与接收器之间的距离。
- 将设备连接到与接收器所连接电路不同的插座上。
- 咨询经销商或有经验的无线电/电视技术人员以寻求帮助。
FCC 警告：任何未经合规责任方明确批准的更改或修改都可能导致用户失去操作本设备的权限。

本设备符合 FCC 规则第 15 部分的规定。其运行须满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致意外运行的干扰。

注意：本设备已在外围设备上使用屏蔽电缆进行测试。必须使用屏蔽电缆连接本设备，以确保合规。

## Innovation, Science and Economic Development Canada

| Model | IC |
| --- | --- |
| RBD25G-5HPacQD2HPnD-US | 7442A-D255HPQ2HP |

本设备包含符合加拿大创新、科学和经济发展部免许可 RSS 标准的免许可发射器/接收器。操作须符合以下两个条件：(1) 本设备不得造成干扰。(2) 本设备必须接受任何干扰，包括可能导致设备运行异常的干扰。

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes: 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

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

频率范围（最大输出功率）：2400-2483.5 MHz（30 dBm），5725-5850 MHz（30 dBm）。可用信道可能因型号和产品认证而异。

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

Mikrotīkls SIA 特此声明，无线电设备类型 RBD25GR-5HPacQD2HPnD 符合 2014/53/EU 指令。欧盟符合性声明全文可通过以下互联网地址获取：https://mikrotik.com/products

## WLAN / WCDMA / LTE / 5G

| Operating Frequency / Maximum output power Betriebsfrequenz / maximale Ausgangsleistung Fréquence de fonctionnement / puissance de sortie maximale Frequenza operativa / massima potenza di uscita Frecuencia de funcionamiento / potencia de salida máxima Рабочая частота / максимальная выходная мощность | WLAN | 2400-2483.5 MHz / 20 dBm |
| --- | --- | --- |
| 5150-5250 MHz / 23 dBm | | |
| 5250-5350 MHz / 20 dBm | | |
| 5470-5725 MHz / 27 dBm | | |

:::warning
此 MikroTik 设备符合 ETSI 法规规定的最大 WLAN 发射功率限值。详情请参阅上文的《符合性声明》/ Dieses MikroTik-Gerät erfüllt die maximalen WLAN- und Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.

![Read the instructions pictogram](/img/0561b3ba8c95a35c.webp)

本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内工作时仅限室内使用。/ Die WLAN-Funktion dieses Geräts ist nur für die Verwendung in Innenräumen im Frequenzbereich 5150 bis 5350 MHz beschränkt. / La fonction WLAN de cet appareil est limitée à une utilisation en intérieur uniquement lorsqu'il fonctionne dans la gamme de fréquences 5150 à 5350 MHz. / La funzione WLAN per questo dispositivo è limitata all'uso interno solo quando si opera nella gamma di frequenza da 5150 a 5350 MHz. / La función WLAN para este dispositivo está restringida al uso en interiores solo cuando se opera en el rango de frecuencia de 5150 a 5350 MHz. / Функция WLAN для этого устройства ограничена использованием внутри помещения только при работе в диапазоне частот от 5150 до 5350 МГц.
:::
