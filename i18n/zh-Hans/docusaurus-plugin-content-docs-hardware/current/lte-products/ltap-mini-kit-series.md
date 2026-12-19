---
title: "LtAP mini kit-series"
slug: /ltap-mini-kit-series
source: https://manual.mikrotik.com/hardware/ltap-mini-kit-series
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T20:57:25.311Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

:::info[本文涵盖]

- **[LtAP mini LTE kit](https://mikrotik.com/product/ltap_mini_lte_kit_2024)**（RB912R-2nD-LTm&R11e-LTE）
- **LtAP mini LTE kit-US**（RB912R-2nD-LTm&R11e-LTE-US）
- **LtAP mini 4G kit**（RB912R-2nD-LTm&R11e-4G）
:::

LtAP mini LTE kit 是一款配备两个 SIM 卡槽的无线接入点。LtAP mini LTE、4G kit 出厂时已预装卡。

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，请了解电路相关的危险，并熟悉预防事故的标准做法。
- 本产品的最终处置应按照所有国家法律法规执行。
- 将接入点安装到任何墙面的所有安装方法均须获得当地管辖部门的认可。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计用于在室外安装在杆上，但也可安装在室内。开始安装前请仔细阅读安装说明。未使用正确的硬件和配置，或未遵循正确的操作步骤，可能导致人员处于危险境地并损坏系统。
- 仅使用制造商批准的电源和附件，这些均可在本产品的原始包装中找到。
- 在将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 如果设备故障，请断开其电源。最快的方法是拔下电源插座上的电源插头。
- 客户有责任遵守当地国家的法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。

- 该设备未经 UL 的室外使用测试。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 连接 {#connecting}

- 将互联网线缆连接到以太网端口（如果使用 LTE 作为主连接，则此项为可选）；
- 使用 miniPCIe 插槽安装调制解调器（可选）；
- 将 SIM 卡插入 SIM 插槽；
- 连接 GPS 天线（参见“”，可选）；
- 选择供电方案（参见“”）；
- 转到计算机上的网络连接部分，找到名为“*MikroTik-....*”的无线网络，然后连接到该网络；
- 应通过无线网络使用网页浏览器或移动应用程序进行配置。或者，可以使用 WinBox 配置工具 https://mt.lv/winbox。在网页浏览器中打开 http://192.168.88.1；
- 用户名：**admin**，没有密码（对于某些型号，请查看贴纸上的用户名和无线密码）；
- 选择“Check for updates”按钮，将 RouterOS 更新到最新版本。设备需要有效的互联网连接；
- 如需手动更新设备，请访问 mikrotik.com，选择型号，并在“Downloads”栏目中找到所需软件包；
- 将下载的软件包上传到 **WinBox** 的 **Files** 菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保最佳性能、稳定性和安全更新；
- 在 **QuickSet** 菜单中设置以下内容：选择国家/地区，以应用该国家/地区的法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## 安装 {#mounting}

![LtAP mini kit black case with mounting ear and connectors on the side](/img/ef26d7a069bd38f5.jpg)

- 可使用设备侧面提供的螺孔将设备安装到墙上。设备的安装方式应使线缆开口朝下，如图所示。
- 端口由一个小门保护，该门用一颗螺钉固定。请使用 Philips PH2 螺丝刀打开小门以接触端口。
- 小门上为所有可用端口预留了开口，但仅需敲开要使用的开口。本设备可在室内和室外使用。本设备的防护等级为 IP54。
- 设备外壳上设有可钻孔的位置，用于安装外接 LTE 和 GPS 天线。使用钻头钻出适合所用天线线缆的孔。
或者，可以购买 “DINrail Pro” 安装支架，其设计适用于标准 35 mm x 7.5 mm DIN 导轨。https://mikrotik.com/product/dinrail_pro

户外安装时，确保所有线缆开口均朝下。使用 PoE 注入器和正确接地。建议使用 Cat6 线缆。
*警告！本设备的安装和运行应确保设备与人体之间至少保持 20 cm 的距离。在住宅环境中运行本设备可能造成无线电干扰。*
*本设备的安装和配置应由具备资质的人员完成。*

## 供电 {#powering}

- 直接输入电源插孔（外径 5.5 mm、内径 2 mm，母头，中心正极插头）支持 8-30 V DC。
- micro USB 端口支持 5 V 供电。
- 以太网端口支持无源及 802.3af/at Power over Ethernet 8-57 V DC 供电（需补偿线缆损耗，因此建议高于 12 V）。
带附件时最大负载下的功耗可达 9 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 PoE+DATA 端口。
- 将本地网络 (LAN) 的以太网线连接到 PoE 适配器。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 扩展槽和端口 {#extension-slots-and-ports}

![LtAP mini kit connector side with DC jack, USB, Ethernet, Mode and Reset buttons and serial port](/img/8cb2973499cab5a9.webp)

- 内置 2 GHz 无线接入点模块，支持 AP/station/bridge/p2p 模式。板载 PIF 天线已内置。天线增益 1.5 dBi。
- miniPCIe 插槽和两个 SIM 卡槽（未安装调制解调器时无法使用，且不能同时使用），用于 3G/4G/LTE 调制解调器。提供板载天线，但机壳上设有外接天线开孔。
- 内置 GPS 模块——提供 uFL 连接器用于外接天线。要启用，将端口设置为 serial0（这会禁用设备上的 DB9 端口）。支持（GPS、GLONASS、BeiDou、Galileo）。
- 1 个 10/100 以太网端口，支持自动交叉/直通线缆校正（Auto MDI/X）。可使用直通线或交叉线连接其他网络设备。以太网端口接受来自无源 PoE 注入器的 12-57 V DC 供电。
- 1 个 DB9 RS232 串口，用于串口控制台访问。配置为 115200 bit/s、8 个数据位、1 个停止位、无奇偶校验。如果在 serial0 上启用了内置 GPS，则无法使用。
- 1 个 micro USB 2.0 端口，仅用于供电。

## 配置 {#configuration}

RouterOS 除本文档所述内容外，还包含许多配置选项。建议从此处开始了解各种可能性：https://mt.lv/help 如果无法使用 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接设备的 MAC 地址（默认情况下，来自互联网端口的所有访问均被阻止）。
为便于恢复，可以从网络引导设备，请参阅章节 。

## miniPCIe 插槽的使用 {#minipcie-slot-usage}

该设备配备一个 miniPCIe 插槽和出厂预装的 LTE 调制解调器。提供两个 SIM 卡槽，用于与 miniPCIe 调制解调器配合使用。SIM 卡槽不可单独使用。

此时，调制解调器连接有内置天线。更换 miniPCIe 模块应由具备资质的人员进行，处理电气设备时请遵循安全预防措施：- 拆包和操作电气部件时请使用腕部接地手环，以免造成静电放电（ESD）损坏。

- 使用 Philips PH2 十字螺丝刀拧下一颗螺丝，打开前盖。
- 拆下外壳底部的四颗螺丝并取下外壳顶部。将看到连接在其上的天线。
- 找到 PCB 上的 miniPCIe 卡，拆下两颗螺丝。
- 将随附的厚导热垫贴到卡上，然后将卡安装到 miniPCIe 插槽中，使导热垫位于 PCB 与卡之间。
- 使用之前拆下的两颗螺丝将卡固定到位。
- 将灰色 uFL 连接器连接到调制解调器的 MAIN 天线连接器，并将黑色线缆连接到辅助（或 AUX）连接器。
- 要使用外接天线（未随附），请安装天线连接器，并使用 6.5 mm 钻头在设备侧面钻孔。（参见 "" 中的说明 4）。
- 参见下图，了解如何放置橡胶密封圈以获得最佳防水保护。

![Antenna connector with rubber seal and washer fitted through the case wall](/img/57f7ee8c33feb316.webp)

- 将天线连接器连接到已安装的卡和 PCB 上的 GPS 连接器，此外，可使用额外的硅橡胶将连接器固定在卡和 PCB 板上。

![miniPCIe card antenna connectors with cables secured in place](/img/45f214e7c671f1bf.webp)

将较薄的导热垫贴到卡的顶部。

- 重新组装。
将设备重新装入外壳并用之前拆下的螺丝固定后，将移动运营商的 SIM 卡滑入 SIM 卡槽，芯片朝向如端口标签所示。卡槽支持 miniSIM（2FF）。合上 SIM 卡的黑色锁扣，将其固定在卡槽中。

## GPS usage

要使用 GPS，需要连接外置天线。
使用“ACGPSA”，可单独获取。ACGPSA 是一款独立的有源 GPS 天线，工作在 1575.4 MHz 频段。天线尺寸为 46.5 mm x 26.5 mm x 12.5 mm，防护等级为 IP67，内置磁铁和双面胶，因此可轻松固定在各种表面上。它配有一根 5m 长线缆，带 SMA 连接器，可通过 ACSMAUFL 尾纤连接到 LtAP mini（不包含，产品代码 ACSMAUFL）
https://mikrotik.com/product/acgpsa
https://mikrotik.com/product/acsmaufl
要连接 GPS 天线，请参阅“miniPCIe 插槽用法”第 10 步。
**支持 - GPS、GLONASS、BeiDou、Galileo）。**

配置信息：[GPS 基础示例](./docs/mobile-networking/gps/#basic-examples)。

GPS 使用有源天线，仅在断电时连接。

## 按钮和跳线 {#buttons-and-jumpers}

### 复位按钮 {#reset-button}

- 在启动期间按住此按钮，直到 LED 开始闪烁，然后松开按钮以重置 RouterOS 配置（总计 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开即可开启 CAP 模式。设备现在将查找 CAPsMAN 服务器（总计 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（总计 15 秒）。
无论使用上述哪种方式，如果在设备通电前按下按钮，系统将加载备份 RouterBOOT 引导程序。适用于 RouterBOOT 调试和恢复。

### 模式按钮 {#mode-button}

模式按钮的动作可通过 RouterOS 软件进行配置，以执行任何用户提供的 RouterOS 脚本。也可以禁用此按钮。模式按钮可在 RouterOS 菜单 `/system routerboard mode-button` 中配置

## 配件 {#accessories}

包装包含随设备附带的以下配件：

- DC ⎓ 开关电源 24 V，1.2 A，28.8 W，86.8 %，VI，线缆：220 cm RA DC。
- DC ⎓ 插头 RA 5.5x2.1x10.5 转 2*24 AWG 条纹镀锡 8 mm 线缆，长度 0.35 m。
- 带屏蔽以太网线缆/接头的 PoE 注入器（RBPoE）。
- DC ⎓ 24 V 1.2 A 电源适配器。
- K-55 VMS 安装套件。
- 弹性导热垫，25x40x3.5 mm。

## 规格 {#specifications}

有关该产品的更多信息、规格和图片，请访问产品网页：&#123;+&#125;https://mikrotik.com/product/ltap_mini_lte_kit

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

## Federal Communication Commission Interference Statement

| Model | FCCID | Contains FCCID |
| --- | --- | --- |
| RB912R-2nD-LTm&R11e-LTE | TV7RB912R-2NDLTM | |
| RB912R-2nD-LTm&R11e-LTE-US | TV7RB912R-2NDLTM | TV7R11ELTE |
| RB912R-2nD-LTm&R11e-4G | TV7RB912R-2NDLTM | TV7R11E4G |

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备会产生、使用并可能辐射射频能量，如果未按照说明进行安装和使用，可能会对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和打开设备来判断），建议用户尝试通过以下一项或多项措施来纠正干扰：

- 调整接收天线的方向或位置。
- 增大设备与接收器之间的距离。
- 将设备连接到与接收器所接电路不同的插座上。
- 咨询经销商或有经验的无线电/电视技术人员以寻求帮助。
**FCC 警告：** 任何未经合规责任方明确批准的更改或修改，都可能导致用户无权操作本设备。

本设备符合 FCC 规则第 15 部分的规定。其运行须满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致意外运行的干扰。

注意：本设备已在外围设备上使用屏蔽电缆进行测试。必须使用屏蔽电缆连接本设备，以确保合规。

**重要：射频辐射暴露。**

本设备符合 FCC 针对非受控环境规定的辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间应至少保持 20 cm 的距离。

## Innovation, Science and Economic Development Canada

| Model | IC | Contains IC |
| --- | --- | --- |
| RB912R-2nD-LTm&R11e-LTE | TV7RB912R-2NDLTM | None |
| RB912R-2nD-LTm&R11e-LTE-US | 7442A-912R2NDLTM | 7442A-R11ELTE |
| RB912R-2nD-LTm&R11e-4G | 7442A-912R2NDLTM | 7442A-R11E4G |

本设备包含符合加拿大创新、科学和经济发展部免许可 RSS 标准的免许可发射器/接收器。操作须符合以下两个条件：(1) 本设备不得造成干扰。(2) 本设备必须接受任何干扰，包括可能导致设备运行异常的干扰。

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes : 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

本 B 类数字设备符合加拿大 ICES-003 标准。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

**重要：射频辐射暴露。**
本设备符合 IC 为不受控环境规定的辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间的最小距离应为 20 cm。
本设备符合 IC 为不受控环境规定的辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间的最小距离应为 20 cm。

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

Mikrotīkls SIA 特此声明，无线电设备类型 RouterBOARD 符合指令 2014/53/EU 的要求。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products

## WLAN / 2G / 3G / LTE

| Operating Frequency / Maximum output power Betriebsfrequenz / maximale Ausgangsleistung Fréquence de fonctionnement / puissance de sortie maximale Frequenza operativa / massima potenza di uscita Frecuencia de funcionamiento / potencia de salida máxima Рабочая частота / максимальная выходная мощность | WLAN | 2400-2483.5 MHz / 20 dBm |
| --- | --- | --- |
| E-GSM-900 | 900 MHz / 33dB | |
| DCS-1800 | 1800 MHz / 30dB | |
| WCDMA Band I | 1922.4 MHz / 24dB ± 2.7 dB | |
| WCDMA Band VIII | 882.4 MHz / 24dB ± 2.7 dB | |
| LTE Band 1 | 2100 MHz / 23dB ± 2.7 dB | |
| LTE Band 3 | 1700 MHz / 23dB ± 2.7 dB | |
| LTE Band 7 | 2600 MHz / 23dB ± 2.7 dB | |
| LTE Band 8 | 900 MHz / 23dB ± 2.7 dB | |
| LTE Band 20 | 800 MHz / 23dB ± 2.7 dB | |
| LTE Band 38 | 2600 MHz / 23dB ± 2.7 dB | |
| LTE Band 40 | 2300 MHz / 23dB ± 2.7 dB | |

本 MikroTik 设备符合 ETSI 法规规定的 WLAN 和 LTE 最大发射功率限制。有关详细信息，请参阅上方的符合性声明。 This MikroTik device meets Maximum WLAN and LTE transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen WLAN- und LTE-Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN et LTE conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN e LTE in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN y LTE de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN и LTE в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.
