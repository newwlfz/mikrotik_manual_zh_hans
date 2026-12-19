---
title: "wAP kit-series"
slug: /wap-kit-series
source: https://manual.mikrotik.com/hardware/wap-kit-series
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T21:27:17.997Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

:::info[本文涵盖]

- **[wAP LTE kit](https://mikrotik.com/product/wap_lte_kit_2024)**
- **wAP LTE kit US**
- **wAP 4G kit**
:::

该设备需要升级到 RouterOS v6.44.6 或最新版本，以确保符合当地监管机构的规定。

客户有责任遵守当地国家/地区的法规，包括在法定频率信道内运行、输出功率、线缆要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。

![wAP kit-series](/img/5e39899dfd23337d.webp)

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，请了解与电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵守所有国家法律和法规。
- 将接入点安装在任何墙面上的所有安装方法，均须获得当地管辖部门的认可。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计用于安装在室外立杆上，但也可在室内安装。开始安装前，请仔细阅读安装说明。未使用正确的硬件和配置，或未遵循正确的操作流程，可能导致人员处于危险境地并损坏系统。
- 仅使用制造商批准且可在本产品原包装中找到的电源和附件。
- 连接系统电源前，请阅读安装说明。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，并自行承担操作风险！
- 如果设备发生故障，请断开其电源。最快的断开方式是从电源插座中拔出电源插头。
- 客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。
- 本设备为 A 类设备。在家庭环境中，本产品可能产生无线电干扰，在此情况下，用户可能需要采取适当措施。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和运行位置与您的身体、职业用户或公众的距离不得小于 38 厘米。

## 快速入门 {#quickstart}

- 使用十字螺丝刀拧松固定底盖的螺钉（请参阅 ）。
- 插入 SIM 卡。
- 选择供电方案，可能的情况请参阅相关章节。
- 将以太网线连接到 PoE，并将以太网线的另一端连接到本 MikroTik 路由器。将随附的电源插入 PoE 供电器。
- 无线 AP 模式默认启用，你可以从计算机连接到以“MikroTik”开头的 SSID。配置界面可通过 Web 浏览器访问。地址为 http://192.168.88.1。
- 连接到无线网络，在 Web 浏览器中打开 http://192.168.88.1 以开始配置。
- 用户名：a*dmin*，默认没有密码，系统会自动将你登录到 Quick Set 界面（或对于某些型号，请查看贴纸上的用户名和无线密码）。
- 选择右侧的“Check for updates”按钮，并将 RouterOS 软件更新到最新版本，以确保最佳性能和稳定性。必须插入有效的 SIM 卡。
- 要自定义无线网络，可在“Network Name”字段中更改 SSID；
- 在屏幕左侧的“Country”字段中选择你的国家，以应用国家法规设置。
- 在“WiFi Password”字段中设置无线网络密码，密码长度必须至少为 8 个字符。
- 在右侧底部的“Password”字段中设置路由器密码，并在“Confirm Password”字段中重复输入，下次登录时将使用该密码。
- 选择“Apply Configuration”以保存更改。
- 如果无法连接互联网，请手动更新设备。
- 从 https://mikrotik.com/download 下载最新的 RouterOS 软件。
- 选择 MIPSBE 软件包，并将其保存到你的 PC。
- 再次连接，并在 **Files** 菜单中上传已下载的软件包。
- 重启设备。

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 扫描 QR 码并选择首选操作系统。
- 安装并打开应用程序。
- 默认情况下，IP 地址和用户名已预先填入。
- 选择 Connect 以通过无线网络与设备建立连接。
- 选择 Quick setup，应用程序将通过几个简单步骤引导完成所有基本配置设置。
- 可通过高级菜单完整配置所有必要设置。

## 供电 {#powering}

**PoE Input**

以太网端口支持 9-30 V 被动 PoE 供电。包装内含 24 V 电源适配器和 PoE 注入器。将随附的 PoE 注入器插入将在局域网中使用的路由器的第一个端口或 internet 端口（或直接插入笔记本电脑），并将以太网电缆连接到 PoE 注入器。将该以太网电缆的另一端连接到 wAP LTE 设备。将电源插入 PoE 注入器。

**电源插孔**

DC 插孔（外径 5.5 mm、内径 2 mm，母头，插针正极）支持 9-30 V 电源，设备附带 24 V 1.2 A 电源适配器。

**车载连接器**

车载连接器可用于通过汽车和公交车中的常规 12/24 V 连接为设备供电。插头有四个引脚：左下（黑色）为接地，右下为电源输入（红色）。上方两个引脚保留供将来使用。在 24 V 下，未安装 miniPCIe 时最大功耗为 6 W，miniPCIe 卡满载时为 8 W。

## 安装 {#mounting}

设备可通过多种方式安装：杆上、墙面、天花板，或放置在包装内随附的专用 MikroTik 支架中。包装内还包含钻孔模板和详细的安装说明，可帮助您完成以太网线缆的安装并固定到天花板或墙面。用于放置在吊顶板另一侧的钢制支架，以及两颗螺钉和墙锚。用于杆上安装的扎带或钢制卡箍。
该设备的 IP 防护等级为 IP54。室外安装时，确保所有线缆开口朝下。应使用 POE 注入器，并使用 Cat6 屏蔽线缆进行正确接地。使用和安装本设备时，请注意最大允许暴露量（MPE）安全距离，辐射体与身体之间至少保持 35 cm。**在桅杆或杆上安装：**

![RBFTC11 pole mounting diagram with numbered steps 1 to 6 for bracket, clamps and lid](/img/b21639053eb61552.webp)

** 建议使用电工胶带增加材料之间的摩擦力。*

- 将塑料扎带穿过孔洞，固定到钢制支架上。
- 将支架安装到设备上。
- 用螺钉将其紧固。
- 将设备安装到立杆或桅杆上并调整对齐。
- 将以太网线穿过开口，连接到以太网端口。
- 合上底部锁扣，并用螺钉固定。

建议使用扎带将以太网线缆固定到杆上，与设备的距离约为 38 cm。

![wAP 60G wall mounting diagram with numbered steps 1 to 8 for bracket, screws, cable and lid](/img/42ebcb18fdb0e686.webp)

**将设备安装到墙上：**

- 使用随附的模板标记钻孔位置。如有需要，也为以太网线缆钻孔。按实际情况对齐，具体取决于设备最终的安装方式。
- 如需要，插入膨胀螺栓，具体取决于墙体结构和材质。
- 将随附的钢制支架放置在墙面上。
- 使用螺钉将其固定到位。
- 将以太网线缆穿过开口，并连接到以太网端口。
- 将设备安装到钢制支架上
- 用螺钉将其固定到位。
- 合上底部卡扣。

避免将设备安装在低矮位置，否则将无法安装并合上底部卡扣。**安装到天花板上：**

![wAP 60G ceiling mounting diagram with numbered steps for the bracket and screws](/img/35cd19164cabfd89.webp)

包装中随附一个专用支架，用于安装到吊顶上。该支架由两部分组成，分别固定在吊顶板的两侧。

- 使用模板标记孔位。
- 将两个安装支架放置在标记位置。
- 使用螺钉将它们固定在一起。
如果安装在墙上，请以相同方式继续组装。

- 将网线穿过开口并连接到以太网端口。
- 将设备安装到钢制支架上。
- 用螺丝将其固定到位。
- 合上底部卡扣。

## 底部盖板 {#bottom-lid}

- 底盖通过防脱螺钉固定到位。
- 使用 Philips PH2 螺丝刀拧松螺钉，但不要将其完全拆下。

![Bottom lid of the device with the retaining screw](/img/b67c9df3c35b1165.webp)

- 朝背离设备的方向拉动盖板，将其取下。

![Bottom lid sliding off the device, arrow shows the removal direction](/img/0430222d528f3356.webp)

- Reassemble.

## 扩展槽和端口 {#extension-slots-and-ports}

- 内置 2 GHz 无线接入点模块，支持 AP/station/bridge/p2p 模式。
- 1 个 10/100 以太网端口，支持自动交叉/直通线缆校正（Auto MDI/X）。直通线或交叉线均可用于连接其他网络设备。以太网端口接受来自无源 PoE 注入器的 9-30 VDC 供电。
- miniPCIe 插槽和 SIM 插槽（不能分开使用），用于 3G/4G/LTE 调制解调器（部分套件包含）。

## MiniPCIe 插槽用法 {#minipcie-slot-usage}

设备配备 miniPCIe 插槽（也提供预装调制解调器的套件），用于 3G/4G/LTE 调制解调器。SIM 插槽用于配合 miniPCIe 调制解调器使用。SIM 插槽不能单独使用。
安装 miniPCIe 模块时，拧下电源插孔下方的两颗螺钉，并滑出 wAP PCB 板。插入 miniPCIe 调制解调器，并用已就位的两颗 Philips 螺钉固定。
将灰色 uFL 连接器连接到调制解调器的 MAIN 天线连接器，将黑色线缆连接到另一个（或 AUX）连接器。可为调制解调器使用外置天线，复位按钮旁有两个 SMA 安装孔；或者，如果希望将天线直接安装在外壳上，可先拆下两个塑料孔盖，然后将 SMA 天线安装在外壳底部。
将 wAP 板重新插入外壳并用先前拆下的螺钉固定后，将移动运营商提供的 SIM 卡插入 SIM 插槽，芯片朝上。该插槽支持 miniSIM（2FF）。SIM 插槽通过塑料卡扣防止 SIM 卡脱落。可按压卡扣，然后使用镊子或类似工具拉出 SIM 卡。

## 按钮和跳线 {#buttons-and-jumpers}

`reset` 按钮有三种功能：

- 启动期间按住此按钮，直到 LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开即可开启 CAP 模式。设备随后将查找 CAPsMAN 服务器（共 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（共 15 秒）。
无论使用上述哪种方式，如果在给设备通电之前按下按钮，系统将加载备份 RouterBOOT 加载器。适用于 RouterBOOT 调试和恢复。

## 配置 {#configuration}

选择“检查更新”按钮并将 RouterOS 软件更新至最新版本，以确保最佳性能和稳定性。RouterOS 除本文档所述内容外，还包含许多配置选项。建议访问 RouterOS 文档页面以熟悉各项功能：https://mt.lv/help。如果无法建立 IP 连接，可以使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接设备的 MAC 地址（默认情况下，来自互联网端口的所有访问均被阻止）。
可以从网络启动设备，以便在恢复时重新安装 RouterOS。此操作可通过第一个以太网端口完成。具体方法请参阅上文。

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

确保设备具有锁定包（来自制造商的固件版本），必须将其应用到最终用户设备以防止最终用户重新配置。产品将标有国家代码“-EG”。该设备需要升级到最新版本，以确保符合当地法规！最终用户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉所在地区将设备妥善运输至指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境提供合理保护，防止有害干扰。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备会产生、使用并可能辐射射频能量，如果未按照使用说明书安装和使用，可能对无线电通信造成有害干扰。在居民区使用本设备很可能造成有害干扰，此时用户须自行承担费用来纠正该干扰。

FCC 警告：未经合规责任方明确批准的任何更改或修改，均可能导致用户无权操作本设备。
本设备符合 FCC 规则第 15 部分的规定。操作须满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受收到的任何干扰，包括可能导致意外操作的干扰。本设备及其天线不得与任何其他天线或发射器位于同一位置，也不得与其协同工作。

**重要：射频辐射暴露。**
本设备符合 FCC 针对非受控环境规定的射频辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间应保持至少 38 cm 的距离。

| **Model** | **FCC ID** | **Contains FCC ID** |
| --- | --- | --- |
| wAP LTE kit | TV7WAPR2ND | TV7R11ELTE |
| wAP 4G kit | TV7WAPR2ND | TV7R11E4G |

*使用 CBRS 频段时，最终主机设备的 CBSD 类别将取决于所用的功率设置和天线增益。*

## Innovation, Science and Economic Development Canada

本设备包含免许可发射器/接收器，符合加拿大创新、科学和经济发展部（Innovation, Science and Economic Development Canada）制定的免许可 RSS 标准。运行须满足以下两个条件：

- 本设备不得产生干扰；
- 本设备必须接受任何干扰，包括可能导致设备异常运行的干扰。
本设备中包含的免许可发射器/接收器符合加拿大创新、科学和经济发展部针对免许可无线电设备适用的 CNR。其运行须满足以下两个条件：

- 该设备不得产生干扰；
- 该设备必须接受所受到的任何无线电干扰，即使该干扰……
本 A 类数字设备符合加拿大 ICES-003 的规定。

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

**重要：射频辐射暴露。**
本设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和操作本设备时，辐射器与身体任何部位之间的最小距离应为 38 cm。
本设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和操作本设备时，辐射器与身体任何部位之间的最小距离应为 38 cm。

| **Model** | **IC** | **Contains IC** |
| --- | --- | --- |
| wAP LTE kit | 7442A-WAPR2ND | TV7R11ELTE |
| wAP 4G kit | 7442A-WAPR2ND | 7442A-R11E4G |

## UKCA marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

| Частотный каналы | Мощность передатчика |
| --- | --- |
| 2400-2483.5 МГц | ≤10 Вт |

*Доступные частотные каналы могут различаться в зависимости от модели продукта и сертификации.

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

频率范围（最大输出功率）：2400-2483.5 MHz（30 dBm）。可用频率信道可能因型号和产品认证而异。

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

本设备的运行须满足以下两个条件：

- 该设备可能不会产生有害干扰，并且
- 该设备必须接受任何干扰，包括可能导致其非预期运行的干扰。
制造商：MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## 乌克兰国家通信与信息化监管委员会{#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

制造商：MikroTikls SIA，Brivibas gatve 214i，里加，拉脱维亚，LV1039。

Робоча частота (Максимальна вихідна потужність): 2400-2483.5 МГц (20 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Mikrotīkls SIA 特此声明，无线电设备类型 RouterBOARD 符合指令 2014/53/EU 的要求。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products

## WLAN/ GSM / WCDMA / LTE /

| Operating Frequency / Maximum output power Betriebsfrequenz / maximale Ausgangsleistung Fréquence de fonctionnement / puissance de sortie maximale Frequenza operativa / massima potenza di uscita Frecuencia de funcionamiento / potencia de salida máxima Рабочая частота / максимальная выходная мощность | WLAN | 2400-2483.5 MHz / / 20 dBm |
| --- | --- | --- |
| E-GSM-900 | 900 MHz / 33 dBm | |
| DCS-1800 | 1800 MHz / 30 dBm | |
| WCDMA Band I | 1922.4 MHz / 24 dBm ± 2.7 dB | |
| WCDMA Band VIII | 882.4 MHz / 24 dBm ± 2.7 dB | |
| LTE Band 1 (except 4G kit) | 2100 MHz / 23dBm ± 2.7 dB | |
| LTE Band 3 | 1800 MHz / 23dBm ± 2.7 dB | |
| LTE Band 7 | 2600 MHz / 23dBm ± 2.7 dB | |
| LTE Band 8 (except 4G kit) | 900 MHz / 23dBm ± 2.7 dB | |
| LTE Band 20 | 800 MHz / 23dBm ± 2.7 dB | |
| LTE Band 31 (only 4G kit) | 450 MHz / 23 dBm ± 2.7 dB | |
| LTE Band 38 | 2600 MHz / 23dBm ± 2.7 dB | |
| LTE Band 40 | 2300 MHz / 23dBm ± 2.7 dB | |
| LTE Band 42 (only 4G kit) | 3500 MHz / 23dBm ± 2.7 dB | |
| LTE Band 43 (only 4G kit) | 3700 MHz / 23dBm ± 2.7 dB | |

本 MikroTik 设备符合 ETSI 法规规定的 WLAN 和 LTE 最大发射功率限制。有关详细信息，请参阅上方的符合性声明。 This MikroTik device meets Maximum WLAN and LTE transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen WLAN- und LTE-Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN et LTE conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN e LTE in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN y LTE de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN и LTE в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.
