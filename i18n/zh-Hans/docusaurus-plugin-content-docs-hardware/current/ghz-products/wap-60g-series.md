---
title: "wAP 60G 系列"
slug: /wap-60g-series
source: https://manual.mikrotik.com/hardware/wap-60g-series
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T17:59:39.669Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "wAP 60G 系列"
---

本指南可下载为 <a href="/assets/files/wap-60g-series-9b51ea18dc11beafdef583ebaff01300.pdf" target="_blank" rel="noopener">PDF 文件</a>。

:::info[本文涵盖]

- **[Wireless Wire](https://mikrotik.com/product/wireless_wire)**（RBwAPG-60adkit）
- **[wAP 60G](https://mikrotik.com/product/wap_60g)**（RBwAPG-60ad）
- **[wAP 60G AP](https://mikrotik.com/product/wap_60g_ap)**（RBwAPG-60ad-A）
- **wAP 60Gx3 AP**（RBwAPG-60ad-SA）
:::

wAP60G 设备工作在 60GHz 无线频谱，工作温度为 -40°C 至 +70°C。设备配备一个千兆以太网端口，可通过电源插孔或以太网供电。设备可安全安装在墙壁、天花板或杆/桅杆上。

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

## 快速入门 {#quickstart}

- 使用以太网线将设备连接到随附 PoE 供电器的 data+power 端；
- 将 PoE 供电器的 data 端连接到计算机；
- 将电源适配器连接到 PoE 供电器；
- 下载 WinBox 配置工具 https://mt.lv/winbox 默认 IP：`192.168.88.1`，用户名：**admin**，无密码，密码请见标签贴纸；
- 将计算机的 IP 地址设置为 `192.168.88.2`；
- 如果无法建立 IP 连接，请使用 Neighbors 标签页并通过 MAC 地址连接；
- 连接后配置设备，使其具备可用的互联网连接，详情请参阅 https://mt.lv/configuration；
- 将 RouterOS 软件升级到最新版本，详情请参阅 https://mt.lv/upgrade；
- 选择所在国家/地区，以应用相应的国家/地区法规设置；
- 根据使用类型，将 *Installation* 设置为 indoors 或 outdoors；
- 保护设备安全并设置强密码；
- 更多配置信息请参阅 [W60G 接口手册](./docs/wireless/w60g/)；
- wAP60G AP 设备已预配置 WISP Bridge 默认配置；
- Wireless Wire 和 wAP60G 设备已预配置 PTP Bridge 默认配置；
- Wireless Wire 设备已随机生成相互匹配的 SSID 和无线密码。

## 供电 {#powering}

设备既可通过电源适配器供电，也可通过以太网端口供电：

- 直接输入电源插孔（外径 5.5 mm、内径 2 mm，母头，正极插针）接受 12-57 V DC。
- 以太网端口接受 12-57 V DC 的 PoE 输入（被动式 PoE 和 802.3af/at）。
包装内含电源适配器和被动式 PoE 注入器。使用 PoE 注入器时，务必将“Power + Data”接头连接至 wAP60G 设备，将“Data”接头连接至路由器或交换机。

## 配置与连接 {#configuration-and-connecting}

完整的 RouterOS 文档位于此处：https://mt.lv/help 具体的 wAP 60G 配置请参阅 [W60G 接口手册](./docs/wireless/w60g/)。
通过以太网端口连接设备即可进行访问，然后使用 MikroTik WinBox 工具进行连接。
为便于恢复，可从网络引导设备，请参阅相应章节。
如果 IP 连接不可用，也可使用 WinBox 工具连接设备的 MAC 地址。

## 安装 {#mounting}

**安装到桅杆或立杆上：**

![Wireless Wire retail box with two white wAP 60G units](/img/cbb89d9ff7c5f201.jpg)

**建议使用电工胶带增加材料之间的摩擦力。**

- 将塑料扎带穿过孔洞，固定到钢制支架上。
- 将支架安装到设备上。
- 用螺钉固定。
- 将设备安装到立杆或桅杆上并调整对齐。
- 将以太网线缆穿过开口并连接到以太网端口。
- 合上底部锁扣并用螺钉固定。
 建议使用扎带将以太网线缆固定到立杆上，距设备约 30 cm。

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

避免将设备安装在低矮的地面位置，否则将无法安装并合上底部卡扣。

**安装在天花板上：**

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

## 按钮和跳线 {#buttons-and-jumpers}

routerBOOT 复位按钮具有以下功能。按住按钮并接通电源，然后：

- 当绿色 LED 开始闪烁时松开按钮，将 RouterOS 配置重置为默认值。
- 当 LED 变为常亮绿色时松开按钮，清除所有配置和默认值。
- 当 LED 熄灭（约 20 秒）后松开按钮，使设备查找 Netinstall 服务器（通过网络重新安装 RouterOS 时需要）。
无论使用上述哪种选项，如果在设备通电前按住按钮，系统将加载备份 RouterBOOT 加载器。这对于 RouterBOOT 调试和恢复非常有用。

## 包装内容 {#included-items}

![Included items: metal ring, zip tie, desktop stand, 24 V power adapter, mount bracket and Gigabit PoE injector](/img/fea8eac2c986b2cc.webp)

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 备注 {#notes}

本设备符合 ETSI 规定的每项最大发射功率限制。60 GHz 频段的工作模式：58.32 GHz、60.48 GHz、62.64 GHz。本设备已通过认证，可用于室外点对多点应用。在以下国家/地区，本设备不能用于固定点对点应用：

![Restriction pictogram with the countries it applies to: AT, BE, BG, CH, CY, CZ, DE, DK, EE, EL, ES, FI, FR, HR, HU, IE, IS, IT, LI, LT, LU, LV, MT, NL, NO, PL, PT, RO, SE, SI, SK, TR and UK (NI)](/img/01438e2d9209ce7d.webp)

## Federal Communication Commission Interference Statement

| Model | FCC ID |
| --- | --- |
| RBwAPG-60adkit | TV7WAPG60AD |
| RBwAPG-60ad | TV7WAPG60AD |
| RBwAPG-60ad-A | TV7WAPG60AD |
| RBwAPG-60ad-SA | TV7WAPG60ADM |

本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境提供合理保护，防止有害干扰。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备产生、使用并可辐射射频能量，如未按说明书安装和使用，可能对无线电通信造成有害干扰。在居住区使用本设备很可能造成有害干扰，在此情况下，用户需自行承担费用纠正干扰。

**FCC 警告：** 未经合规责任方明确批准的任何更改或修改，都可能导致用户无权操作本设备。

本设备符合 FCC 规则第 15 部分的规定。其运行须满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致意外运行的干扰。

注意：本设备已在外围设备上使用屏蔽电缆进行测试。必须使用屏蔽电缆连接本设备，以确保合规。

除非符合 FCC CFR §15.255 (b) 中列出的条件，否则不得在航空器上操作本设备。

**重要提示：射频辐射暴露。**
本设备符合 FCC 针对非受控环境规定的射频辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间应保持至少 20 cm 的距离。

## Innovation, Science and Economic Development Canada

| Model | IC |
| --- | --- |
| RBwAPG-60adkit | 7442A-WAPG60AD |
| RBwAPG-60ad | 7442A-WAPG60AD |
| RBwAPG-60ad-A | 7442A-WAPG60AD |
| RBwAPG-60ad-SA | 7442A-WAPG60ADM |

本设备包含符合加拿大创新、科学和经济发展部免许可 RSS 标准的免许可发射器/接收器。操作须符合以下两个条件：(1) 本设备不得造成干扰。(2) 本设备必须接受任何干扰，包括可能导致设备运行异常的干扰。

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes : 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

本 A 类数字设备符合加拿大 ICES-003。

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

**重要：射频辐射暴露。**
本设备符合 IC 为不受控环境规定的辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间的最小距离应为 20 cm。
本设备符合 IC 为不受控环境规定的辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间的最小距离应为 20 cm。

除 ISED RSS-210 附录 J.1 中列出的条件外，不得在飞机上操作本设备。

除 ISED RSS-210 附录 J.1 中列出的条件外，不得在飞机上使用本设备。

## UKCA marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

本设备的运行须满足以下两个条件：

- 该设备可能不会产生有害干扰，并且
- 该设备必须接受任何干扰，包括可能导致其非预期运行的干扰。
制造商：MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## 乌克兰国家通信和信息领域监管委员会 {#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

制造商：MikroTikls SIA，Brivibas gatve 214i，里加，拉脱维亚，LV1039。

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Mikrotīkls SIA 特此声明，无线电设备类型 RouterBOARD 符合指令 2014/53/EU。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products

### WiGig

| Operational channels / Maximum output power Betriebskanäle / maximale Ausgangsleistung Canaux opérationnels / puissance de sortie maximale Canali operativi / massima potenza di uscita Canales operacionales / potencia de salida máxima Операционные каналы / максимальная выходная мощность | 58.32 GHz / 40 dBm |
| --- | --- |
| 60.48 GHz / 40 dBm | |
| 62.64 GHz / 40 dBm | |
