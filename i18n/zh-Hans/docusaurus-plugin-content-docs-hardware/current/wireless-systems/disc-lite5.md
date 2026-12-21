---
title: "Disc Lite5"
slug: /disc-lite5
source: https://manual.mikrotik.com/hardware/disc-lite5
captured_at: '2026-12-21T10:04:38.427Z'
translated_at: "2026-12-21T12:00:37.413Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![Disc Lite5](/img/65562c26cccc0768.webp)

## [DISC Lite5](https://mikrotik.com/product/rbdisc_5nd) (RBDisc-5nD)

DISC 是一款内置定向天线的室外无线系统。它可用作 CPE，也可用于点对点链路。完整规格和产品手册请参阅 [Disc Lite5 产品页面](https://mikrotik.com/product/rbdisc_5nd)。

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，应了解电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应按照所有国家法律法规进行处理。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计用于在室外立杆上安装。开始安装前，请仔细阅读安装说明。未使用正确的硬件和配置，或未遵循正确的操作步骤，可能对人员造成危险并损坏系统。
- 仅使用制造商认可且可在本产品原包装中找到的电源和附件。
- 将系统连接到电源之前，请阅读安装说明。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家的法规，包括在合法的频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。安装和操作本 MikroTik 设备时，与人体、职业用户或公众的距离不得小于 45 厘米。

## 快速入门 {#quickstart}

按照以下简要步骤设置设备：

- 使用以太网线将设备连接到随附的 PoE 注入器的数据+供电端；
- 将 PoE 注入器的数据端连接到计算机；
- 将电源适配器连接到 PoE 注入器；
- 通过 **WebFig** 使用网页浏览器，或使用 **WinBox** 工具（https://mt.lv/winbox）配置设备。**提供多种配置方式以确保可访问性；**
- 打开 http://192.168.88.1 访问 **WebFig**；对于 **WinBox**，请下载该工具，转到 **Neighbors** 选项卡，然后单击 MAC 地址。用户名为“**admin**”，无密码（某些型号的用户名和无线密码请查看标签）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件更新到最新版本可获得最佳性能、稳定性以及安全更新；
- 在“Quick Set”菜单中设置以下内容：选择您的国家，以应用国家法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## 供电 {#powering}

该设备仅接受来自 Passive PoE 注入器的 10-30 V 电源（随附一个电源和一个 PoE 注入器）。

## 启动过程 {#booting-process}

该设备配置为无线客户端。必须通过以太网端口进行配置。除本文档中描述的内容外，RouterOS 还包含许多配置选项。建议从此处开始了解各种功能：https://mt.lv/help 如果无法建立 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，internet 端口上的所有访问均被阻止）。
为进行恢复，可以从网络引导设备，详情请参阅相关章节。

## 组装和安装 {#assembly-and-mounting}

设备随附一个金属安装环，可在产品的任意一侧使用（共有两个安装槽位）。第三个中央安装点兼容 quickMount Pro（不随附）。

![Disc Lite5 ac mounted on a pole in three steps with the quickMOUNT PRO](/img/0f4a04fecd600831.webp)

## 扩展槽和端口 {#extension-slots-and-ports}

- 1 个 10/100 以太网端口，支持自动交叉/直通线缆纠正（Auto MDI/X），因此可使用直通线或交叉线连接其他网络设备。
- 1 个集成 5GHz 无线模块，支持 802.11a/n 或 ac（取决于型号），采用 2x2 MIMO 和内置定向天线，最大增益 21 dBi。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 启动期间按住该按钮，直到 LED 开始闪烁；松开按钮即可重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开即可开启 CAP 模式。设备随后将查找 CAPsMAN 服务器（共 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RBDisc-5nD 查找 Netinstall 服务器（共 15 秒）。
无论采用上述哪种方式，只要在设备通电前按下按钮，系统就会加载备份 RouterBOOT 加载器。该功能可用于 RouterBOOT 调试和恢复。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

| Model | FCC ID |
| --- | --- |
| RBDisc-5nD | TV7LHG5NDM |

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备会产生、使用并可能辐射射频能量，如果未按说明安装和使用，可能会对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和开启设备来判断），建议用户尝试采取以下措施之一来纠正干扰：

- 重新调整接收天线的方向或位置。
- 增大设备与接收器之间的距离。
- 将设备连接到与接收器所连电路不同的插座上。
- 咨询经销商或有经验的无线电/电视技术人员以寻求帮助。
**FCC 警告：** 任何未经合规负责方明确批准的更改或修改，都可能导致用户失去操作该设备的权限。
本设备符合 FCC 规则第 15 部分的规定。其操作须满足以下两个条件：(1) 本设备不得产生有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致异常操作的干扰。
本设备及其天线不得与任何其他天线或发射器同地放置或协同工作。
**重要：射频辐射暴露。**
天线与职业用户之间必须保持至少 13 cm 的距离，与公众之间必须保持至少 28 cm 的距离。在此配置下，可满足 FCC 针对人群/非受控环境规定的辐射暴露限值。
**天线安装。警告：** 安装人员有责任确保在美国（或适用 FCC 规则的地区）使用授权天线时，仅使用已随本产品认证的天线。根据 FCC 规则 CFR47 part 15.204，严禁使用任何未随本产品认证的天线。安装人员应根据国家/地区法规并针对具体天线类型配置天线的输出功率级别。带连接器的设备必须由专业人员进行安装，以确保符合健康与安全要求。

## Innovation, Science and Economic Development Canada

| Model | IC |
| --- | --- |
| RBDisc-5nD | 7442A-LHG5NDM |

本设备符合加拿大工业部免许可 RSS 标准。其运行须满足以下两个条件：(1) 本设备不得产生干扰；(2) 本设备必须接受任何干扰，包括可能导致本设备运行异常的干扰。
Le présent appareil est conforme aux CNR d'Industrie Canada applicables aux appareils radio exempts de licence. L'exploitation est autorisée aux deux conditions suivantes : (1) l'appareil ne doit pas produire de brouillage, et (2) l'utilisateur de l'appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d'en compromettre le fonctionnement.

在 5150–5250 MHz 频段内工作的设备仅限室内使用，以降低对同信道移动卫星系统产生有害干扰的可能性。

在 5 150 至 5 250 MHz 频段内工作的设备仅限室内使用，以降低对使用相同信道的移动卫星系统造成有害干扰的风险。

本 B 类数字设备符合加拿大 ICES-003 标准。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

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

Mikrotīkls SIA 特此声明，无线电设备类型 RBDisc-5nD 符合指令 2014/53/EU。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products

**频段使用条款**

| 频率范围（适用于相应型号） | 使用的信道 | 最大输出功率（EIRP） | 限制 |
| --- | --- | --- | --- |
| 5470-5725 MHz | 100 - 140 | 27 dBm | 在所有欧盟成员国使用均不受任何限制 |

**客户有责任遵守当地国家法规，包括在法律允许的频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装！**

本 MikroTik 设备符合 ETSI 规定中 WLAN 最大发射功率限值。详细信息请参阅上文的《符合性声明》。 / This MikroTik device meets Maximum WLAN transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen WLAN- Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.
