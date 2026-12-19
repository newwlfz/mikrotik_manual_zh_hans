---
title: "wAP LR9 kit"
slug: /wap-lr9-kit
source: https://manual.mikrotik.com/hardware/wap-lr9-kit
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T19:58:53.778Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/wap-lr9-kit-3d7d7f8e49c81c538a25bb1d03075c0e.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![wAP LR9 kit](/img/bb08cf678e80bbc2.webp)

## [wAP LR9 kit](https://mikrotik.com/product/wap_lr9_kit) (RBwAPR-2nD&R11e-LR9)

wAP 是一款小型防风雨设备，集成 LR9 卡，用于将 UDP 数据包转发到选定的服务器。

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，应了解电路相关危险，并熟悉防止事故的标准操作规范。
- 本产品的最终处置应按照所有国家法律法规执行。
- 在任何墙面上安装接入点的所有安装方法均须获得当地主管部门认可。
- 设备安装必须符合当地和国家电气规范。
- 本产品设计用于室外立杆安装，也可在室内安装。开始安装前，请仔细阅读安装说明。未使用正确的硬件和配置，或未遵循正确的操作规程，可能导致人员危险和系统损坏。
- 仅使用制造商认可且可在本产品原包装中找到的电源和配件。
- 将系统连接至电源前，请阅读安装说明。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家法规，包括在合法频率信道内运行、满足发射功率和布线要求，以及遵守动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。
- 本设备为 A 类设备。在家庭环境中，本产品可能造成无线电干扰，此时用户可能需要采取适当措施。

**射频辐射暴露：** 本 MikroTik 设备符合欧盟针对非受控环境规定的辐射暴露限制。无论职业用户还是公众，本 MikroTik 设备在安装和操作时，与身体的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

- 确保 ISP 允许硬件更换，并将分配自动 IP 地址。
- 打开底部盖板。
- 将外部天线连接到 SMA 连接器。
- 将设备连接到电源。
- 将您的设备连接到 MikroTik 无线网络。
- 配置必须通过无线网络使用网页浏览器或移动应用完成。或者，您可以使用 WinBox 配置工具 https://mt.lv/winbox。默认情况下，以太网端口访问被防火墙阻止。
- 连接到无线网络后，在网页浏览器中打开 `192.168.88.1` 以开始配置。
- 用户名：a*dmin*，默认没有密码（或者，对于某些型号，请查看贴纸上的用户名和无线密码）。
- 使用移动应用时，选择 Quick setup，它将通过六个简单步骤引导您完成所有必要配置。
- 在产品的标签上找到您的 LR Gateway ID，并将其注册到您的 Network Server 中。
- 使设备连接到 LR Network Server。
- 单击“Check for updates”按钮并将 RouterOS 软件更新到最新版本，设备需要具有可用的互联网连接。
- 更新后设置您所在的国家/地区，以应用国家/地区法规设置。
- 设置您的 WiFi 密码。
- 设置路由器密码。
- 产品的核心功能需要以下 RouterOS “npk” 包：lora、system。

## 扩展槽和端口 {#extension-slots-and-ports}

![wAP LR9 kit with the bottom lid open](/img/bb08cf678e80bbc2.webp)

- 10/100 以太网端口，支持自动交叉/直通线缆修正（Auto MDI/X）。可使用直通线或交叉线连接其他网络设备。
- 外部 SMA 天线接头已连接至 LR 卡。
- 指示设备电源状态的 LED。
- 指示无线网络活动的 LED。
- 汽车连接器。引脚定义：A - 保留供将来使用（橙色），B - 保留供将来使用（蓝色），C - 接地（黑色），D - 电源输入（红色）。
- 带集成 LR9 卡的 MiniPCIe 插槽。
- 集成无线模块，工作频率 2.4 GHz，支持 802.11b/g/n 协议。
- SIM 插槽。

## 供电 {#powering}

设备可通过以下方式供电：

- PoE → PoE
- 以太网端口支持无源 PoE 9-30 V DC ⎓。
- 直接输入电源插孔（外径 5.5 mm、内径 2 mm，母头，正极插针）支持 9-30 V DC⎓。
- 车载连接器支持 9-30 V DC⎓。
最大负载下的功耗可达 7 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 PoE+DATA 端口。
- 将本地网络 (LAN) 的以太网线连接到 PoE 适配器。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 安装 {#mounting}

该设备可通过多种方式安装：杆上、墙面、天花板，也可放置在随包装附带的 MikroTik 专用支架中。包装内还包含带详细安装说明的钻孔模板，可帮助您完成以太网线缆的安装以及将其固定到天花板或墙面。钢制支架可放在下垂式天花板吊顶板的另一侧，另配有两颗螺钉和墙塞。用于杆上安装的扎带或钢制卡箍。

该设备的 IP 防护等级为 IP54。在室外安装时，请确保所有线缆开口均朝向下方。建议使用 POE injector，并使用 Cat6 屏蔽线缆进行正确接地。使用和安装该设备时，请注意最大允许暴露（MPE）安全距离，辐射体与人体之间至少保持 20 cm 的距离。

在天线杆或立杆上安装：

建议使用电工胶带以增大材料之间的摩擦力。

![RBFTC11 pole mounting diagram with numbered steps 1 to 6 for bracket, clamps and lid](/img/b21639053eb61552.webp)

- 将塑料扎带穿过孔洞，固定到钢制支架上。
- 将支架安装到设备上。
- 用螺钉将其紧固。
- 将设备安装到立杆或桅杆上并调整对齐。
- 将以太网线穿过开口，连接到以太网端口。
- 合上底部锁扣，并用螺钉固定。

建议使用扎带将以太网线缆固定在立杆上，固定点距设备约 30 cm。

将设备安装到墙上：

![wAP 60G wall mounting diagram with numbered steps 1 to 8 for bracket, screws, cable and lid](/img/42ebcb18fdb0e686.webp)

- 使用随附的模板标记钻孔位置。如有需要，也为以太网线缆钻孔。按实际情况对齐，具体取决于设备最终的安装方式。
- 如需要，插入膨胀螺栓，具体取决于墙体结构和材质。
- 将随附的钢制支架放置在墙面上。
- 使用螺钉将其固定到位。
- 将以太网线缆穿过开口，并连接到以太网端口。
- 将设备安装到钢制支架上
- 用螺钉将其固定到位。
- 合上底部卡扣。

避免将设备安装在低矮的地面位置，否则将无法安装并合上底部卡扣。

安装到天花板上：

![wAP 60G ceiling mounting diagram with numbered steps for the bracket and screws](/img/35cd19164cabfd89.webp)

包装中随附一个专用支架，用于安装到吊顶上。该支架由两部分组成，分别固定在吊顶板的两侧。

- 使用模板标记孔位。
- 将两个安装支架放在标记位置上。
- 用螺丝将它们固定在一起。
- 如果安装在墙面上，按相同方式继续组装。

- 将以太网线缆延伸穿过开口并连接到以太网端口。
- 将设备安装到钢制支架上。
- 用螺钉将其固定到位。
- 关闭底部卡扣。

## 底部盖板 {#bottom-lid}

- 底盖由防丢螺丝固定到位。

![wAP LR2 kit case with an arrow at the bottom lid](/img/0d1777eb306bd477.webp)

- 使用 Torx T20 螺丝刀拧松该螺丝，但不要将螺丝完全拆下。

![wAP LR2 kit bottom lid with the captive Torx screw](/img/fda7738b33a2c690.webp)

- 朝背离设备的方向拉动盖板，将其取下。

![wAP LR8G kit with the bottom lid sliding off](/img/d57e2bacdcc55d28.webp)

- Reassemble.

## 配置 {#configuration}

要配置 LR，请连接设备并使用网页浏览器登录，或使用移动应用程序。按以下两个简单步骤操作：
**第一步：**

- 登录后将默认选中 Quick Set，请切换到屏幕右侧的 WebFig。如果通过移动应用进行配置，则点击屏幕右侧的齿轮图标以打开高级菜单。
- 在左侧菜单中找到并选择“Lora”部分。
- 在新打开的窗口中选择 Servers 选项卡。
- 点击 + 添加新的服务器配置。
- 将出现一个新窗口，需要输入：
Name：（服务器名称）
Address：（服务器地址）
Up port：（通常为 1700）
Down port：（通常为 1700）

- 点击 OK 保存。
**第二步：**

- 在上一窗口中，选择 Device 选项卡。
- 双击或点按该行进行配置。
- 在下拉菜单中选择之前输入的网络。
- 点击 Enable 按钮以启用网关。
- 点击 OK 保存。
- 配置完成。
建议点击 QuickSet 菜单中的“Check for updates”按钮，因为将 RouterOS 软件更新到最新版本可确保最佳性能和稳定性。对于无线型号，请确保已选择设备将使用的国家/地区，以符合当地法规。
除本文档所述内容外，RouterOS 还包含许多配置选项。建议从这里开始熟悉各项功能：https://mt.lv/help 如果无法进行 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，Internet 端口的所有访问均被阻止）。
为便于恢复，可以将设备引导以进行重新安装，请参阅 部分。

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 扫描二维码并选择所需操作系统。
- 安装并打开应用程序。
- 默认情况下，IP 地址和用户名已预先填入。
- 点击 Connect，通过无线网络建立与设备的连接。
- 选择 Quick setup，应用程序将通过几个简单步骤引导你完成所有基本配置设置。
- 可使用高级菜单全面配置所有必要设置。

## 天线使用 {#antenna-usage}

建议使用外置天线，即“LoRa Antenna kit”，可单独购买。天线套件配有抱杆安装件和线缆，可直接与 LR 卡配合使用。https://mikrotik.com/product/lora_antenna_kit
位于底部舱门下方的 SMA 连接器已连接至 LR 卡，可直接使用。有关如何拆下舱门的说明，请参阅相应章节。

请在设备关闭时连接和断开天线！

**内置天线** 2 dBi 可用于到网关距离小于 1km 的部署场景。默认情况下，天线未连接到卡！要使用内置天线：

- 打开底部舱门（参见 ""）。

![wAP LR8G kit with the screw removed to open the case](/img/7202d8bf8949c9a8.webp)

- 使用 PH2 螺丝刀卸下螺钉。
- 从底部拆下上壳，将两侧向相反方向滑动。

![wAP LR8G kit with the board sliding out of the upper case](/img/a69174da52b6ff73.webp)

- 找到内部天线线缆，将其替换为 LR 卡上的 SMA 线缆连接器。

![R11e-LR9 card with the antenna cable and SMA connector, with the connector circled](/img/a9ac9728a5604913.webp)

- Reassembly.

## 按钮和跳线 {#buttons-and-jumpers}

`reset` 按钮有三种功能：

- 启动期间按住此按钮，直到 LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开即可开启 CAP 模式。设备随后将查找 CAPsMAN 服务器（共 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（共 15 秒）。
无论使用上述哪种方式，如果在给设备通电之前按下按钮，系统将加载备份 RouterBOOT 加载器。适用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装包含随设备附带的以下配件：

- EU/US 开关电源 24 V ⎓，0.8 A，19.2 W，85.3 %，VI，线缆：150 cm Hor CMC。
- WAP 桌面支架。
- WAP 户外外壳支架 AL，白色。
- POE 注入器线缆。
- 线缆（H4130-04PDB000R 3 mm 2x2P Housing）至（StripJacket 5 cm+WireEnd Strip/Tin 1 cm）24 AWG。
- 软管卡箍，35-70 mm，W4。
- K-52 紧固套件。
- WAP-drill-template，纸质宣传册。

## 操作系统支持 {#operating-system-support}

设备支持 RouterOS v7 及以上版本。具体的出厂安装版本列在 `/system resource` 中。其他操作系统尚未经过测试。
RouterOS 的 LR 支持仅限于 MikroTik LR 卡，不支持第三方 Lora 卡。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

| Model | FCC ID | Contains FCC ID |
| --- | --- | --- |
| RBwAPR-2nD&R11e-LoRa9 | TV7WAPR2ND | TV7LR9 |

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境提供合理保护，防止有害干扰。

本设备会产生、使用并可能辐射射频能量，如果未按照使用说明书安装和使用，可能对无线电通信造成有害干扰。在居民区使用本设备很可能造成有害干扰，此时用户须自行承担费用来纠正该干扰。

**FCC 警告：** 任何未经合规责任方明确批准的变更或修改，均可能导致用户无权操作本设备。
本设备符合 FCC 规则 Part 15 的规定。操作须满足以下两个条件：（1）本设备不得造成有害干扰；（2）本设备必须接受任何接收到的干扰，包括可能导致非预期操作的干扰。本设备及其天线不得与其他任何天线或发射器共址或联合运行。

**重要提示：射频辐射暴露。**
本设备符合 FCC 针对非受控环境规定的射频辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间应保持至少 20 cm 的距离。

## Innovation, Science and Economic Development Canada

| Model | IC | Contains IC |
| --- | --- | --- |
| RBwAPR-2nD&R11e-LoRa9 | 7442A-WAPR2ND | 7442A-LR9 |

本设备符合 Industry Canada 免许可 RSS 标准。操作须满足以下两个条件：（1）本设备不得造成干扰；（2）本设备必须接受任何干扰，包括可能导致本设备非预期操作的干扰。
本设备符合加拿大工业部适用于免许可无线电设备的 CNR。本设备的使用须满足以下两个条件：（1）本设备不得产生干扰，且（2）本设备用户必须接受所受到的任何无线电干扰，即使该干扰可能影响其正常运行。

本 A 类数字设备符合加拿大 ICES-003。

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

**重要提示：射频辐射暴露。**
本设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和使用本设备时，辐射体与身体任何部位之间应保持至少 20 cm 的距离。
本设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和使用本设备时，辐射体与身体任何部位之间应保持至少 20 cm 的距离。

## UKCA marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

| Частотный диапазон | Мощность передатчика |
| --- | --- |
| 2400-2483.5 МГц | ≤100 мВт |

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

Робоча частота (Максимальна вихідна потужність): 2480-2483.5 МГц (20 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Mikrotīkls SIA 特此声明，无线电设备型号 RB912R-2nD-LTm 符合指令 2014/53/EU。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products

## WLAN / LR

| **WLAN** | Operating Frequency / Maximum output power Betriebsfrequenz / maximale Ausgangsleistung Fréquence de fonctionnement / puissance de sortie maximale Frequenza operativa / massima potenza di uscita Frecuencia de funcionamiento / potencia de salida máxima Рабочая частота / максимальная выходная мощность | 2400-2483.5 MHz / 20 dBm |
| --- | --- | --- |
| **LR** | 2403-2479 MHz / 20 dBm | |

本 MikroTik 设备符合 ETSI 法规规定的最大发射功率限值。详情请参阅上文的符合性声明 / Dieses MikroTik-Gerät erfüllt die maximalen Sendeleistung Grenzwerte gemäß ETSI-Vorschriften. Weitere Informationen finden Sie oben in der Konformitätserklärung / Cet appareil MikroTik respecte les limites de puissance de transmission maximale conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti di potenza massima di trasmissione in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los valores límite de potencia máxima de transmisión de acuerdo con la normativa ETSI. Para obtener información más detallada, consulte la Declaración de conformidad anterior / Это устройство MikroTik соответствует предельным значениям максимальной мощности передачи в соответствии с правилами ETSI. Для получения более подробной информации см. Декларацию соответствия выше.
