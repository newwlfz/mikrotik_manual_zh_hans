---
title: "Wireless Wire Dish"
slug: /wireless-wire-dish
source: https://manual.mikrotik.com/hardware/wireless-wire-dish
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T17:30:54.211Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/wireless-wire-dish-0b7f9054624012522cbc79e78af307a1.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![Wireless Wire Dish](/img/3d74a0afd5ea4ad8.jpg)

## [Wireless Wire Dish](https://mikrotik.com/product/wireless_wire_dish) (RBLHGG-60adkit)

Wireless Wire Dish 是由两台 LHG 60G 设备组成的套装，工作于 60 GHz 无线频段。出厂时已按对预配置，便于首次启动。

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作前，应了解电气电路相关危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵守所有适用的国家法律法规。
- 设备安装必须符合当地和国家的电气规范。
- 本设备设计用于机架安装。开始安装前，请仔细阅读安装说明。未使用正确的硬件或未遵循正确的操作步骤，可能导致人员危险并损坏系统。
- 本产品仅供室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商批准的电源和附件；这些电源和附件可在本产品的原包装中找到。
- 将系统连接到电源前，请阅读安装说明。
- 无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，操作风险由您自行承担！
- 如果设备发生故障，请断开其电源。最快的方法是从电源插座拔出电源插头。
- 客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择 (DFS) 要求。所有 MikroTik 无线电设备必须由专业人员安装。
- 本设备为 A 类设备。在家庭环境中，本产品可能产生无线电干扰，此时用户可能需要采取适当的措施。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备安装和操作时，与人体、职业用户或公众的距离不得小于 51 厘米。

## 快速入门 {#quickstart}

- 组装设备；
- 打开以太网舱门，将网线连接到以太网端口，并将网线另一端连接到随附的 PoE 供电模块；
- 将 PoE 供电模块插入网络交换机；
- 将随附的电源插入 PoE 供电模块以启动设备；
- 将设备安装在桅杆或立杆上；
- 对齐两台设备；
- 下载 WinBox 配置工具 https://mt.lv/winbox。主设备的默认 IP：`192.168.88.2`，从设备：`192.168.88.3`，用户名为 **admin**，密码印在设备舱盖内的标签上；
- 如果无法使用 IP 连接，请使用 Neighbors 选项卡并通过 MAC 地址连接；
- 对于 LHG 60G 型号，默认 IP：`192.168.88.1`，且没有密码；
- 连接后，配置设备以使其具有有效的 Internet 连接 https://mt.lv/configuration；
- 将 RouterOS 软件升级到最新版本 https://mt.lv/upgrade；
- 选择您的国家/地区，以应用国家/地区法规设置。

## 组装 {#assembly}

- 将两个支脚安装到 LHG 外壳上。
- 将组装好的 LHG 设备卡入网格的相应位置。
- 用两颗自攻螺钉固定支脚（使用十字螺丝刀 PH2）。

![LHG dish antenna front view with honeycomb grid](/img/13ed4322cde89e25.webp)

## 安装 {#mounting}

![Pole mounting bracket with U bolt, screws, washers and nuts](/img/2996df0a42666294.webp)

- 使用随附的四颗螺丝将安装组件固定到设备背面。
- 使用随附的 U 型螺栓卡箍将组装好的设备安装到立杆上。使用随附钢制卡箍时的夹持直径为 35 – 70 mm。

![Dish device mounted on a pole, side view](/img/c76fdbedc9f84ace.webp)

- 使用 Aim 工具调整设备。安装说明请参阅 [Wireless Wire Dish 产品页面](https://mikrotik.com/product/wireless_wire_dish)。

![Rear of the dish device with the mounting assembly and a grounding screw](/img/d81e925bdab602bf.webp)

设备带有接地连接（标记为 ⏚），应将其连接到设备使用地点所在塔架或建筑物的接地装置。这可大幅降低 ESD 和雷击损坏的风险。包装中随附接地连接器。

警告！本设备安装和操作时，设备与人体之间应保持至少 95 cm 的距离。在住宅环境中操作本设备可能会造成无线电干扰。
本设备的 IP 防护等级为 IP54。
*本设备的安装和配置应由具备资质的人员完成。*

## 扩展槽和端口 {#extension-slots-and-ports}

- 一个以太网端口，支持自动交叉/直通线缆纠正（Auto MDI/X），因此可使用直通线或交叉线连接到其他网络设备。
- WiGig，802.11ad。

## 供电 {#powering}

设备可通过以太网端口供电。以太网端口接受 12-57 V DC 的 PoE 输入（被动式 PoE 和 802.3af/at）。包装盒内附带电源适配器和被动式 PoE 注入器。使用 PoE 注入器时，请务必将“Power + Data”接口连接到设备，将“Data”接口连接到 PC、路由器或交换机。
**连接到 PoE 适配器：**

- 将设备的以太网线连接到 POE 适配器的 POE+DATA 端口。
- 将以太网线从本地网络（LAN）连接到 POE 适配器。
- 将电源线连接到适配器，然后将电源线插入电源插座。
最大功耗 5 W。

## 配置 {#configuration}

完整 RouterOS 文档位于此处：https://mt.lv/help。Wireless Wire dish 套件中的设备已预先配置为 60GHz 和以太网接口的网桥模式。还需按照上文链接的文档手册应用其他配置。
使用以太网线缆将每台 Wireless Wire dish 设备连接到网络。要使这些网络之间能够通信，设备必须相互对准且处于直接视距范围内。连接后，设备会自动桥接两个网络。
请熟悉有关 [W60G 接口](./docs/wireless/w60g/) 的补充信息。
使用 MikroTik WinBox 工具通过以太网线缆访问设备。WinBox 应连接到主设备的默认 IP 地址 192.168.88.2 和从设备的默认 IP 地址 192.168.88.3。登录用户名为 admin，密码印在设备盖内侧的标签上。
为便于恢复，可以将设备引导以重新安装，参见章节 。

## 按钮和跳线 {#buttons-and-jumpers}

routerBOOT 复位按钮具有以下功能。按住按钮并接通电源，然后：

- 当绿色 LED 开始闪烁时松开按钮，设备将重置为受密码保护的状态（约 5 秒）
- 当 LED 变为常亮绿色时松开按钮，清除所有配置（约 10 秒）
- 当 LED 熄灭后松开按钮（约 20 秒），设备将查找 Netinstall 服务器（通过 Netinstall 重新安装 RouterOS 时需要）
无论使用上述哪种方式，如果在设备通电前按下按钮，系统都将加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

## LED status

设备包含使用 LED 的精确定向引导。从天线背面朝链路另一端观察时，指示灯以箭头形式指示调整天线盘的方向。当定向 LED 熄灭、仅剩“链路已建立”LED 时，表示定向已完成。各 LED 指示灯含义如下：

![LHG 60G LED panel with tilt up, tilt down, rotate right, rotate left, wireless, ETH, USR and PWR indicators](/img/81b844d3fdf5b5cd.webp)

- 向上倾斜。
- 向下倾斜。
- 向右旋转。
- 向左旋转。
- 链路已建立时 LED 点亮。
- 以太网已连接时 LED 点亮。
- 用户可配置的 LED。
- 电源状态开启。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

| 包装内容 |
| --- |
| 千兆 PoE 注入器 |
| 欧盟/美国开关电源 24 V ⎓，0.38 A，9 W，VI 级，线缆：1.5 m |
| LHG-5G-390 mm 碟形天线（网孔尺寸 0.5 t x1.0 wx1.4 mm） |
| K-LHG 螺丝套件/紧固套件 |
| BRAC1_ LHG 安装组件 |
| DynaDish U 型螺栓 M8（A2 不锈钢） |
| 软管卡箍 SUS304（十字型；夹紧直径范围 35-70 mm） |
| QuickMount AIM |

## 规格 {#specifications}

有关 LHG 产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/wireless_wire_dish

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机 App，可在现场配置路由器，或为 MikroTik 家庭接入点应用最基本的初始设置。扫描 QR 码并选择所需操作系统。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

![MikroTik mobile app icon](/img/8d294e5cd375c591.webp)

本设备符合 ETSI 法规规定的最大 TX 功率限值。60 GHz 频段的工作模式：58.32 GHz、60.48 GHz、62.64 GHz。本设备已获认证，可在点对多点应用中室外使用。在以下国家/地区，固定业务仅允许使用该频段的一部分：

![Restriction pictogram with the countries it applies to: AT, BE, BG, CH, CY, CZ, DE, DK, EE, EL, ES, FI, FR, HR, HU, IE, IS, IT, LI, LT, LU, LV, MT, NL, NO, PL, PT, RO, SE, SI, SK, TR and UK (NI)](/img/01438e2d9209ce7d.webp)

## Federal Communication Commission Interference Statement

FCC ID: TV7LHGG60AD

本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境提供合理保护，防止有害干扰。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备产生、使用并可辐射射频能量，如未按说明书安装和使用，可能对无线电通信造成有害干扰。在居住区使用本设备很可能造成有害干扰，在此情况下，用户需自行承担费用纠正干扰。

**FCC 警告：** 未经合规责任方明确批准的任何更改或修改，都可能导致用户无权操作本设备。

本设备符合 FCC 规则第 15 部分的规定。其运行须满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致意外运行的干扰。

注意：本设备已在外围设备上使用屏蔽电缆进行测试。必须使用屏蔽电缆连接本设备，以确保合规。

除非符合 FCC CFR §15.255 (b) 中列出的条件，否则不得在航空器上操作本设备。

**重要提示。FCC 辐射暴露声明：**
本设备符合 FCC 针对非受控环境所规定的辐射暴露限值。安装和操作本设备时，辐射体与身体之间应至少保持 51 cm 的距离。

## Innovation, Science and Economic Development Canada

IC: 7442A-LHGG60AD

本设备包含符合加拿大创新、科学和经济发展部免许可 RSS 标准的免许可发射器/接收器。操作须符合以下两个条件：(1) 本设备不得造成干扰。(2) 本设备必须接受任何干扰，包括可能导致设备运行异常的干扰。

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes : 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

本 A 类数字设备符合加拿大 ICES-003。

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

除 ISED RSS-210 附录 J.1 中列出的条件外，不得在飞机上操作本设备。

除 ISED RSS-210 附录 J.1 中列出的条件外，不得在飞机上使用本设备。

**重要说明。IC 辐射暴露声明：**
本设备符合 IC RSS-102 为不受控环境规定的辐射暴露限值。安装和操作本设备时，辐射源与人体之间的最小距离应为 51cm。
本设备符合为不受控环境制定的 IC 辐射暴露限值。安装和使用本设备时，辐射源与人体之间的距离至少应为 51cm。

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

## 乌克兰国家通信和信息 {#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

化监管委员会

制造商：MikroTikls SIA，Brivibas gatve 214i，里加，拉脱维亚，LV1039。

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Mikrotīkls SIA 特此声明，无线电设备类型 RBLHGG-60adkit 符合指令 2014/53/EU。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products

### WiGig

| Operational channels / Maximum output power Betriebskanäle / maximale Ausgangsleistung Canaux opérationnels / puissance de sortie maximale Canali operativi / massima potenza di uscita Canales operacionales / potencia de salida máxima Операционные каналы / максимальная выходная мощность | 58.32 GHz / 40 dBm |
| --- | --- |
| 60.48 GHz / 40 dBm | |
| 62.64 GHz / 40 dBm | |
