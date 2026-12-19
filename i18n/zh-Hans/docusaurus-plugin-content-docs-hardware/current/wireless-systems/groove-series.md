---
title: "Groove 系列"
slug: /groove-series
source: https://manual.mikrotik.com/hardware/groove-series
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T23:23:26.495Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "Groove 系列"
---

:::info[本文涵盖]

- **[Groove 52](https://mikrotik.com/product/RBGroove52HPnr2)**
- **[GrooveA 52](https://mikrotik.com/product/RBGrooveA-52HPnr2)**（RBGrooveA-52HPn）
- **[GrooveA 52 ac](https://mikrotik.com/product/RBGrooveGA-52HPacn)**（RBGrooveGA-52HPacn）
:::

![Groove-series](/img/dd1382a945374619.jpg)

RouterBOARD Groove 预装在外壳中，配备内置无线接口、N-Male 天线接头和一个支持 MDI-X 自动检测的 10/100 以太网接头。设备随附 24 V 电源适配器、PoE 注入器和两个安装环。提供多种型号（双频、单频、AP 和 CPE 版本）。

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，应了解与电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应按照所有国家法律法规执行。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计用于户外安装在立杆上。开始安装前请仔细阅读安装说明。未使用正确的硬件和配置，或未遵循正确的操作步骤，可能会对人员造成危险情况并损坏系统。
- 仅使用制造商认可的电源和附件，这些可在本产品的原始包装中找到。
- 将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，并自行承担操作风险！
- 如果设备发生故障，请将其与电源断开。最快的方法是从电源插座上拔下电源插头。
- 客户有责任遵守当地国家的法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

Groove 接受来自 PoE 注入器的 8-30 V Passive PoE。随附的注入器应将“Data”端连接到交换机或其他路由器，将“Data + Power”端口通过所需长度的以太网线（不随附）连接到 Groove。

按照以下简要步骤设置设备：

- 在连接电源之前，将随附的天线安装到设备上；
- 将 ISP 线缆连接到 Ethernet1 端口；
- 将设备连接到电源；
- 通过除 Ethernet1 以外的任意端口或无线网络“MikroTik-...”连接到设备（务必核对标签上的无线密码）；提供多种配置方式以确保可访问性；
- 使用移动应用程序建立连接。或者，在网页浏览器中使用 **WebFig**，或使用“**WinBox**”配置工具，地址为 https://mt.lv/WinBox；
- 在所选工具中使用默认 IP 地址 192.168.88.1 开始配置。如果该 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡查找设备；
- 继续使用 MAC 地址进行连接。用户名为“**admin**”，无密码（部分型号请查看标签上的用户和无线密码）；
- 点击“Check for updates”按钮，将 RouterOS 更新到最新版本；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 在“QuickSet”菜单中设置以下内容：选择您所在的国家/地区，以应用国家/地区法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## 供电 {#powering}

设备可通过以太网端口供电（Passive PoE）。在最大负载下，该设备的功耗为 4 W。

## 安装 {#mounting}

设备应垂直安装，使以太网线缆朝下。如需将 Groove 固定到杆上，可使用随附的安装环。Groove 随附两个安装环：引导安装环穿过所提供的边缘标记绕过 Groove，再绕过安装位置处的杆。应避免将以太网线缆松散地连接到以太网端口，并将线缆固定在墙壁或杆上，以免线缆重量拉扯端口。建议在距离 Groove 设备小于 2m 的位置固定以太网线缆。这样可以确保线缆不会因自身重量损坏端口或脱落。

## 配置 {#configuration}

AP 型号 Groove (A) 配置为无线接入点，以太网端口配置为 DHCP Client，用于连接 ISP 路由器或交换机。无线接口上配置了 DHCP Server。CPE 型号 Groove 配置为客户端，以太网端口配置为 DHCP Server。
RouterOS 除本文档所述内容外，还提供许多配置选项。建议从这里开始熟悉各种可能性：https://mt.lv/help 如果 IP 连接不可用，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自互联网端口的所有访问均被阻止）。

## Reset 按钮 {#reset-button}

`reset` 按钮具有三种功能：
• 在启动过程中按住该按钮，直到 LED 灯开始闪烁，然后松开按钮可重置 RouterOS 配置（共 5 秒）。
• 继续按住 5 秒，LED 变为常亮，此时松开可开启 CAPs 模式，以便通过 CAPsMAN 服务器管理该设备（共 10 秒）。
• 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（共 15 秒）。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

| Model | FCC ID |
| --- | --- |
| Groove 52 | TV7GRV-A52HPN |
| GrooveA 52 | TV7GRV-A52HPN |
| GrooveA 52 ac | TV7GRV-A52HPC |

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。

然而，无法保证在特定安装环境中不会发生干扰。如果该设备确实对无线电或电视接收造成有害干扰（可通过关闭和开启设备来判断），建议用户尝试以下措施之一来纠正干扰：

- 重新调整接收天线的方向或位置。
- 增大设备与接收机之间的间隔距离。
- 将设备连接到与接收机所在电路不同的插座上。
- 咨询经销商或有经验的无线电/电视技术人员以寻求帮助。
**FCC 警示：** 未经负责合规的一方明确批准的任何更改或修改，都可能使用户失去操作该设备的权限。

本设备符合 FCC 规则第 15 部分的规定。其运行须满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致意外运行的干扰。

注意：本设备已在外围设备上使用屏蔽电缆进行测试。必须使用屏蔽电缆连接本设备，以确保合规。

**天线安装警告**：安装人员有责任确保在美国（或适用 FCC 规则的地区）使用授权天线时，仅使用经产品认证的天线。安装人员应根据国家法规和天线类型配置天线的输出功率水平。带连接器的设备需要专业安装，以确保符合健康与安全要求。

**LIST OF APPROVED 2.4 GHz ANTENNAS:**

- 15 dBi 全向（型号：WLO-2450-15）
- 13 dBi 全向 HP（型号：ODH 24-13）
- 20 dBi 平板（型号：WLP-2450-20）
- 17 dBi 扇区（型号：SA 24-90-17-WB）
- 24 dBi 碟形（型号：DC 24-HD-PFIP）
**已批准的 5 GHz 天线列表：**

- 8.5 dBi 全向（型号：MT-482016/N/A）
- 24 dBi 平板天线（型号：PA58-24-ANT）
- 32 dBi 碟形天线（型号：HDDA5W-32-DP2）
根据认证，也可使用与上述天线类型相同且天线增益更低的天线。

## 加拿大创新、科学和经济发展部 {#innovation-science-and-economic-development-canada}

| Model | IC |
| --- | --- |
| Groove 52 | 7442A-GRVA52HPN |
| GrooveA 52 | 7442A-GRVA52HPN |
| GrooveA 52 ac | 7442A-GRVA52HPC |

本设备包含符合加拿大创新、科学和经济发展部免许可 RSS 标准的免许可发射器/接收器。操作须符合以下两个条件：(1) 本设备不得造成干扰。(2) 本设备必须接受任何干扰，包括可能导致设备运行异常的干扰。

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes : 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

本 B 类数字设备符合加拿大 ICES-003 标准。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

在 5150–5250 MHz 频段内工作的设备仅限室内使用，以降低对同信道移动卫星系统产生有害干扰的可能性。

在 5 150 至 5 250 MHz 频段内工作的设备仅限室内使用，以降低对使用相同信道的移动卫星系统产生有害干扰的风险。

天线安装警告：安装人员有责任确保，在加拿大（或 IC 规则适用的地区）使用授权天线时，仅使用经该产品认证的天线。安装人员应根据国家法规和天线类型配置天线的输出功率级别。带连接器的设备需要由专业人员安装，以确保符合健康与安全要求。

**LIST OF APPROVED 2.4 GHz ANTENNAS:**

- 15 dBi 全向天线（型号：WLO-2450-15）
- 13 dBi 全向高功率（HP）天线（型号：ODH 24-13）
- 20 dBi 平板天线（型号：WLP-2450-20）
- 17 dBi 扇区天线（型号：SA 24-90-17-WB）
- 24 dBi 碟形天线（型号：DC 24-HD-PFIP）
**已批准的 5 GHz 天线列表：**

- 8.5 dBi 全向天线（型号：MT-482016/N/A）
- 24 dBi 平板天线（型号：PA58-24-ANT）
- 32 dBi 碟形天线（型号：HDDA5W-32-DP2）
在符合认证要求的前提下，也可使用与上述天线类型相同、增益更低的天线。

## UKCA Marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

| Частотный диапазон | Мощность передатчика |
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

认证证书编号（IFT）：查看产品标签。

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

Mikrotīkls SIA 特此声明，无线电设备类型 RouterBOARD 符合指令 2014/53/EU 的要求。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products

### 频段使用条款 {#frequency-bands-terms-of-use}

| 频率范围（适用于相应型号） | 使用的信道 | 最大输出功率（EIRP） | 限制 |
| --- | --- | --- | --- |
| 2412-2472 MHz | 1 - 13 | 20 dBm | 在欧盟所有成员国使用不受任何限制 |
| 5150-5250 MHz | 26 - 48 | 23 dBm | 仅限室内使用* |
| 5250-5350 MHz | 52 - 64 | 20 dBm | 仅限室内使用* |
| 5470-5725 MHz | 100 - 140 | 27 dBm | 在欧盟所有成员国使用不受任何限制 |

**客户有责任遵守当地国家/地区法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装！**

本 MikroTik 设备符合 ETSI 法规规定的最大发射功率限制。详细信息请参阅上方的符合性声明。 / This MikroTik device meets Maximum TX power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen Sendeleistungsgrenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben in der Konformitätserklärung. Nähere Informationen finden Sie oben in der Konformitätserklärung / Cet appareil MikroTik respecte les limites de puissance TX maximale via les réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik soddisfa i limiti di potenza massima TX tramite le normative ETSI. Per informazioni più dettagliate consultare la Dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia TX a través de las normas ETSI. Para obtener información más detallada, consulte la Declaración de conformidad anterior / Это устройство MikroTik соответствует ограничениям максимальной мощности передачи согласно правилам ETSI. Для получения более подробной информации см. Декларацию соответствия выше.

![Read the instructions pictogram](/img/0561b3ba8c95a35c.webp)

本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。
