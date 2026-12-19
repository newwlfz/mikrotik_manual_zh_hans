---
title: "Cube 60G ac"
slug: /cube-60g-ac
source: https://manual.mikrotik.com/hardware/cube-60g-ac
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T17:59:39.669Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

本指南可下载为 <a href="/assets/files/cube-60g-ac-7e3dd676a4ff5db95f246423cacbfc1a.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![Cube 60G ac](/img/e1fbe52194fa5d7e.webp)

## [Cube 60G ac](https://mikrotik.com/product/cube_60g_ac) (CubeG-5ac60ad)

客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，请了解电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家法律和法规。
- 在任意墙面上安装接入点的所有安装方法均须获得当地管辖部门的认可。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计用于在室外立杆上安装。开始安装前，请仔细阅读安装说明。未使用正确的硬件和配置，或未遵循正确的操作步骤，可能对人员造成危险并损坏系统。
- 仅使用制造商认可的电源和配件，这些电源和配件可在本产品的原包装中找到。
- 将系统连接到电源之前，请阅读安装说明。
- 因设备使用不当而导致的事故或损坏，无法保证不会发生。请谨慎使用本产品，风险自负！
- 设备发生故障时，请断开其电源。最快的方法是从电源插座上拔下电源插头。
- 客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。
- 本设备为 A 类设备。在居住环境中，本产品可能产生无线电干扰，此时用户可能需要采取适当的措施。

## 快速入门 {#quickstart}

- 使用以太网线缆将设备连接到随附的 PoE 注入器；
- 将 PoE 注入器连接到 PC 或网络交换机；
- 将电源适配器连接到 PoE 注入器；
- 下载 WinBox 配置工具 https://mt.lv/winbox，打开 WinBox 并连接到设备；
- 默认 IP：`192.168.88.1`，用户名：**admin**，无密码（对于某些型号，请查看贴纸上的用户名和无线密码）；
- 从 https://mikrotik.com/download 下载最新的 RouterOS 软件；
- 选择 ARM packages，并将其保存到 PC；
- 打开 WinBox 并上传已下载的软件包，将其拖放到任意窗口中；
- 重启设备；
- 再次连接，在 Wireless 菜单的 W60G 标签页中选择 Region，并在 **QuickSet** 菜单中设置 Country，以应用国家/地区法规设置。
*如果设备发生 RX 阻塞情况，设备将在几秒后恢复信号。*

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 扫描二维码并选择所需操作系统。
- 安装并打开应用程序。
- 默认情况下，IP 地址和用户名已预先填入。
- 单击 Connect，通过无线网络建立与设备的连接。
- 选择 Quick setup，应用程序将通过几个简单步骤引导您完成所有基本配置设置。
- 可使用高级菜单完整配置所有必要设置。

## 配置 {#configuration}

登录后，建议在 QuickSet 菜单中点击“Check for updates”按钮，因为将 RouterOS 软件更新到最新版本可确保最佳的性能和稳定性。对于无线型号，请确保已选择设备使用所在的国家，以符合当地法规。
RouterOS 除本文档所述内容外还包含许多配置选项。建议从此处开始了解各种可能性：https://mt.lv/help 如果没有可用的 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，Internet 端口的所有访问均被阻止）。
为便于恢复，可以从网络引导设备（参见 ）。
如果设备丢失连接，请等待几秒，设备将自动恢复连接。

## 组装和安装 {#assembly-and-mounting}

设备可安装在垂直或水平的杆上，如图 A 和 B 所示。请注意，安装时设备的底部卡扣必须朝下。最大杆直径为 51 mm。

本设备的安装和配置应由经过认证的人员完成。

选择所需位置，设备需要精确调节以获得最佳性能。

- 使用 ph0 螺丝刀，用随附的螺钉将随附的支架安装到设备背面。
- 使用 8 mm 棘轮扳手，通过 U bolt bracket 安装到立杆上。
- 将螺栓放入三个位置之一，这些位置可实现微调；放在中间位置时可在 23 度范围内调节，如需进一步调节，请将螺钉更换到其他位置。

![Cube 60G ac mounting steps 1 to 3 on a pole, with variants A and B of the bracket position](/img/acd1ca316e8c01cd.webp)

本设备的 IP 防护等级为 IP54。在室外安装时，请确保所有线缆开口朝下。建议使用 POE injector，并使用 Cat6 屏蔽电缆进行正确接地。使用和安装本设备时，请注意最大允许暴露（MPE）安全距离，辐射体与身体之间至少保持 20 cm。

此外，设备还可安装在设备背面的三个安装槽之一。

![Cube 60G ac back with three mounting slots marked by arrows](/img/c5e03fa807689f16.webp)

![Steel hose clamp](/img/be7006c56abe1792.webp)

- 例如，可以使用金属环。
- 使用十字螺丝刀松开金属环。
- 将金属环的一端穿过三个安装槽中最合适的一个。
- 将设备放置在立杆上的预定安装位置。
- 将安装环松开的末端滑回其闭合卡扣，并使用螺丝刀拧紧。

建议使用扎带将以太网线缆固定在立杆上。固定点距设备约 30 cm。

作为附加选项，可以使用 “quickMOUNT-X” 安装支架以便于调节，该支架需单独购买。产品页面：https://mikrotik.com/product/qm_x

![quickMOUNT PRO pole bracket](/img/8f9318498c6d2b23.webp)

 特殊设计使其可在立杆上进行垂直和水平调节。

## 接地 {#grounding}

设备带有一个接地连接（标记为 ⏚），应将其连接到设备使用所在塔架或建筑物的接地装置。这样可以显著降低静电放电和雷击造成损坏的风险。

## 供电 {#powering}

设备通过 Passive PoE 注入器接受 DC ⎓ 电源（随附一个电源和一个 PoE 注入器），接受 12-28 V DC ⎓，最大负载功耗为 4 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

将设备的以太网线连接到 PoE 适配器的 PoE+DATA 端口。
将以太网线从本地网络（LAN）连接到 PoE 适配器。
将电源线连接到适配器，然后将电源线插入电源插座。

## 扩展槽和端口 {#extension-slots-and-ports}

- 10/100 以太网端口。
- 集成 5 GHz 802.11a/n/ac 接口，配有内置天线。
- WiGig 芯片组 QCA6335。

## Reset 按钮 {#reset-button}

routerBOOT 复位按钮具有以下功能。按下按钮并接通电源，然后：

- 当绿色 LED 开始闪烁时松开按钮，将 RouterOS 配置重置为默认值。
- 当 LED 变为常亮绿色时松开按钮，清除所有配置并恢复默认值。
- 当 LED 熄灭（约 20 秒）后松开按钮，使设备查找 Netinstall 服务器（通过网络重新安装 RouterOS 时必需）。
无论使用上述哪种选项，如果在设备通电前按下按钮，系统将加载备用 RouterBOOT 加载器。适用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装包含随设备附带的以下配件：

- EU/US 开关电源 24V DC ⎓，0.8 A，9 W，Level VI，线缆：1.5 m。
- 带屏蔽以太网线缆/连接器的 POE Injector（RBPOE）。
- Cube mount。
- 用于 Cube mount 的 K-70 紧固套件。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS 软件版本 *v6.47.2*。具体的出厂安装版本号可在 RouterOS 菜单 /system resource 中查看。其他操作系统尚未经过测试。

该设备符合 ETSI 法规规定的最大发射功率限制。在欧盟范围内，频率和最大发射功率如下所列：57-66GHz：34.92 dBm。60 GHz 频段的工作模式：58.32 GHz、60.48 GHz、62.64 GHz、64.80 GHz。该设备已通过认证，可用于点对多点应用的室外使用。在以下国家/地区，该设备不能用于固定点对点应用：

![Restriction pictogram with the countries it applies to: AT, BE, BG, CH, CY, CZ, DE, DK, EE, EL, ES, FI, FR, HR, HU, IE, IS, IT, LI, LT, LU, LV, MT, NL, NO, PL, PT, RO, SE, SI, SK, TR and UK (NI)](/img/01438e2d9209ce7d.webp)

## Federal Communication Commission Interference Statement

| Model | FCCID |
| --- | --- |
| CubeG-5ac60ad | TV7CB5A60 |

本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境提供合理保护，防止有害干扰。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备产生、使用并可辐射射频能量，如未按说明书安装和使用，可能对无线电通信造成有害干扰。在居住区使用本设备很可能造成有害干扰，在此情况下，用户需自行承担费用纠正干扰。

**FCC 警告：** 未经合规责任方明确批准的任何更改或修改，都可能导致用户无权操作本设备。

本设备符合 FCC 规则第 15 部分的规定。其运行须满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致意外运行的干扰。

除非符合 FCC CFR §15.255 (b) 中列出的条件，否则不得在航空器上操作本设备。

**重要：FCC 辐射暴露声明：**
本设备符合 FCC 针对非受控环境规定的辐射暴露限值。安装和操作本设备时，辐射体与人体之间应保持至少 21cm 的距离。
用于连接外围设备的所有线缆必须屏蔽并接地。使用未屏蔽且未接地的线缆连接外围设备运行，可能对无线电和电视接收造成干扰。

## Innovation, Science and Economic Development Canada

| Model | IC |
| --- | --- |
| CubeG-5ac60ad | 7442A-CB5A60 |

本设备包含符合加拿大创新、科学和经济发展部免许可 RSS 标准的免许可发射器/接收器。操作须符合以下两个条件：(1) 本设备不得造成干扰。(2) 本设备必须接受任何干扰，包括可能导致设备运行异常的干扰。

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes : 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

本 A 类数字设备符合加拿大 ICES-003。

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

除 ISED RSS-210 附录 J.1 中列出的条件外，不得在飞机上操作本设备。

除 ISED RSS-210 附录 J.1 中列出的条件外，不得在飞机上使用本设备。

在 5150–5250 MHz 频段内工作的设备仅限室内使用，以降低对同信道移动卫星系统产生有害干扰的可能性。

在 5 150 至 5 250 MHz 频段内工作的设备仅限室内使用，以降低对使用相同信道的移动卫星系统产生有害干扰的风险。

**重要：IC 辐射暴露声明：**
本设备符合 IC RSS-102 中针对非受控环境规定的辐射暴露限值。安装和操作本设备时，辐射体与身体之间应保持至少 21 cm 的距离。
本设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和使用本设备时，辐射源与身体之间应保持至少 21 cm 的距离。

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

Mikrotīkls SIA 特此声明，无线电设备类型 CubeG-5ac60ad 符合指令 2014/53/EU。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products

### WiGig

| Operational channels / Maximum output power Betriebskanäle / maximale Ausgangsleistung Canaux opérationnels / puissance de sortie maximale Canali operativi / massima potenza di uscita Canales operacionales / potencia de salida máxima Операционные каналы / максимальная выходная мощность | 58.32 GHz / &lt;40 dBm |
| --- | --- |
| 60.48 GHz / &lt;40 dBm | |
| 62.64 GHz / &lt;40 dBm | |

## WLAN

| Operating Frequency / Maximum output power Betriebsfrequenz / maximale Ausgangsleistung Fréquence de fonctionnement / puissance de sortie maximale Frequenza operativa / massima potenza di uscita Frecuencia de funcionamiento / potencia de salida máxima Рабочая частота / максимальная выходная мощность | 5470-5725 MHz / 27 dBm |
| --- | --- |
