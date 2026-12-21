---
title: "LtAP mini"
slug: /ltap-mini
source: https://manual.mikrotik.com/hardware/ltap-mini
captured_at: '2026-12-21T10:04:38.427Z'
translated_at: "2026-12-21T12:19:30.957Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![LtAP mini](/img/ef26d7a069bd38f5.jpg)

## [LtAP mini](https://mikrotik.com/product/ltap_mini) (RB912R-2nD-LTm)

LtAP mini 是一款无线接入点，配备两个 SIM 卡槽，用于 3G/LTE 数据传输。LtAP mini 设计为配合您自己的调制解调器使用。

## 安全警告 {#safety-warnings}

- 操作任何设备之前，都要了解与电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家和地区的法律法规。
- 在任何墙面上安装接入点的所有安装方法均须获得当地主管部门认可。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计为在室外立杆上安装，但也可在室内安装。开始安装前请仔细阅读安装说明。使用错误的硬件和配置或未遵循正确步骤，可能导致人员处于危险境地并对系统造成损坏。
- 只能使用制造商批准且可在本产品原包装中找到的电源和附件。
- 将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 设备发生故障时，请断开其电源。最快的方法是拔下电源插座上的电源插头。
- 客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择 (DFS) 要求。所有 MikroTik 无线设备必须由专业人员安装。

- 该设备未经 UL 室外使用测试。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 连接 {#connecting}

- 安装所需的调制解调器（见 ""）。
- 如需使用 GPS，则需要外接天线（见 ""）。
- 选择供电方案（见 ""）。
- 将 Internet 网线连接到以太网端口。
- 将计算机的 IP 配置设置为*自动*（DHCP）。
- 如果不使用 PoE，请连接直流电源插孔以启动设备。
- 设备将启动，无线网络将可供连接。
- 在 PC、手机或其他设备上打开网络连接，搜索 MikroTik 无线网络并连接到该网络。
- 连接到无线网络后，在 Web 浏览器中打开 http://192.168.88.1 开始配置；由于默认没有密码，将自动登录（某些型号的用户名和无线密码请查看贴纸）。也可以使用移动应用（见 ""）和 WinBox 配置工具 https://mt.lv/winbox 进行配置。
- 应点击“Check for updates”按钮，将 RouterOS 软件更新到最新版本，以确保最佳性能和稳定性。
- 选择所在国家/地区以应用相应的法规设置，并在随后加载的屏幕上设置密码。
- *以下 RouterOS "npk" 软件包是产品核心功能所必需的：gps、system。*

## 安装 {#mounting}

![LtAP mini with numbered arrows at the mounting points 1 to 4](/img/68d9301126412ebe.webp)

- 可使用设备两侧提供的螺丝孔将设备固定在墙上。安装时应使线缆开口朝下，如下图所示。
- 端口由一个小门保护，该门通过一颗螺丝固定。请使用 Philips PH2 螺丝刀打开小门以接触端口。
- 该门为所有可用端口预留了可拆卸的开口，但只需拆开你将使用的开口。该设备可在室内和室外使用。该设备的 IP 防护等级为 IP54。
- 设备外壳上预留了可钻孔的位置，用于安装外部 LTE 和 GPS 天线。请使用钻头钻出与所用天线线缆相适配的孔。
此外，还可以选购 “DINrail Pro” 安装支架，其适用于标准 35 mm x 7.5 mm DIN 导轨。https://mikrotik.com/product/dinrail_pro

在室外安装时，确保所有线缆开口朝下。使用 PoE 供电器并做好正确接地。建议使用 Cat6 线缆。

![LtAP mini dimensional drawing with front, side and bottom views](/img/9a7d512c8e08d773.webp)

*警告！本设备的安装和操作应与人体保持至少 20 cm 的距离。在住宅环境中操作本设备可能造成无线电干扰。*
*本设备的安装和配置应由具备资质的人员完成。*

## 供电 {#powering}

所有电压均符合 EN IEC 62368-1 规定的 ES1 以及最大 PS2/LPS 要求。

| **Input Voltage** | DC plug: 8-30 VDC ![DC power jack polarity symbol: minus on the left, plus on the right, center pin](/img/f40c45a76b237ba5.webp) USB: 5 VDC PoE: 8-57 VDC |
| --- | --- |
| **Input Power** | 9W |

- 直接输入电源插孔（外径 5.5 mm、内径 2 mm，母头，中心正极插头）接受 8-30 V DC。
- microUSB 端口接受 5 V 供电。
- Ethernet 端口接受无源 PoE 和 802.3af/at Power over Ethernet，电压为 8-57 V DC（需补偿线缆损耗，因此建议高于 12 V）。
带附件时的最大负载功耗可达 9 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 PoE+DATA 端口。
- 将本地网络 (LAN) 的以太网线连接到 PoE 适配器。
- 将电源线连接到适配器，然后将电源线插入电源插座。

![LtAP mini kit connector side with DC jack, USB, Ethernet, Mode and Reset buttons and serial port](/img/8cb2973499cab5a9.webp)

## 扩展槽和端口 {#extension-slots-and-ports}

- 内置 2 GHz 无线接入点模块，支持 AP/station/bridge/p2p 模式。板载 PIF 天线为内置式。天线增益 1.5 dBi。
- miniPCIe 插槽和两个 SIM 插槽（未安装调制解调器时无法使用，且不能同时使用），用于 3G/4G/LTE 调制解调器。提供板载天线，但机壳上设有用于外置天线的开孔。
- 内置 GPS 模块，提供用于外置天线的 uFL 连接器。如需启用，请将端口设置为 serial0（这会禁用设备上的 DB9 端口）。支持 GPS、GLONASS、BeiDou、Galileo。
- 1 个 10/100 以太网端口，支持自动交叉/直通线缆校正（Auto MDI/X）。直通或交叉线缆均可用于连接其他网络设备。该以太网端口可通过无源 PoE 注入器接受 12-57 V DC 供电。
- 1 个 DB9 RS232 串行端口，用于串口控制台访问。配置为 115200 bit/s、8 个数据位、1 个停止位、无校验。若在 serial0 上启用内置 GPS，则无法使用。
- 1 个 microUSB 2.0 端口，仅用于供电。

## 配置 {#configuration}

RouterOS 除本文档所述内容外，还包含许多配置选项。建议从此处开始了解可用功能：https://mt.lv/help 如果无法使用 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，从互联网端口的所有访问均被阻止）。
出于恢复目的，可以从网络启动设备，请参阅章节。

## miniPCIe 插槽使用 {#minipcie-slot-usage}

本设备配备一个 miniPCIe 插槽，用于 3G/4G/LTE 调制解调器。提供两个 SIM 插槽，可与 miniPCIe 调制解调器配合使用。SIM 插槽不单独使用。
在这种情况下，内部天线不连接（位于外壳内部）。安装 miniPCIe 模块应由具备资质的人员完成，处理电气设备时请遵循安全预防措施：

- 拆包和操作电气组件时，请使用腕部接地带，以避免静电放电（ESD）损坏。
- 使用 Philips PH2 螺丝刀拧下一颗螺钉，打开前盖。
- 拆下外壳底部的四颗螺钉，并取下外壳顶部。您会看到连接在其上的天线。
- 找到 PCB 上的 mini PCIe 插槽，并拆下出厂时固定的两颗螺钉。
- 将随附的厚导热垫贴到卡上，然后将卡安装到 miniPCIe 插槽中，使导热垫位于 PCB 和卡之间。
- 使用先前拆下的两颗螺钉将卡固定到位。
- 将灰色 uFL 连接器连接到调制解调器的 MAIN 天线连接器，将黑色线缆连接到辅助（或 AUX）连接器。
- 要使用外部天线，请安装天线连接器，并使用 6.5 mm 钻头在设备侧面钻孔（参见“”中的描述 4）。
- 有关如何放置橡胶密封圈以获得最佳防水效果，请参见下图。

![Antenna connector with rubber seal and washer fitted through the case wall](/img/57f7ee8c33feb316.webp)

- 将天线接头连接到已安装的卡以及 PCB 上的 GPS 接口；可使用额外的橡胶硅胶将接头固定在卡和 PCB 板上。
- 在卡的顶部贴上一片较薄的导热垫。
- 按相反顺序重新组装。
将设备重新装入外壳并用之前拆下的螺丝固定后，将移动运营商的 SIM 卡滑入 SIM 插槽，芯片朝向与端口标签所示一致。插槽支持 miniSIM（2FF）。合上 SIM 卡的黑色卡扣，将卡固定在插槽中。

![miniPCIe card antenna connectors with cables secured in place](/img/45f214e7c671f1bf.webp)

- 将较薄的热焊盘贴到板卡顶部。
- 按相反顺序重新组装。
将设备重新装入外壳并使用之前拆下的螺钉固定后，把移动运营商的 SIM 卡滑入 SIM 卡槽，芯片朝向如端口标签所示。卡槽支持 miniSIM（2FF）。关闭 SIM 卡的黑色卡扣，将其固定在卡槽中。

## GPS 使用 {#gps-usage}

使用“ACGPSA”，该天线可单独购买。ACGPSA 是一款独立的有源 GPS 天线，工作在 1575.4 MHz 频段。天线尺寸为 46.5 mm x 26.5 mm x 12.5 mm，防护等级为 IP67，内置磁铁并附带双面胶，可轻松固定在各种表面上。它配有带 SMA 接头的 5m 长线缆，可通过 ACSMAUFL 尾纤（不随附，产品代码 ACSMAUFL）连接到 LtAP mini
https://mikrotik.com/product/acgpsa
https://mikrotik.com/product/acsmaufl
要连接 GPS 天线，请参阅“miniPCIe 插槽使用”第 10 步。

**Supports - GPS, GLONASS, BeiDou, Galileo).**

配置信息：[GPS 手册，基础示例](./docs/mobile-networking/gps/#basic-examples)

GPS 使用有源天线，仅可在断电时连接。

## 按钮和跳线 {#buttons-and-jumpers}

### 复位按钮 {#reset-button}

- 在启动期间按住此按钮，直到 LED 开始闪烁，松开按钮以重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开以开启 CAP 模式。设备将开始查找 CAPsMAN 服务器（共 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（共 15 秒）。
无论采用上述哪种方式，如果在设备通电前按住按钮，系统将加载备份 RouterBOOT loader。适用于 RouterBOOT 调试和恢复。

### Mode 按钮 {#mode-button}

可通过 RouterOS 软件配置 Mode 按钮的操作，以执行用户提供的任意 RouterOS 脚本。也可禁用该按钮。Mode 按钮可在 RouterOS 菜单 /system routerboard mode-button 中配置

## 配件 {#accessories}

包装包含随设备附带的以下配件：

- DC ⎓ 开关电源 24 V，1.2 A，28.8 W，86.8 %，VI，线缆：220 cm RA DC。
- DC ⎓ 插头 RA 5.5x2.1x10.5 转 2*24 AWG 镀锡 8 mm 剥线端，长度 0.35 m。
- 带屏蔽以太网线缆/连接器的 PoE 注入器（RBPoE）。
- DC ⎓ 24 V 1.2 A 电源适配器。
- 安装套件 K-55 VMS。
- 弹性导热垫，25x40x3.5 mm。

## 规格 {#specifications}

关于本产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/ltap_mini

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 扫描 QR 码并选择首选操作系统。
- 安装并打开应用程序。
- 默认情况下，IP 地址和用户名已预先填入。
- 选择 Connect 以通过无线网络与设备建立连接。
- 选择 Quick setup，应用程序将通过几个简单步骤引导完成所有基本配置设置。
- 可通过高级菜单完整配置所有必要设置。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉所在地区将设备妥善运输至指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

| Model | FCCID |
| --- | --- |
| RB912R-2nD-LTm | TV7RB912R-2NDLTM |

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备会产生、使用并可能辐射射频能量，如果未按说明安装和使用，可能对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭再打开设备来确定），建议用户尝试采取以下措施之一来消除干扰：

- 调整接收天线的方向或位置。
- 增大设备与接收机之间的距离。
- 将设备连接到与接收机所连电路不同的插座上。
- 咨询经销商或有经验的无线电/电视技术人员以获取帮助。
**FCC 警示：** 任何未经合规责任方明确批准的更改或修改，都可能使用户丧失操作本设备的权限。
本设备符合 FCC 规则第 15 部分。其操作须满足以下两个条件：（1）本设备不得造成有害干扰；（2）本设备必须接受所接收的任何干扰，包括可能导致意外操作的干扰。本设备及其天线不得与任何其他天线或发射器共址放置或结合使用。

**重要提示：射频辐射暴露。**
本设备符合 FCC 针对非受控环境规定的射频辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间应保持至少 20 cm 的距离。

## Innovation, Science and Economic Development Canada

| Model | IC |
| --- | --- |
| RB912R-2nD-LTm | 7442A-912R2NDLTM |

本设备符合加拿大工业部免许可 RSS 标准。操作须满足以下两个条件：(1) 本设备不得产生干扰；(2) 本设备必须接受任何干扰，包括可能导致本设备意外操作的干扰。
本设备符合加拿大工业部适用于免许可无线电设备的 CNR。本设备的使用须满足以下两个条件：（1）本设备不得产生干扰，且（2）本设备用户必须接受所受到的任何无线电干扰，即使该干扰可能影响其正常运行。

本 B 类数字设备符合加拿大 ICES-003 标准。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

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

### 频段使用条款 {#frequency-bands-terms-of-use}

| 频率范围（适用于相关型号） | 使用的信道 | 最大输出功率（EIRP） | 限制 |
| --- | --- | --- | --- |
| 2400-2483.5 MHz | 1 - 13 | 20 dBm | 在所有欧盟成员国使用均不受任何限制 |

**客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装！**

本 MikroTik 设备符合 ETSI 规定中 WLAN 最大发射功率限值。详细信息请参阅上文的《符合性声明》。 / This MikroTik device meets Maximum WLAN transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen WLAN- Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.
