---
title: "wAP ac kit-series"
slug: /wap-ac-kit-series
source: https://manual.mikrotik.com/hardware/wap-ac-kit-series
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T21:27:17.997Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

:::info[本文涵盖]

- **wAP ac LTE kit**
- **wAP ac 4G kit**
- **wAP ac LTE6 kit**
:::

该设备需升级至 RouterOS v6.46. 或最新版本，以确保符合当地监管机构的规定。

客户有责任遵守当地国家/地区的法规，包括在法定频率信道内运行、输出功率、线缆要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。

![wAP ac kit-series](/img/6ee4c755ff10151e.webp)

## 安全警告 {#safety-warnings}

- 在操作任何设备前，请了解电路相关危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家法律法规。
- 在任意墙面安装接入点的所有安装方法均须获得当地主管部门的认可。
- 设备安装必须符合当地和国家电气规范。
- 本产品设计用于安装在室外立杆上，但也可在室内安装。开始安装前，请仔细阅读安装说明。未使用正确的硬件和配置，或未遵循正确的操作步骤，可能对人员造成危险并损坏系统。
- 仅使用制造商批准且可在本产品原包装中找到的电源和附件。
- 将系统连接至电源前，请阅读安装说明。
- 无法保证设备使用不当不会导致事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的方法是从电源插座上拔下电源插头。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。安装和操作本 MikroTik 设备时，与人体、职业用户或公众的距离不得小于 45 厘米。

## 快速入门 {#quickstart}

- 使用十字螺丝刀拧松固定底盖的螺钉（参见 ）。
- 将 micro SIM 卡插入插槽；
- 选择供电方案，请参阅相关章节了解可选方案。
- 在 PC 上打开网络连接，搜索以“MikroTik”开头的 SSID。
- 在计算机上进入网络连接部分，找到名为“*MikroTik-...*”的无线网络。连接该网络（请查看贴纸上的无线密码）；
- 可通过无线网络使用移动应用程序进行配置，也可以使用 **WinBox** 配置工具 https://mt.lv/winbox 。下载并打开 **WinBox**，然后选择 **Neighbors** 选项卡查找设备；
- 选择 MAC 地址。用户名为“**admin**”，没有密码（或者，对于某些型号，请检查贴纸上的用户和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择型号，并在“Downloads”部分找到所需软件包；
- 将下载的软件包上传到 **WinBox** 的 **Files** 菜单并重启设备。将 RouterOS 软件升级到最新版本，可确保最佳性能、稳定性和安全更新；
- 在 **QuickSet** 菜单中设置以下内容：选择所在国家/地区，以应用国家/地区法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 扫描二维码并选择所需操作系统。
- 安装并打开应用程序。
- 默认已填入 IP 地址和用户名。
- 选择 Connect 以通过无线网络连接到设备。
- 选择 Quick setup，应用程序将通过几个简单的步骤引导完成所有基本配置设置。
- 可使用高级菜单对全部必要设置进行完整配置。

## 供电 {#powering}

设备可通过电源插孔或以太网端口供电：

- 直流输入电源插孔（外径 5.5 mm、内径 2 mm，母头，插针正极）可接受 12-57 V ⎓ DC；
- 以太网端口支持 802.3af/at PoE 18-57 V ⎓ DC。
- 最大负载下功耗可达 16 W。
- 将接地线连接到底部盖板下方的螺钉。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将以太网线从设备连接到 PoE 适配器的 PoE+DATA 端口；
- 将以太网线从本地网络 (LAN) 连接到 PoE 适配器；
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 安装 {#mounting}

该设备可通过多种方式安装：立杆、墙面、天花板，或放置在随附的专用 MikroTik 固定座中。包装内还包括带详细安装说明的钻孔模板，可帮助您安装以太网线缆并将其固定到天花板或墙面。用于放在吊顶板另一侧的钢制支架，以及两颗螺钉和墙用锚栓。用于立杆安装的扎带或钢制卡箍。
 该设备的 IP 防护等级为 IP54。在室外安装时，确保所有线缆开口朝下。应使用 POE 注入器，并通过 Cat6 屏蔽线缆进行正确接地。使用和安装该设备时，请注意最大允许暴露量（MPE）安全距离，确保辐射体与人体之间的距离至少为 35 cm。**桅杆或立杆安装：**

![RBFTC11 pole mounting diagram with numbered steps 1 to 6 for bracket, clamps and lid](/img/b21639053eb61552.webp)

** 建议使用电工胶带增加材料之间的摩擦力。*

- 将塑料扎带穿过孔安装到钢制支架上。
- 将支架安装到设备上。
- 用螺丝固定。
- 将设备安装到杆或桅杆上并调整对齐。
- 将以太网线缆穿过开口，连接到以太网端口。
- 合上底部卡扣，并用螺丝固定。
 建议使用扎带将以太网线缆固定在杆上，与设备的距离约为 30 cm。

![wAP 60G wall mounting diagram with numbered steps 1 to 8 for bracket, screws, cable and lid](/img/42ebcb18fdb0e686.webp)

**将设备安装到墙上：**

- 使用随附的模板标记钻孔位置。如有需要，同时标记以太网线缆的孔位。请根据设备的最终安装方式相应调整对齐位置。
- 如有需要，插入膨胀管，具体取决于墙体结构和材质。
- 将随附的钢制支架放置到墙面上。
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

- 将以太网线缆延伸穿过开口并连接到以太网端口。
- 将设备安装到钢制支架上。
- 用螺钉将其固定到位。
- 关闭底部卡扣。

## 底部盖板 {#bottom-lid}

- 底盖通过防脱螺钉固定到位。
- 使用 Philips PH2 螺丝刀拧松螺钉，但不要将其完全拆下。

![Bottom lid of the device with the retaining screw](/img/b67c9df3c35b1165.webp)

- 朝背离设备的方向拉动盖板，将其取下。

![Bottom lid sliding off the device, arrow shows the removal direction](/img/0430222d528f3356.webp)

- Reassemble.

## 扩展槽和端口 {#extension-slots-and-ports}

- 集成两个无线模块，工作在 2.4 GHz 和 5 GHz，支持 AP/CPE/P2P/repeater 模式。
- 两个千兆以太网端口，支持自动纠正交叉/直通线缆（Auto MDI/X）。可使用直通线或交叉线连接其他网络设备。
- miniPCIe 插槽和 SIM 插槽（不能单独使用），用于配合调制解调器使用。

## MiniPCIe 插槽用法 {#minipcie-slot-usage}

设备配备 miniPCIe 插槽，出厂预装 LTE6、LTE 或 4G 卡。提供 SIM 插槽，用于配合 miniPCIe 调制解调器使用。SIM 插槽不能单独使用。此外，可安装自选的外部天线；应由合格人员操作，处理电气设备时遵循安全预防措施，拆包和操作电气组件时使用腕部接地带，以避免静电放电（ESD）损坏。
安装外部天线：

- 使用 Philips PH2 螺丝刀拧下螺丝，向下滑动底盖将其拆下；
- 拧下电源插孔下方的两颗螺丝，滑出 wAP PCB 板；
![已拆下底盖的 wAP ac kit-series，带编号的箭头指向螺丝和其他部件](/img/84e975dda87c27e6.webp)
- 从调制解调器的 MAIN 天线连接器上断开灰色 uFL 连接器，从另一个（或 AUX）连接器上断开黑色线缆；
- 使用一字螺丝刀或类似工具拆下两个塑料门，将天线线缆穿过孔洞并连接到已安装的 LTE6 卡；
- 将 wAP 板重新插入外壳并用之前拆下的螺丝固定后；
- 将移动运营商的 SIM 卡滑入 SIM 插槽，芯片朝上。
- SIM 插槽通过塑料锁扣防止 SIM 卡脱落。可将锁扣向左按压以解锁，然后插入 SIM 卡，或使用镊子或类似工具更换 SIM 卡。
使用外部天线时，将连接器安装到外壳上：

- 开孔并使用 6.5 mm 钻头，在四个预设位置中的任意一处钻孔；
![外壳底边有四个圆形线缆开口，红色箭头指向第一个开口](/img/87aafcea8aa9d40e.webp)
- 引导 ACSMAUFL 接头并将其固定到位，有关如何放置橡胶密封圈以获得最佳防水效果，请参阅下图：
![穿过外壳壁安装的天线接头，带有红色橡胶密封圈和白色垫圈](/img/03bc306812c7acce.webp)

## SIM 卡槽使用 {#sim-slot-usage}

![Three SIM cards: small card in an adapter, micro SIM with a check mark, large card with a cross](/img/a0db691ac4861274.webp)

SIM 卡槽设计用于 Micro SIM 卡。
Nano SIM 卡的厚度不同，不建议配合适配器使用。

## 按钮和跳线 {#buttons-and-jumpers}

`reset` 按钮有三种功能：

- 在启动期间按住此按钮，直到 LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置（总计 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开可开启 CAP 模式。设备现在将查找 CAPsMAN 服务器（总计 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（总计 15 秒）。
无论使用上述哪种选项，如果在设备通电前按下按钮，系统将加载备份 RouterBOOT 加载程序。可用于 RouterBOOT 调试和恢复。

## 配置 {#configuration}

请选择“检查更新”按钮，并将 RouterOS 软件更新至最新版本，以确保最佳性能和稳定性。除本文档所述内容外，RouterOS 还提供许多配置选项。建议访问 RouterOS 文档页面以熟悉各项功能：https://mt.lv/help 如果无法建立 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，所有来自互联网端口的访问均被阻止）。
可以通过网络引导设备，以便重新安装 RouterOS 进行恢复。此操作可通过第一个以太网端口完成。具体操作方法请参见上文。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

![wAP ac kit accessories: power adapter, screw kits, desktop stand, metal ring, plastic straps, mount base, PoE injector and ceiling mount base](/img/3ce6215e631f2406.webp)

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS 版本 6 和 7。出厂预装的具体版本号可在 RouterOS 菜单 `/system resource` 中查看。其他操作系统尚未经过测试。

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

| **Model** | **FCC ID** | **Contains FCC ID** |
| --- | --- | --- |
| wAP ac LTE6 kit | TV7WAPGR5AC2D | TV7R11ELTE6 |
| wAP ac LTE kit | TV7WAPGR5AC2D | TV7R11ELTE |
| wAP ac 4G kit | TV7WAPGR5AC2D | TV7R11E4G |

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备会产生、使用并可能辐射射频能量，如果未按照说明进行安装和使用，可能会对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和打开设备来判断），建议用户尝试通过以下一项或多项措施来纠正干扰：

- 重新调整接收天线的方向或位置。
- 增大设备与接收器之间的距离。
- 将设备连接到与接收器所连电路不同的插座上。
- 咨询经销商或有经验的无线电/电视技术人员以获取帮助。
**FCC 警告：** 未经合规责任方明确批准的任何更改或修改，都可能导致用户无权操作本设备。
本设备符合 FCC 规则第 15 部分的规定。其运行需满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致意外运行的干扰。本设备及其天线不得与任何其他天线或发射器放置在同一位置或配合运行。
**重要提示：** 射频辐射暴露。
本设备符合 FCC 针对非受控环境规定的射频辐射暴露限值。安装和操作本设备时，辐射体与您身体任何部位之间的最小距离应保持为 45 cm。

*使用 CBRS 频段时，最终主机设备的 CBSD Category 取决于所用的功率设置和天线增益。*

## Innovation, Science and Economic Development Canada

| **Model** | **IC** | **Contains IC** |
| --- | --- | --- |
| wAP ac LTE6 kit | 7442A-WAPGR5AC2D | 7442A-R11ELTE6 |
| wAP ac LTE kit | 7442A-WAPGR5AC2D | 7442A-R11ELTE |
| wAP ac 4G kit | TV7WAPGR5AC2D | TV7R11E4G |

本设备包含免许可发射器/接收器，符合加拿大创新、科学和经济发展部（Innovation, Science and Economic Development Canada）制定的免许可 RSS 标准。运行须满足以下两个条件：

- 本设备不得产生干扰；
- 本设备必须接受任何干扰，包括可能导致设备异常运行的干扰。
本设备中包含的免许可发射器/接收器符合加拿大创新、科学和经济发展部针对免许可无线电设备适用的 CNR。其运行须满足以下两个条件：

- 本设备不得产生干扰；
- 本设备必须接受任何无线电干扰，即使该干扰可能导致设备异常运行。
本 B 类数字设备符合加拿大 ICES-003 标准。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

**重要提示：射频辐射暴露。**
本设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和操作本设备时，辐射体与您身体任何部位之间的最小距离应保持 45 cm。
Cet equipement est conforme aux limites d'exposition au rayonnement IC definies pour un environnement non controle. Cet equipement doit etre installe et utilise a une distance minimale de 45 cm entre le radiateur et toute partie de votre corps.

在 5150–5250 MHz 频段内工作的设备仅限室内使用，以减少对同信道移动卫星系统造成有害干扰的可能性。
在 5150–5250 MHz 频段内工作的设备仅限室内使用，以减少对使用相同信道的移动卫星系统造成有害干扰的风险。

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

特此，Mikrotīkls SIA 声明无线电设备类型 RouterBOARD 符合指令 2014/53/EU。欧盟符合性声明全文可在以下网址获取：https://mikrotik.com/product/wap_ac_lte_kit

## WLAN / WCDMA / LTE / 5G

| Operating Frequency / Maximum output power Betriebsfrequenz / maximale Ausgangsleistung Fréquence de fonctionnement / puissance de sortie maximale Frequenza operativa / massima potenza di uscita Frecuencia de funcionamiento / potencia de salida máxima Рабочая частота / максимальная выходная мощность | WLAN | 2400-2483.5 MHz / 20 dBm |
| --- | --- | --- |
| 5150-5250 MHz / 23 dBm | | |
| 5250-5350 MHz / 20 dBm | | |
| 5470-5725 MHz / 27 dBm | | |
| E-GSM-900 (except 4G kit) | 900 MHz / 33 dBm ± 3 dB | |
| DCS-1800 (except 4G kit) | 1800 MHz 30 dBm ± 3 dB | |
| WCDMA Band I (except 4G kit) | 1922.4 MHz / 24 dBm ± 2.7 dB | |
| WCDMA Band VIII (except 4G kit) | 882.4 MHz / 24 dBm ± 2.7 dB | |
| LTE Band 1 (except 4G kit) | 2100 MHz / 23dBm ± 2.7 dB | |
| LTE Band 3 | 1800 MHz / 23dBm ± 2.7 dB | |
| LTE Band 7 | 2600 MHz / 23dBm ± 2.7 dB | |
| LTE Band 8 (except 4G kit) | 900 MHz / 23dBm ± 2.7 dB | |
| LTE Band 20 | 800 MHz / 23dBm ± 2.7 dB | |
| LTE Band 31 (only 4G kit) | 450 MHz / 23dBm ± 2.7 dB | |
| LTE Band 38 (except 4G kit) | 2600 MHz / 23dBm ± 2.7 dB | |
| LTE Band 40 (except 4G kit) | 2300 MHz / 23dBm ± 2.7 dB | |
| LTE Band 41 (only 4G kit) | 2500 MHz / 23dBm ± 2.7 dB | |
| LTE Band 42 (only 4G kit) | 3500 MHz / 23dBm ± 2.7 dB | |
| LTE Band 43 (only 4G kit) | 3700 MHz / 23dBm ± 2.7 dB | |

本 MikroTik 设备符合 ETSI 法规规定的 WLAN 和 LTE 最大发射功率限制。有关详细信息，请参阅上方的符合性声明。 This MikroTik device meets Maximum WLAN and LTE transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen WLAN- und LTE-Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN et LTE conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN e LTE in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN y LTE de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN и LTE в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.

![Read the instructions pictogram](/img/0561b3ba8c95a35c.webp)

本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。
