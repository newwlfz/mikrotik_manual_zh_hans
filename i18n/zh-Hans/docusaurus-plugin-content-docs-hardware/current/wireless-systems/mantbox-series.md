---
title: "mANTBox-series"
slug: /mantbox-series
source: https://manual.mikrotik.com/hardware/mantbox-series
captured_at: '2026-12-21T07:33:13.116Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

:::info[本文涵盖]

- **[mANTBox 15s](https://mikrotik.com/product/RB921GS-5HPacD-15S)** (RB921GS-5HPacD-15S)
- **[mANTBox 2 12s](https://mikrotik.com/product/mantbox_2_12s)** (RB911G-2HPnD-12S)
- **[mANTBox 19s](https://mikrotik.com/product/RB921GS-5HPacD-19S)** (RB921GS-5HPacD-19S)
:::

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，应了解电路相关的危险，并熟悉防止事故的标准做法。
- 在将系统连接到电源之前，请阅读安装说明。
- 本设备应由经过培训的合格人员按照本安装说明进行安装。安装人员负责取得当地主管机构/检验部门对安装结构完整性所要求的任何当地或国家安全检查。
- 在任何墙面上安装接入点的所有安装方式均须获得当地管辖部门的认可。
- 设备的安装必须符合当地和国家的电气规范。
- 本设备用于在室外安装于立杆上。开始安装前请仔细阅读安装说明。
- 未使用正确的硬件和配置，或未遵循正确的操作步骤，可能导致人员处于危险境地，并对系统造成损坏。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负。
- 本设备需要升级到 RouterOS v6.48.3 或最新版本，以确保符合当地主管机构的规定。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

- 打开外壳；
- 用网线将设备连接到随附 PoE 注入器的 data+power 端；
- 将 PoE 注入器的 data 端连接到计算机；
- 将电源适配器连接到 PoE 注入器；
- 通过 **WebFig** 在 Web 浏览器中或使用 **WinBox** 工具（https://mt.lv/WinBox）配置设备；**提供多种配置方式以确保可访问性；**
- 打开 http://192.168.88.1 访问 **WebFig**；对于 **WinBox**，请下载该工具，转到 **Neighbors** 选项卡并点击 MAC 地址。用户名为“**admin**”，密码为空（某些型号的用户名和无线密码请查看贴纸）；
- 点击“Check for updates”按钮并将 RouterOS 更新到最新版本。必须插入有效的 SIM 卡并具有可用的 Internet 连接；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，即可确保获得最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 供电 {#powering}

设备附带 24 V 0.8 A 电源适配器。可使用随附的 PoE 注入器或电源插孔供电。两种供电方式下，设备均接受 8-30 V 电压。设备在 24 V 时的最大功耗为 11 W，各型号的具体功耗如下所示。

mANTBox 15s (RB921GS-5HPacD-15S)- 13 W

mANTBox 2 12s (RB911G-2HPnD-12S)- 11 W

mANTBox 19s (RB921GS-5HPacD-19S)- 13 W

## 配置 {#configuration}

建议点击“Check for updates”按钮，将 RouterOS 软件更新到最新版本，以确保最佳性能和稳定性。RouterOS 除了本文档所述内容外，还包含许多配置选项。建议访问 RouterOS 文档页面以熟悉这些功能：https://mt.lv/help 如果没有可用的 IP 连接，可以使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自互联网端口的所有访问均被阻止）。

## 安装 {#mounting}

mANTbox 12s 和 15s 随附 QuickMount 适配器，可使用随附的螺丝将其固定在墙上，或使用随附的金属安装环将其固定在立杆上。QuickMount 支持对设备进行水平和垂直调节。

- 将 quick mount 安装到设备背面。
![使用 quickMOUNT 支架固定在立杆上的 mANTBox](/img/c2aeb3d4527b034d.jpg)

## [mANTBox 2 12s](https://mikrotik.com/product/mantbox_2_12s) (RB911G-2HPnD-12S)

![mANT antenna on a pole with the bracket, numbered arrows at the bolts and clamp](/img/f1b9c851a1837362.webp)

- 将设备固定到立杆上。
- 使用随附的钢制卡箍将其固定。夹持直径为 35 – 70 mm。
![固定在立杆上的 quickMOUNT PRO 支架特写](/img/006d6b97c4c91436.webp)
- 避免将松动的以太网线连接到以太网端口，应将线缆固定在墙壁或立杆上，以免线缆的重量拉拽端口。建议在距离设备 2m 以内固定以太网线。这可确保线缆不会因其重量而损坏端口，也不会脱落。
建议使用 Cat6 屏蔽线缆。
警告！本设备的安装和操作应保证设备与人体之间的最小距离为 25 cm。在住宅环境中操作本设备可能会造成无线电干扰。

mANTbox 19s 随附金属立杆支架，可夹持在金属立杆上。

- 将安装底座固定到设备背面。
- 使用安装支架将设备固定到立杆上。
- 用支架和螺钉固定设备。
![mANT 19S 天线通过支架安装在立杆上，螺栓处有带编号的箭头](/img/605f9373d3b55718.webp)
- 调整所需的对准方向。

请勿将松动的以太网线缆连接到以太网端口，应将线缆固定在墙壁或立杆上，以免线缆重量拉扯端口。建议在距设备 2m 以内固定以太网线缆。这样可以确保线缆不会因自身重量损坏端口，也不会脱落。可以通过打开盖子将接地线连接到设备，盖子内设有接地螺钉。

## 接地 {#grounding}

安装基础设施（塔和桅杆）以及路由器本身必须正确接地。设备在机箱门后设有接地线固定螺丝。将接地线连接到接地螺丝，然后将接地线的另一端连接到已接地的桅杆。这样可以大幅降低 ESD 和雷击损坏的风险。

![Wing nut at the grounding screw behind the case door, with the ground symbol](/img/9d368495fcc09e4b.webp)

设备包含接地连接（标记为 ⏚）。

## 打开盖子 {#opening-cover}

打开盖子时，请手动逆时针旋转松不脱螺钉并将其提起。

![Drawing of the antenna cover with the captive screw](/img/c9aa40a174a2b89d.webp)

## 扩展槽和端口 {#extension-slots-and-ports}

- 内置无线接口，2x2 MIMO，支持 AP/station/bridge 模式。
- 一个 10/100/1000 千兆以太网端口，支持自动交叉/直通线缆纠正（Auto MDI/X），因此可以使用直通线或交叉线连接到其他网络设备。该以太网端口支持从无源 PoE 注入器接受 8-30V DC 供电。
- 一个 SFP 端口，用于 1.25GBit 模块，支持 DDMI。

## 按钮和跳线 {#buttons-and-jumpers}

`reset` 按钮具有以下功能：

- 在启动期间按住此按钮，直到 LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置（总计 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开可开启 CAP 模式。设备现在将查找 CAPsMAN 服务器（总计 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（总计 15 秒）。
无论使用上述哪种选项，如果在设备通电前按下按钮，系统将加载备份 RouterBOOT 加载程序。可用于 RouterBOOT 调试和恢复。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## 型号：RB921GS-5HPacD-15S (mANTBox 15s), RB921GS-5HPacD-19S (mANTBox 19s) {#models-rb921gs-5hpacd-15s-mantbox-15s-rb921gs-5hpacd-19s-mantbox-19s}

### Federal Communication Commission Interference Statement

| Model | FCC ID |
| --- | --- |
| RB921GS-5HPacD-15S | TV7RB921G-5HPACD |
| RB921GS-5HPacD-19S | TV7RB921G-5HPACD |

本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境提供合理保护，防止有害干扰。

本设备产生、使用并可辐射射频能量，如未按说明书安装和使用，可能对无线电通信造成有害干扰。在居住区使用本设备很可能造成有害干扰，在此情况下，用户需自行承担费用纠正干扰。

**FCC 警告：** 未经合规责任方明确批准的任何更改或修改，都可能导致用户无权操作本设备。

本设备符合 FCC 规则第 15 部分的规定。其运行须满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致意外运行的干扰。

注意：本设备已在外围设备上使用屏蔽电缆进行测试。必须使用屏蔽电缆连接本设备，以确保合规。

**天线安装警告：** 安装人员有责任确保在美国（或适用 FCC 规则的地区）使用已授权的天线时，仅使用经本产品认证的天线。安装人员应根据所在国家/地区的法规以及天线类型配置天线的输出功率。对于带连接器的设备，必须由专业人员进行安装，以确保符合健康和安全要求。

**重要提示：射频辐射暴露。**
天线与职业用户之间必须保持至少 20 cm 的距离。在此配置下，可满足 FCC 针对非受控环境/公众设定的辐射暴露限值。

### Innovation, Science and Economic Development Canada

| Model | IC |
| --- | --- |
| RB921GS-5HPacD-15S | 7442A-921G5HPACD |
| RB921GS-5HPacD-19S | 7442A-921G5HPACD |

本设备包含符合加拿大创新、科学和经济发展部免许可 RSS 标准的免许可发射器/接收器。操作须符合以下两个条件：(1) 本设备不得造成干扰。(2) 本设备必须接受任何干扰，包括可能导致设备运行异常的干扰。

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes : 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

本 A 类数字设备符合加拿大 ICES-003。

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

在 5150–5250 MHz 频段内工作的设备仅限室内使用，以降低对同信道移动卫星系统产生有害干扰的可能性。

在 5 150 至 5 250 MHz 频段内工作的设备仅限室内使用，以降低对使用相同信道的移动卫星系统产生有害干扰的风险。

**天线安装警告：** 安装人员有责任确保，在加拿大（或适用 IC 规则的地区）使用经授权的天线时，仅使用已通过该产品认证的天线。安装人员应根据所在国家/地区的规定以及天线类型，配置天线的输出功率级别。带连接器的设备必须由专业人员安装，以确保符合健康与安全要求。

**重要提示：射频辐射暴露。**
天线与职业用户之间必须保持至少 20 cm 的距离。在此配置下，可满足 FCC 针对非受控环境/公众设定的辐射暴露限值。

### UKCA Marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

### 欧亚符合性标志 {#eurasian-conformity-mark}

| Частотный каналы | Мощность передатчика |
| --- | --- |
| 5150-5350 МГц, 5650-5850 МГц | ≤10 Вт |

*Доступные частотные каналы могут различаться в зависимости от модели продукта и сертификации.

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

### Norma Oficial Mexicana

频率范围（最大输出功率）：5725-5850 MHz（30 dBm）。可用频率信道因型号和产品认证而异。

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

本设备的运行须满足以下两个条件：

本设备或装置可能不会造成有害干扰，并且。
本设备必须接受任何干扰，包括可能导致其非预期操作的干扰。

制造商：MikroTikls SIA，Brivibas gatve 214i，Riga，LV-1039，Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

### 乌克兰国家通信与信息化监管委员会 {#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

制造商：MikroTikls SIA，Brivibas gatve 214i，里加，拉脱维亚，LV1039。

Робоча частота (Максимальна вихідна потужність): 5150-5250 МГц (23 дБм), 5250-5350 МГц (20 дБм), 5470-5725 МГц (27 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

### CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Mikrotīkls SIA 特此声明，无线电设备类型 RouterBOARD 符合指令 2014/53/EU 的要求。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products

#### 频段使用条款 {#frequency-bands-terms-of-use}

| 频率范围（适用于相应型号） | 使用信道 | 最大输出功率（EIRP） | 限制 |
| --- | --- | --- | --- |
| 5150-5250 MHz | 26 - 48 | 23 dBm | 仅限室内使用* |
| 5250-5350 MHz | 52 - 64 | 20 dBm | 仅限室内使用* |
| 5470-5725 MHz | 100 - 140 | 27 dBm | 在所有欧盟成员国使用不受限制 |

**客户有责任遵守当地国家法规，包括在法律允许的频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装！**

本 MikroTik 设备符合 ETSI 规定中 WLAN 最大发射功率限值。详细信息请参阅上文的《符合性声明》。 / This MikroTik device meets Maximum WLAN transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen WLAN- Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.

## 型号：RB911G-2HPnD-12S (mANTBox 2 12s) {#models-rb911g-2hpnd-12s-mantbox-2-12s}

### Federal Communication Commission Interference Statement

| Model | FCC ID |
| --- | --- |
| RB911G-2HPnD-12S | TV7RB911G2HPND |

本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境提供合理保护，防止有害干扰。

本设备会产生、使用并可能辐射射频能量，如果未按照使用说明书安装和使用，可能对无线电通信造成有害干扰。在居民区使用本设备很可能造成有害干扰，此时用户须自行承担费用来纠正该干扰。

**FCC 警告：** 未经合规责任方明确批准的任何更改或修改，都可能导致用户无权操作本设备。

本设备符合 FCC 规则第 15 部分的规定。其运行须满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致意外运行的干扰。

注意：本设备已在外围设备上使用屏蔽电缆进行测试。必须使用屏蔽电缆连接本设备，以确保合规。

**天线安装警告：** 安装人员有责任确保在美国（或适用 FCC 规则的地区）使用已授权的天线时，仅使用经本产品认证的天线。安装人员应根据所在国家/地区的法规以及天线类型配置天线的输出功率。对于带连接器的设备，必须由专业人员进行安装，以确保符合健康和安全要求。

**重要：射频辐射暴露。**
本设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间应保持至少 20 cm 的距离。

### Innovation, Science and Economic Development Canada

IC: 7442A-911G2HPND

本设备包含符合加拿大创新、科学和经济发展部免许可 RSS 标准的免许可发射器/接收器。操作须符合以下两个条件：(1) 本设备不得造成干扰。(2) 本设备必须接受任何干扰，包括可能导致设备运行异常的干扰。

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes : 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

本 A 类数字设备符合加拿大 ICES-003。

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

**天线安装警告：** 安装人员有责任确保，在加拿大（或适用 IC 规则的地区）使用经授权的天线时，仅使用已通过该产品认证的天线。安装人员应根据所在国家/地区的规定以及天线类型，配置天线的输出功率级别。带连接器的设备必须由专业人员安装，以确保符合健康与安全要求。

**重要：射频辐射暴露。**
本设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间应保持至少 20 cm 的距离。

### UKCA Marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

### 欧亚符合性标志 {#eurasian-conformity-mark-1}

| Частотный каналы | Мощность передатчика |
| --- | --- |
| 2400-2483.5 МГц | ≤10 Вт |

*Доступные частотные каналы могут различаться в зависимости от модели продукта и сертификации.

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

### Norma Oficial Mexicana

频率范围（最大输出功率）：2400-2483.5 MHz（30 dBm）。可用频率信道可能因型号和产品认证而异。

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

本设备的运行须满足以下两个条件：

本设备或装置可能不会造成有害干扰，并且。
本设备必须接受任何干扰，包括可能导致其非预期操作的干扰。

制造商：MikroTikls SIA，Brivibas gatve 214i，Riga，LV-1039，Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

### 乌克兰国家通信与信息化监管委员会 {#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine-1}

制造商：MikroTikls SIA，Brivibas gatve 214i，里加，拉脱维亚，LV1039。

Робоча частота (Максимальна вихідна потужність): 2400-2483.5 МГц (30 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

### CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

兹此，Mikrotīkls SIA 声明无线电设备型号 RB911G-2HPnD-12S 符合指令 2014/53/EU。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products

#### 频段使用条款 {#frequency-bands-terms-of-use-1}

| **频率范围（适用型号）** | **使用的信道** | **最大输出功率（EIRP）** | **限制** |
| --- | --- | --- | --- |
| 2412-2472 MHz | 1 - 13 | 20 dBm | 在所有欧盟成员国使用均不受任何限制 |

**客户有责任遵守当地国家法规，包括在法律允许的频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装！**

本 MikroTik 设备符合 ETSI 法规规定的最大发射功率限制。详细信息请参阅上方的符合性声明。 / This MikroTik device meets Maximum TX power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen Sendeleistungsgrenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben in der Konformitätserklärung. Nähere Informationen finden Sie oben in der Konformitätserklärung / Cet appareil MikroTik respecte les limites de puissance TX maximale via les réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik soddisfa i limiti di potenza massima TX tramite le normative ETSI. Per informazioni più dettagliate consultare la Dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia TX a través de las normas ETSI. Para obtener información más detallada, consulte la Declaración de conformidad anterior / Это устройство MikroTik соответствует ограничениям максимальной мощности передачи согласно правилам ETSI. Для получения более подробной информации см. Декларацию соответствия выше.
