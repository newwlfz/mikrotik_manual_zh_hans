---
title: "QRT 5"
slug: /qrt-5
source: https://manual.mikrotik.com/hardware/qrt-5
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-20T00:21:49.328Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

5GHz AP/Backbone/CPE，双链，千兆以太网。完整规格和手册请参阅 [QRT 5 产品页面](https://mikrotik.com/product/RB911G-5HPnD-QRT)。

Model: RB911G-5HPnD-QRT

![QRT 5](/img/d1903c5423db6850.jpg)

## [QRT 5](https://mikrotik.com/product/RB911G-5HPnD-QRT) (RB911G-5HPnD-QRT)

## 安全警告 {#safety-warnings}

- 处理任何设备之前，请先了解电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应按照所有国家和地区的法律法规执行。
- 在任何墙面上安装接入点的所有安装方式均需获得当地管辖部门的认可。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计用于在室外立杆上安装。开始安装前，请仔细阅读安装说明。使用错误的硬件和配置，或未遵循正确的操作步骤，可能导致人员处于危险境地并损坏系统。
- 仅使用制造商批准且可在本产品原包装中找到的电源和附件。
- 将系统连接到电源之前，请先阅读安装说明。
- 我们无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 如果设备发生故障，请断开其电源。最快的断开方式是从电源插座上拔下电源插头。
- 客户有责任遵守当地国家的法规，包括在合法频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。
- 这是 A 类设备。在居住环境中，本产品可能造成无线电干扰，此时用户可能需要采取适当的措施。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

- 用以太网线将设备连接到随附 PoE 注入器的数据+供电端；
- 将 PoE 注入器的数据端连接到计算机；
- 将电源适配器连接到 PoE 注入器；
- 使用 Web 浏览器，通过 **WebFig** 或 **WinBox** 工具（https://mt.lv/winbox）配置设备。**有多种配置方法可用以确保可访问性；**
- 打开 http://192.168.88.1 访问 **WebFig**；对于 **WinBox**，请下载该工具，转到 **Neighbors** 选项卡，然后单击 MAC 地址。用户名为“**admin**”，密码为空（或对于某些型号，请查看贴纸上的用户名和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，并重启设备；
- 将 RouterOS 软件更新到最新版本可确保最佳性能、稳定性和安全更新；
- 在“Quick Set”菜单中设置以下内容：选择您所在的国家/地区，以应用国家/地区法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。
- 将设备安装到所需位置，请参阅（链接）

## 扩展槽和端口 {#extension-slots-and-ports}

千兆以太网端口，以太网端口支持被动 PoE。

5 GHz 无线，支持的协议为 802.11a/n，天线增益 24 (dBi)。

## 打开锁扣 {#opening-latch}

要访问以太网端口和复位按钮，请打开锁扣：

![Underside of the QRT 2 with the latch over the Ethernet port, arrows pointing down](/img/1cc7a712a6a341f7.webp)

- 将锁扣从设备向下拉出。
- 抬起锁扣，但不要将其完全拆下。

![QRT 2 latch pulled out and lifted, arrows pointing upwards](/img/bfaed7cbeee8d4a5.webp)

## 正面状态 LED 行为 {#front-status-led-behavior}

RouterOS 允许按用户意愿配置每个 LED 的活动。可以将 LED 配置为显示无线信号强度、在接口流量活动时闪烁，以及许多其他选项。详情请参阅 [LED](./docs/hardware/leds/) 手册页。
本设备的默认出厂配置：

![QRT 2 LED panel with numbered LEDs 1 to 4 labeled PWR, ETH, USR and signal strength](/img/3b568ebffbd94538.webp)

- 蓝色常亮 – 设备已通电。
- 绿色常亮 – 以太网端口已连接。
- 绿色常亮 – 用户定义的 LED。
- 绿色常亮 – 五个绿色 LED 组成的一组，显示信号强度。

## 安装 {#mounting}

该设备设计用于户外，安装在桅杆上，所有所需线缆均通过设备锁扣接入。

*该设备的安装和配置应由具备资质的人员完成。*

安装在桅杆上时，请确保线缆馈线朝向下方。
该设备的 IP 防护等级为 IP54。建议使用 Cat5/6 屏蔽网线。
警告！该设备的安装和操作应确保设备与人体之间保持至少 30 cm 的距离。在住宅环境中操作该设备可能产生无线电干扰。QRT 包装箱内有多个需要组装的部件。请按以下步骤操作：

- 使用随附的四颗螺钉（使用 PH1 螺丝刀），将两个支架（A）固定到旋转调节器（B）上。
![QRT 2 安装部件：旋转调节器 B 和支架 A，以及四颗螺钉](/img/f2a401efc69d5463.webp)
- 将两个 U 型螺栓（C）套在桅杆或杆体上，并使其穿过旋转调节器（D）上的孔。然后拧紧 U 型螺栓，每个螺栓各配一个平垫圈、一个弹簧垫圈和一个螺母，如右图所示。所有螺母均需使用 10 号（3/8 in）扳手拧紧。杆体的最大直径可达 70 mm。

![QRT 2 bracket on a pole with U-bolts C, nuts and washers, and part D](/img/566b4a72f051a36b.webp)

- 将安装支架（E）放到天线背面。每颗内置螺栓按以下顺序安装一个橡胶圈、一个垫圈和一个螺母。
![QRT 2 背面，正在安装支架 E 和旋转调节器](/img/2b7396442b92f286.webp)
- 将旋转调节器固定到安装支架上。在位置（F）处使用长螺栓。在较短的螺钉上各装一个平垫圈和一个弹簧垫圈，然后将其放入位置（G）。不要拧得过紧，因为此时需要调整天线。
![QRT 2 旋转调节器 F 位于杆上，螺钉和螺母位于位置 G](/img/a6a3b8817862ac1b.webp)
- 根据软件中的无线信号调整好天线的水平和角度后，拧紧所有螺母。记录角度值以备日后参考。
风载荷：16 kg @ 40 m/s，9 kg @ 30 m/s；

## 接地 {#grounding}

安装基础设施（塔架和桅杆）以及路由器本身都必须正确接地。设备背面带有接地线固定螺钉。将接地线连接到接地螺钉，然后将接地线的另一端连接到已接地的桅杆，请参阅图片：

![QRT 2 grounding point with a wing nut, washers and screw on the backside](/img/f54eca22e5502899.webp)

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 启动期间按住此按钮，直到 LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开即可开启 CAP 模式。设备随后将查找 CAPsMAN 服务器（共 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（共 15 秒）。
无论使用上述哪种方式，如果在给设备通电之前按下按钮，系统将加载备份 RouterBOOT 加载器。适用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装内包含设备随附的配件：

安装组件：QRT U Bolt、钢制 - 镀锌、直径 6 mm、U 型桅杆夹、天线安装座。
EU/US 开关电源 24 V，0.8 A，19.2 W，DC ⎓，85.3 %，VI，线缆：150 cm Hor CMC。
K-QRT_Fastening set for QRT。
ZCPOEC006-R2_Gigabit POE injector cable with shielded connector。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 规格 {#specifications}

有关该产品的更多信息、规格、图片、下载和测试结果，请访问我们的网页：https://mikrotik.com/product/RB911G-5HPnD-QRT

## MikroTik 移动应用 {#mikrotik-mobile-app}

![Get it on Google Play](/img/b0984aa3ad3c6d58.webp)

![Download on the App Store](/img/25f50553ffd86eaf.webp)

![MikroTik mobile app icon](/img/8d294e5cd375c591.webp)

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境提供合理保护，防止有害干扰。

本设备产生、使用并可辐射射频能量，如未按说明书安装和使用，可能对无线电通信造成有害干扰。在居住区使用本设备很可能造成有害干扰，在此情况下，用户需自行承担费用纠正干扰。

FCC 警告：未经合规责任方明确批准的任何变更或改装，都可能导致用户失去操作本设备的权限。

本设备符合 FCC 规则第 15 部分的规定。其运行须满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致意外运行的干扰。

注意：本设备已在外围设备上使用屏蔽电缆进行测试。必须使用屏蔽电缆连接本设备，以确保合规。

## Innovation, Science and Economic Development Canada

本设备包含符合加拿大创新、科学和经济发展部免许可 RSS 的免许可发射器/接收器。操作须满足以下两个条件：(1) 本设备不得造成干扰。(2) 本设备必须接受任何干扰，包括可能导致设备运行异常的干扰。

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes : 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

本 A 类数字设备符合加拿大 ICES-003。

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

在 5150–5250 MHz 频段内工作的设备仅限室内使用，以降低对同信道移动卫星系统产生有害干扰的可能性。

在 5 150 至 5 250 MHz 频段内工作的设备仅限室内使用，以降低对使用相同信道的移动卫星系统产生有害干扰的风险。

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

Mikrotīkls SIA 特此声明，无线电设备型号 RB911G-5HPnD-QRT 符合指令 2014/53/EU。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products

### 频段使用条款 {#frequency-bands-terms-of-use}

| **频率范围（适用型号）** | **使用的信道** | **最大输出功率（EIRP）** | **限制** |
| --- | --- | --- | --- |
| 5470-5725 MHz | 100 - 140 | 27 dBm | 在所有欧盟成员国使用均无任何限制 |

**客户有责任遵守当地国家法规，包括在法律允许的频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装！**

本 MikroTik 设备符合 ETSI 规定中 WLAN 最大发射功率限值。详细信息请参阅上文的《符合性声明》。 / This MikroTik device meets Maximum WLAN transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen WLAN- Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.
