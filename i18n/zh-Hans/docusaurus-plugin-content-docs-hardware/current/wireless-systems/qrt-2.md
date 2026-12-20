---
title: "QRT 2"
slug: /qrt-2
source: https://manual.mikrotik.com/hardware/qrt-2
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-20T00:21:49.328Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

QRT 是一款室外 CPE 设备，硬件规格如下：

![QRT 2](/img/aba055f98926df06.webp)

## [QRT 2](https://mikrotik.com/product/RBQRTG-2SHPnDr2) (RBQRTG-2SHPnD)

## 快速入门 {#quickstart}

按照以下简要步骤设置设备：

- 使用以太网线将设备连接到随附 PoE 注入器的 data+power 端；
- 将 PoE 注入器的数据端连接到计算机；
- 将电源适配器连接到 PoE 注入器；
- 通过 Web 浏览器，使用 **WebFig** 或 **WinBox** 工具（https://mt.lv/winbox）配置设备。**提供多种配置方式以确保可访问性；**
- 打开 http://192.168.88.1 即可访问 **WebFig**；使用 **WinBox** 时，请下载该工具，进入 **Neighbors** 选项卡，然后单击 MAC 地址。用户名为 “**admin**”，密码为空（对于部分型号，请查看贴纸上的用户密码和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件更新到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 在“Quick Set”菜单中设置以下内容：选择您所在的国家/地区，以应用国家/地区法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。
- 将设备安装在所需位置，请参阅（链接）

## 扩展槽和端口 {#extension-slots-and-ports}

千兆以太网端口，以太网端口支持被动 PoE。

2.4 GHz 无线，支持的协议 802.11b/g/n，天线增益 17 (dBi)。

## 打开锁扣 {#opening-latch}

要访问以太网端口和复位按钮，请打开锁扣：

![Underside of the QRT 2 with the latch over the Ethernet port, arrows pointing down](/img/1cc7a712a6a341f7.webp)

- 将锁扣从设备上向下拉出。
- 抬起锁扣，但不要将其完全拆下。

![QRT 2 latch pulled out and lifted, arrows pointing upwards](/img/bfaed7cbeee8d4a5.webp)

## 正面状态 LED 行为 {#front-status-led-behavior}

RouterOS 允许用户按需要配置每个 LED 的活动。可以将 LED 配置为显示无线信号强度、在接口流量活动时闪烁，以及许多其他选项。详情请参阅 [LEDs](./docs/hardware/leds/) 手册页。
该设备的默认出厂配置：

![QRT 2 LED panel with numbered LEDs 1 to 4 labeled PWR, ETH, USR and signal strength](/img/3b568ebffbd94538.webp)

蓝色常亮 – 设备已通电。
绿色常亮 – 已连接以太网端口。
绿色常亮 – 用户自定义 LED。
绿色常亮 – 五个绿色 LED 的组合，显示信号强度。

## 安装 {#mounting}

该设备设计用于户外，安装在桅杆上，所有所需线缆均通过设备的锁扣接入。

*该设备的安装和配置应由具备资质的人员完成。*

安装在桅杆上时，请确保线缆馈入口朝下。
该设备的 IP 防护等级为 IP54。建议使用 Cat5/6 屏蔽线缆。
警告！本设备的安装和操作应保证设备与人体之间至少保持 30 cm 的距离。在住宅环境中操作本设备可能会产生无线电干扰。QRT 包装箱内含多个需要组装的部件。请按以下步骤操作：

- 使用随附的四颗螺丝将两个支架（A）固定到旋转调节器（B）上（使用 PH1 螺丝刀）。

![QRT 2 mounting parts: swivel adjuster B and bracket A with four screws](/img/f2a401efc69d5463.webp)

- 将两个 U 型螺栓（C）套在桅杆或立柱上，并穿过旋转调节器（D）上的孔。然后拧紧 U 型螺栓，每个螺栓各配一个普通垫圈、一个弹簧垫圈和一个螺母，如右图所示。所有螺母均需使用尺寸为 10（3/8 in）的扳手拧紧。立柱的最大直径可达 70 mm。

![QRT 2 bracket on a pole with U-bolts C, nuts and washers, and part D](/img/566b4a72f051a36b.webp)

- 使用安装支架（E），将其放到天线背面。每颗内置螺栓依次安装一个橡胶环、一个垫圈和一个螺母。

![Back of the QRT 2 with mounting bracket E and the swivel adjuster being attached](/img/2b7396442b92f286.webp)

- 将旋转调节器安装到安装支架上。使用长螺栓并置于位置（F）。将一枚普通垫圈和一枚弹簧垫圈装到较短的螺钉上，然后将其装入位置（G）。不要拧得过紧，因为现在需要调节天线。

![QRT 2 swivel adjuster F on a pole, screws and nuts at positions G](/img/a6a3b8817862ac1b.webp)

- 根据软件中的无线信号调节好天线的水平和角度后，拧紧所有螺母。记录角度值，以供日后参考。
风载荷 16 kg @ 40 m/s，9 kg @ 30 m/s；

## 接地 {#grounding}

安装基础设施（塔架和桅杆）以及路由器本身必须正确接地。设备背面配有接地线固定螺丝。将接地线连接到接地螺丝，然后将接地线的另一端连接到已接地的桅杆，请参见图片：

![QRT 2 grounding point with a wing nut, washers and screw on the backside](/img/f54eca22e5502899.webp)

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 启动期间按住此按钮，直到 LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开即可开启 CAP 模式。设备随后将查找 CAPsMAN 服务器（共 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（共 15 秒）。
无论使用上述哪种方式，如果在给设备通电之前按下按钮，系统将加载备份 RouterBOOT 加载器。适用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装内包含设备随附的配件：

- 安装元件：QRT U Bolt，钢 - 镀锌，直径 6 mm，U 型桅杆夹，天线支架。
- EU 开关电源 24 V，0.8 A，19.2 W，DC ⎓，85.3 %，VI，线缆：150 cm Hor CMC。
- K-QRT_Fastening 套件，用于 QRT。
- ZCPOEC006-R2_Gigabit PoE 注入器线缆，带屏蔽连接器。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 规格 {#specifications}

有关本产品的更多信息、规格、图片、下载和测试结果，请访问我们的网页：https://mikrotik.com/product/RBQRTG-2SHPnDr2

## MikroTik 移动应用 {#mikrotik-mobile-app}

![Get it on Google Play](/img/b0984aa3ad3c6d58.webp)

![Download on the App Store](/img/25f50553ffd86eaf.webp)

![MikroTik mobile app icon](/img/8d294e5cd375c591.webp)

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

## Federal Communication Commission Interference Statement

FCC ID: TV7RBQRTG2SHPND

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。
本设备会产生、使用并可能辐射射频能量，如果未按说明安装和使用，可能对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭再打开设备来确定），建议用户尝试采取以下措施之一来消除干扰：

- 重新调整或移动接收天线。
- 增大设备与接收器之间的间距。
- 将设备连接到与接收器所连接电路不同的插座上。
- 如需帮助，请咨询经销商或有经验的无线电/电视技术人员。
FCC 警告：任何未经合规责任方明确批准的更改或修改都可能使用户操作本设备的权限失效。
本设备符合 FCC 规则第 15 部分。其运行须满足以下两个条件：（1）本设备不得产生有害干扰，且（2）本设备必须接受收到的任何干扰，包括可能导致意外操作的干扰。本设备及其天线不得与任何其他天线或发射器并置或协同运行。
重要：射频辐射暴露。
本设备符合 FCC 针对非受控环境规定的射频辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间的最小距离应为 30 cm。
**天线安装。警告：** 安装人员有责任确保在美国（或适用 FCC 规则的地区）使用授权天线时，仅使用与本产品一起认证的天线。根据 FCC 规则 CFR47 part 15.204，明确禁止使用未与本产品一起认证的任何天线。安装人员应根据国家法规和天线类型配置天线的输出功率级别。带连接器的设备必须由专业人员安装，以确保符合健康与安全要求。

## Innovation, Science and Economic Development Canada

IC:7442A-QRTG2SHPND
本设备符合加拿大工业部的免许可 RSS 标准。运行须满足以下两个条件：（1）本设备不得产生干扰，且（2）本设备必须接受任何干扰，包括可能导致设备意外运行的干扰。
本设备符合加拿大工业部适用于免许可无线电设备的 CNR 标准。其使用须满足以下两个条件：（1）本设备不得产生干扰，且（2）设备用户必须接受设备受到的任何无线电干扰，即使该干扰可能影响设备的正常运行。
重要：射频辐射暴露。
本设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间的最小距离应为 30 cm。
本设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和使用本设备时，辐射体与身体任何部位之间的最小距离应为 30 cm。
CAN ICES-3 (B)/NMB-3(B)FCC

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

Mikrotīkls SIA 特此声明，无线电设备类型 RBQRTG-2SHPnD 符合指令 2014/53/EU。欧盟符合性声明的全文可从以下互联网地址获取：https://mikrotik.com/products

### 频段使用条款 {#frequency-bands-terms-of-use}

| **频率范围（适用型号）** | **使用的信道** | **最大输出功率（EIRP）** | **限制** |
| --- | --- | --- | --- |
| 2412-2472 MHz | 1 - 13 | 20 dBm | 在所有欧盟成员国使用均不受任何限制 |

**客户有责任遵守当地国家法规，包括在法律允许的频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装！**
