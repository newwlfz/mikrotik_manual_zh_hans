---
title: "Wireless Wire Cube"
slug: /wireless-wire-cube
source: https://manual.mikrotik.com/hardware/wireless-wire-cube
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T17:59:39.669Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

本指南可下载为 <a href="/assets/files/wireless-wire-cube-7b8ad7eca7f833cb9836bc9f93ed2a1d.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![Wireless Wire Cube](/img/2a56acfbac220108.jpg)

## [Wireless Wire Cube](https://mikrotik.com/product/wireless_wire_cube) (CubeG-5ac60adpair)

客户有责任遵守当地国家/地区的法规，包括在法定频率信道内运行、输出功率、线缆要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，请了解电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家法律法规。
- 设备的安装必须符合当地和国家电气规范。
- 本设备设计用于安装在机架中。开始安装前，请仔细阅读安装说明。使用错误的硬件或未遵循正确的操作步骤，可能导致人员处于危险境地并损坏系统。
- 本产品设计用于室内安装。请使本产品远离水、火、湿气或高温环境。
- 仅使用制造商批准且可在本产品原包装中找到的电源和附件。
- 将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 如果设备发生故障，请断开其电源。最快的方法是从电源插座中拔出电源插头。
- 客户有责任遵守当地国家的法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。
- 这是 A 类设备。在居住环境中，本产品可能会造成无线电干扰，此时用户可能需要采取适当的措施。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备与您的身体、职业用户或公众的距离不得小于 21 厘米进行安装和操作。

## 快速入门 {#quickstart}

- 使用以太网电缆将设备连接到随附的 PoE 注入器；
- 将 PoE 注入器连接到 PC 或网络交换机；
- 将电源适配器连接到 PoE 注入器；
- 下载 WinBox 配置工具 https://mt.lv/winbox，打开 WinBox 并连接到设备；
- 默认 IP：`192.168.88.2`/`192.168.88.3`，用户名：**admin**，密码请查看贴纸；
- 从 https://mikrotik.com/download 下载最新的 RouterOS 软件；
- 选择 ARM 软件包，并将其保存到 PC；
- 打开 WinBox 并上传已下载的软件包，将其拖放到任意窗口中；
- 重启设备；
- 再次连接，在 Wireless 菜单的 W60G 选项卡中选择 Region，并在 **QuickSet** 菜单中设置 Country，以应用国家法规设置。
*如果设备发生 RX 阻塞情况，设备将在几秒后恢复信号。*

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 扫描二维码并选择所需操作系统。
- 安装并打开应用程序。
- 默认情况下，IP 地址和用户名已预先填入。
- 点击 Connect，通过无线网络建立与设备的连接。
- 选择 Quick setup，应用程序将通过几个简单步骤引导你完成所有基本配置设置。
- 可使用高级菜单全面配置所有必要设置。

## 配置 {#configuration}

登录后，建议在 QuickSet 菜单中点击“Check for updates”按钮，因为将 RouterOS 软件更新到最新版本可确保最佳性能和稳定性。对于无线型号，请确保已选择设备使用所在的国家/地区，以符合当地法规。
除本文档所述内容外，RouterOS 还包含许多配置选项。建议从这里开始熟悉各项功能：https://mt.lv/help 如果无法建立 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，所有来自 Internet 端口的访问均被阻止）。
为进行恢复，可以从网络引导设备（请参阅 ）。
如果设备失去连接，请等待几秒钟，设备将自动恢复连接。

## 组装和安装 {#assembly-and-mounting}

设备可安装在垂直或水平的杆上，如图 A 和 B 所示。请注意，安装时设备的底部卡扣必须朝下。最大杆直径为 51 mm。

本设备的安装和配置应由经过认证的人员完成。

选择所需位置，设备需要精确调节以获得最佳性能。

- 使用 ph0 螺丝刀，用随附的螺钉将随附的支架安装到设备背面。
- 使用 8 mm 棘轮扳手，通过 U bolt bracket 安装到立杆上。
- 将螺栓放入三个位置之一，这些位置可实现微调；放在中间位置时可在 23 度范围内调节，如需进一步调节，请将螺钉更换到其他位置。

![Cube 60G ac mounting steps 1 to 3 on a pole, with variants A and B of the bracket position](/img/acd1ca316e8c01cd.webp)

该设备的 IP 防护等级为 IP54。室外安装时，请确保所有线缆开口朝下。建议使用 POE 注入器，并使用 Cat6 屏蔽线缆进行正确接地。使用和安装该设备时，请注意最大允许暴露量（MPE）安全距离，辐射器与身体之间至少保持 20 cm。

或者，设备也可安装在其背面的三个安装槽之一。

![Cube 60G ac back with three mounting slots marked by arrows](/img/c5e03fa807689f16.webp)

![Steel hose clamp](/img/be7006c56abe1792.webp)

- 例如，可以使用金属环。
- 使用十字螺丝刀松开金属环。
- 将金属环的一端滑入三个安装槽中最方便的一个。
- 将设备放置在要安装的立杆上。
- 将安装环的自由端滑回其闭合锁扣处，并使用螺丝刀拧紧。

建议使用扎带将以太网线缆固定在立杆上，固定点距设备约 30 cm。

作为附加选项，可以使用 “quickMOUNT-X”——一种可单独购买的安装支架，便于调节。产品网页：https://mikrotik.com/product/qm_x

![quickMOUNT PRO pole bracket](/img/8f9318498c6d2b23.webp)

 特殊设计支持在立杆上进行垂直和水平调节。

## 接地 {#grounding}

设备带有接地连接（标记为 ⏚），应将其连接到设备所在塔架或建筑物的接地装置。这样做可大幅降低静电放电和雷击造成损坏的风险。

## 供电 {#powering}

Cube Lite60 支持通过 Passive PoE 注入器提供 DC ⎓ 供电（随附一个电源和一个 PoE 注入器），接受 12-28 V DC ⎓，最大负载功耗为 4 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 PoE+DATA 端口。
- 将本地网络 (LAN) 的以太网线连接到 PoE 适配器。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 扩展槽和端口 {#extension-slots-and-ports}

- 10/100 以太网端口。
- 集成 5 GHz 802.11a/n/ac 接口，配有内置天线。
- WiGig 芯片组 QCA6335。

## Reset 按钮 {#reset-button}

routerBOOT 复位按钮具有以下功能。按住按钮并接通电源，然后：

- 当绿色 LED 开始闪烁时松开按钮，将 RouterOS 配置重置为默认值。
- 当 LED 变为绿色常亮时松开按钮，清除所有配置和默认设置。
- 当 LED 熄灭后（约 20 秒）松开按钮，使设备查找 Netinstall 服务器（通过网络重新安装 RouterOS 时需要）。
无论使用上述哪种选项，如果在设备通电前按下按钮，系统将加载备份 RouterBOOT 加载器。适用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装包含随设备附带的以下配件：

- EU/US 开关电源 24V DC ⎓，0.8 A，9 W，Level VI，线缆：1.5 m。
- 带屏蔽以太网线缆/连接器的 POE Injector（RBPOE）。
- Cube mount。
- 用于 Cube mount 的 K-70 紧固套件。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS 软件版本 *v6.47.2.*。具体的出厂预装版本号可在 RouterOS 菜单 /system resource 中查看。其他操作系统尚未经过测试。

## 备注 {#notes}

本设备符合 ETSI 法规规定的最大发射功率限制。欧盟范围内的频率和最大发射功率如下：57-66GHz：34.92 dBm。60 GHz 频段的工作模式：58.32 GHz、60.48 GHz、62.64 GHz。本设备已获认证，可在点对多点应用中用于室外。在以下国家/地区，本设备不能用于固定点对点应用：

![Restriction pictogram with the countries it applies to: AT, BE, BG, CH, CY, CZ, DE, DK, EE, EL, ES, FI, FR, HR, HU, IE, IS, IT, LI, LT, LU, LV, MT, NL, NO, PL, PT, RO, SE, SI, SK, TR and UK (NI)](/img/01438e2d9209ce7d.webp)

## Federal Communication Commission Interference Statement

| Model | FCCID |
| --- | --- |
| CubeG-5ac60adpair | TV7CB5A60 |

本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境提供合理保护，防止有害干扰。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备产生、使用并可辐射射频能量，如未按说明书安装和使用，可能对无线电通信造成有害干扰。在居住区使用本设备很可能造成有害干扰，在此情况下，用户需自行承担费用纠正干扰。

**FCC 警告：** 未经合规责任方明确批准的任何更改或修改，都可能导致用户无权操作本设备。

本设备符合 FCC 规则第 15 部分的规定。其运行须满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致意外运行的干扰。

除非符合 FCC CFR §15.255 (b) 中列出的条件，否则不得在航空器上操作本设备。

**重要提示。FCC 辐射暴露声明：**
本设备符合 FCC 针对非受控环境规定的辐射暴露限值。安装和操作本设备时，辐射体与身体之间应保持至少 21 cm 的距离。
用于连接外设的所有线缆必须屏蔽并接地。使用未屏蔽且未接地的线缆连接外设进行操作，可能对无线电和电视接收造成干扰。

## Innovation, Science and Economic Development Canada

| Model | IC |
| --- | --- |
| CubeG-5ac60adpair | 7442A-CB5A60 |

本设备包含符合加拿大创新、科学和经济发展部免许可 RSS 标准的免许可发射器/接收器。操作须符合以下两个条件：(1) 本设备不得造成干扰。(2) 本设备必须接受任何干扰，包括可能导致设备运行异常的干扰。

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes : 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

本 A 类数字设备符合加拿大 ICES-003。

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

除 ISED RSS-210 附录 J.1 中列出的条件外，不得在飞机上操作本设备。

除 ISED RSS-210 附录 J.1 中列出的条件外，不得在飞机上使用本设备。

**重要提示。IC 辐射暴露声明：**
本设备符合 IC RSS-102 针对非受控环境规定的辐射暴露限值。安装和操作本设备时，辐射源与人体之间的距离至少应为 21cm。
本设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和操作本设备时，辐射源与人体之间的距离至少应为 21cm。

## UKCA marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

| Частотный каналы | Мощность передатчика |
| --- | --- |
| 5650-5850 МГц | ≤10 Вт |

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

Mikrotīkls SIA 特此声明，无线电设备类型 CubeG-5ac60adpair 符合指令 2014/53/EU。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products

### WiGig

| Operational channels / Maximum output power Betriebskanäle / maximale Ausgangsleistung Canaux opérationnels / puissance de sortie maximale Canali operativi / massima potenza di uscita Canales operacionales / potencia de salida máxima Операционные каналы / максимальная выходная мощность | 58.32 GHz / &lt;40 dBm |
| --- | --- |
| 60.48 GHz / &lt;40 dBm | |
| 62.64 GHz / &lt;40 dBm | |

## WLAN

| Operating Frequency / Maximum output power Betriebsfrequenz / maximale Ausgangsleistung Fréquence de fonctionnement / puissance de sortie maximale Frequenza operativa / massima potenza di uscita Frecuencia de funcionamiento / potencia de salida máxima Рабочая частота / максимальная выходная мощность | 5470-5725 MHz / 27 dBm |
| --- | --- |
