---
title: "wAP LR2 kit"
slug: /wap-lr2-kit
source: https://manual.mikrotik.com/hardware/wap-lr2-kit
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T19:58:53.778Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/wap-lr2-kit-fa62f79311e938de232ecbc315ce427d.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![wAP LR2 kit](/img/579445f9629a4c7e.jpg)

## [wAP LR2 kit](https://mikrotik.com/product/wap_lr2) (RBwAPR-2nD&R11e-LR2)

wAP 是一款小巧的防风雨设备，内置 LR2 卡。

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

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

- 确保 ISP 允许硬件更换并会自动分配 IP 地址。
- 打开底部盖子（参见 ""）。
- 将外部天线连接到 SMA 连接器（参见 ""）。
- 将设备连接到电源（参见 ""）。
- 使用您的设备连接到 MikroTik 无线网络
- 必须通过无线网络使用 Web 浏览器或移动应用程序进行配置 -（参见 ""）。或者，您也可以使用 WinBox 配置工具 https://mt.lv/winbox。默认情况下，以太网端口访问被防火墙阻止。
- 连接到无线网络后，在 Web 浏览器中打开 `192.168.88.1` 开始配置。
- 用户名：a*dmin*，默认没有密码（对于某些型号，请查看贴纸上的用户名和无线密码）。
- 使用移动应用程序时，选择 Quick setup，它将通过六个简单步骤引导您完成所有必要配置。
- 在产品标签上找到 LR Gateway ID，并将其注册到您的 Network Server 中。
- 要使设备连接到 LR Network Server，请参见 ""。
- 点击“Check for updates”按钮，将 RouterOS 软件更新到最新版本；设备需要有活动的互联网连接。
- 更新后设置您所在的国家/地区，以应用国家法规设置。
- 设置您的 WiFi 密码。
- 设置路由器密码。
- 产品的核心功能需要以下 RouterOS “npk” 软件包：lora、system。

![WinBox Quick Set with Country, Wi-Fi password, Check For Updates and system password fields circled](/img/8a33ad1fe4c43635.webp)

## 扩展槽和端口 {#extension-slots-and-ports}

- 10/100 以太网端口，支持自动交叉/直通线缆纠正（Auto MDI/X）。连接其他网络设备时，直通线或交叉线均可使用。
- 外部 SMA 天线连接器已连接到 LR 卡。
- 汽车连接器。引脚定义：A - 预留供将来使用（橙色），B - 预留供将来使用（蓝色），C - 接地（黑色），D - 电源输入（红色）。
- 带集成 LR2 卡的 MiniPCIe 插槽。
- 集成无线模块，工作在 2.4 GHz，采用 802.11b/g/n 协议。
- Mini-SIM 插槽。

## 供电 {#powering}

设备可通过以下方式供电：

- 以太网端口支持无源 PoE 9-30 V DC ⎓。
- 直流输入电源插孔（外径 5.5 mm、内径 2 mm，母头，正极插头）支持 9-30 V DC⎓。
- 汽车连接器 9-30 V DC⎓。
最大负载下的功耗可达 8 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 PoE+DATA 端口。
- 将本地网络 (LAN) 的以太网线连接到 PoE 适配器。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 安装 {#mounting}

该设备可以通过多种方式安装：杆上、墙上、天花板上，也可以放置在随附的专用 MikroTik 支架中。包装中还包括带有详细安装说明的钻孔模板，可帮助您完成以太网电缆的敷设，并将其固定到天花板或墙壁上。此外还包含用于放置在吊顶天花板另一侧的钢制支架、两颗螺钉和墙壁锚栓，以及用于杆上安装的扎带或钢制卡箍。

该设备的 IP 防护等级为 IP54。在户外安装时，请确保所有电缆开口朝下。建议使用 PoE 注入器和 Cat6 屏蔽电缆进行正确接地。使用和安装此设备时，请注意最大允许暴露（MPE）安全距离，辐射器与人体之间的最小距离为 20 cm。

在桅杆或杆上安装：

建议使用电工胶带以增加材料之间的摩擦力。

![RBFTC11 pole mounting diagram with numbered steps 1 to 6 for bracket, clamps and lid](/img/b21639053eb61552.webp)

- 将塑料扎带穿过孔洞，安装到钢制支架上。
- 将支架安装到设备上。
- 用螺丝固定。
- 将设备安装到立杆或桅杆上并调整对齐。
- 将以太网线穿过开口，连接到以太网端口。
- 合上底部锁扣，并用螺丝固定。
建议使用扎带将以太网线固定到立杆上，固定点距设备约 30 cm。

将设备安装到墙壁上：

![wAP 60G wall mounting diagram with numbered steps 1 to 8 for bracket, screws, cable and lid](/img/42ebcb18fdb0e686.webp)

- 使用随附的模板标记钻孔位置。如有需要，同时标记以太网线缆的孔位。请根据设备的最终安装方式相应调整对齐位置。
- 如有需要，插入膨胀管，具体取决于墙体结构和材质。
- 将随附的钢制支架放置到墙面上。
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

- 底盖由防脱螺钉固定到位。

![wAP LR2 kit case with an arrow at the bottom lid](/img/0d1777eb306bd477.webp)

- 使用 Torx T20 螺丝刀将其拧松，但不要完全取下螺钉。

![wAP LR2 kit bottom lid with the captive Torx screw](/img/fda7738b33a2c690.webp)

- 朝背离设备的方向拉动盖板，将其取下。

![wAP LR2 kit with the bottom lid sliding off, arrow showing direction](/img/be3a042d3ac48e4c.webp)

- Reassemble.

## 配置 {#configuration}

要为 LR 设置配置，请连接设备并使用网页浏览器登录，或使用移动应用。只需遵循两个简单步骤：
**第一步：**

- 登录后默认选中 Quick Set，请切换到屏幕右侧的 WebFig。如果通过移动应用进行配置，则点击屏幕右侧的齿轮图标以打开高级菜单。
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

- 在上一窗口中选择 Device 选项卡。
- 双击或点击该行进行配置。
- 在下拉菜单中选择先前输入的网络。
- 点击 Enable 按钮以启用网关。
- 点击 OK 保存。
- 配置完成。
建议点击 QuickSet 菜单中的“Check for updates”按钮，因为将 RouterOS 软件更新到最新版本可确保最佳性能和稳定性。对于无线型号，请确保已选择设备将使用的国家/地区，以符合当地法规。
除了本文档中描述的内容外，RouterOS 还包含许多配置选项。建议从这里开始熟悉各项功能：https://mt.lv/help 如果 IP 连接不可用，可以使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，Internet 端口的所有访问均被阻止）。
出于恢复目的，可以启动设备以进行重新安装，请参阅 节。

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 扫描 QR 码并选择首选操作系统。
- 安装并打开应用程序。
- 默认情况下，IP 地址和用户名已预先填写。
- 单击 Connect，通过无线网络建立与设备的连接。
- 选择 Quick setup，应用程序将通过几个简单步骤引导完成所有基本配置设置。
- 可使用高级菜单完整配置所有必要设置。

## 天线使用 {#antenna-usage}

建议使用外置天线“TOF-2400-8V-4”，可单独购买。该天线配有杆式安装支架和线缆，可直接与 LR 卡配合使用。 https://mikrotik.com/product/tof_2400_8v_4
位于底部舱门下方的 SMA 连接器已连接到 LR 卡，可直接使用。拆卸舱门的方法请参阅相关章节。

**无需拆卸设备**。已安装的 LR2 mini PCIe 卡提供两个连接器：uFL 和 MMCX。内置天线通过 uFL 连接器连接，开箱即可使用。MMCX 连接器已连接到 SMA，如需使用外置天线，只需将其连接到 SMA。设备将根据稍后显示的设置选择要使用的天线。

**请在设备关闭时连接和断开天线！**

**内置天线** 4.7dBi 可用于节点与设备之间距离不超过 200 米的场景（实际距离需在具体环境中确认）。该天线已安装好，可直接使用。

如需确认天线的连接方式：

- 打开底部舱门（参见 ""）。

![wAP LR2 kit with the screw removed from the board to take out the upper case](/img/8c722210ffb66bd7.webp)

- 使用 PH2 螺丝刀卸下螺丝。
- 从底部将两者向相反方向滑动，以拆下上盖。

![wAP LR2 kit with the board sliding out of the upper case](/img/ce6936f2b0764db6.webp)

- 内部天线将使用 uFL 连接器，而 SMA（用于外部天线）将根据下图通过 MMCX 连接器连接。

![R11e-LR2 card with the antenna cable connected to the uFL connector](/img/66c82c15bafd80f8.webp)

![R11e-LR2 card with the antenna cable connected via the MMCX connector](/img/ba146620d35704a2.webp)

- 重新组装。
**软件负责选择设备所使用的天线。**

确保在软件设置中为模块使用正确的连接器。

要执行此操作，请转到设备的 GUI，并在 **LoRa* → *Devices* 下查看使用的是哪个连接器：双击网关，然后在“**Antenna**”部分中查看：

![Antenna section with uFL and MMCX options, uFL selected](/img/4f432620cfebced0.webp)

如需使用内置天线，请保持选择 uFL。如需使用连接至 SMA 插槽的外置天线，请选择 MMCX。

## 按钮和跳线 {#buttons-and-jumpers}

`reset` 按钮有三种功能：

- 启动期间按住此按钮，直到 LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开即可开启 CAP 模式。设备随后将查找 CAPsMAN 服务器（共 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（共 15 秒）。
无论使用上述哪种方式，如果在给设备通电之前按下按钮，系统将加载备份 RouterBOOT 加载器。适用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

- EU/US Switching Power Supply 24 V ⎓, 0.8 A, 19.2 W, 85.3 %, VI, cable:150 cm Hor CMC.
- WAP desk bracket.
- WAP outdoor case bracket AL, white.
- POE Injector cable.
- Cable (H4130-04PDB000R 3 mm 2x2P Housing) to (StripJacket 5 cm+WireEnd Strip/Tin 1 cm) 24 AWG.
- Hose Clamp, 35-70 mm, W4.
- K-52 fastening set.
- WAP-drill-template, paper brochure.

## 操作系统支持 {#operating-system-support}

设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。
RouterOS 的 LR 支持仅限于 MikroTik LR 卡，不支持第三方 Lora 卡。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## UKCA marking

![UKCA mark](/img/387853c20d5a4c82.gif)

## 欧亚符合性标志 {#eurasian-conformity-mark}

| Частотный диапазон | Мощность передатчика |
| --- | --- |
| 2412 - 2472 МГц | ≤100 мВт |

*Доступные частотные каналы могут различаться в зависимости от модели продукта и сертификации.

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

频率范围（最大输出功率）：2412 - 2472 MHz（30 dBm）。可用频段可能因型号和产品认证而异。

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

本设备的运行须满足以下两个条件：

- 该设备可能不会产生有害干扰，并且
- 该设备必须接受任何干扰，包括可能导致其非预期运行的干扰。
制造商：MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## 乌克兰国家通信与信息化监管委员会{#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

制造商：MikroTikls SIA，Brivibas gatve 214i，里加，拉脱维亚，LV1039。

Робоча частота (Максимальна вихідна потужність): 2412 - 2472 МГц (20 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Mikrotīkls SIA 特此声明，无线电设备类型 RBwAPR-2nD&R11e-LR2 符合指令 2014/53/EU。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products

## WLAN / LR

| ***WLAN*** | Operating Frequency / Maximum output power Betriebsfrequenz / maximale Ausgangsleistung Fréquence de fonctionnement / puissance de sortie maximale Frequenza operativa / massima potenza di uscita Frecuencia de funcionamiento / potencia de salida máxima Рабочая частота / максимальная выходная мощность | 2412-2472 MHz / 20 dBm |
| --- | --- | --- |
| **LR** | 2403-2479 MHz / 20 dBm | |

This MikroTik device meets Maximum transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen Sendeleistung Grenzwerte gemäß ETSI-Vorschriften. Weitere Informationen finden Sie oben in der Konformitätserklärung / Cet appareil MikroTik respecte les limites de puissance de transmission maximale conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti di potenza massima di trasmissione in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los valores límite de potencia máxima de transmisión de acuerdo con la normativa ETSI. Para obtener información más detallada, consulte la Declaración de conformidad anterior / Это устройство MikroTik соответствует предельным значениям максимальной мощности передачи в соответствии с правилами ETSI. Для получения более подробной информации см. Декларацию соответствия выше.
