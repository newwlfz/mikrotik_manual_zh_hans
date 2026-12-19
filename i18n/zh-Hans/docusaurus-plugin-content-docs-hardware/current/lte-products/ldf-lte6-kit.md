---
title: "LDF LTE6 kit"
slug: /ldf-lte6-kit
source: https://manual.mikrotik.com/hardware/ldf-lte6-kit
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T20:57:25.311Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

## [LDF LTE6 kit](https://mikrotik.com/product/ldf_lte6_kit) (RBLDFR&R11e-LTE6)

![LDF LTE6 kit white dish feed unit with the MikroTik logo](/img/9e37859fd85e768a.webp)

LDF（Lite dish feed）是一种室外 LTE 系统，设计用于安装在偏馈天线上。设备自带调制解调器，开箱即用。完整规格和宣传册请参阅 [LDF LTE6 kit 产品页面](https://mikrotik.com/product/ldf_lte6_kit)。

## 安全警告 {#safety-warnings}

- 在处理任何设备之前，请了解电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家法律法规。
- 在任意墙面上安装接入点的所有安装方式均须获得当地主管部门的批准。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计为在户外立杆上安装。开始安装前，请仔细阅读安装说明。未使用正确的硬件和配置，或未遵循正确的操作步骤，可能导致人员危险和系统损坏。
- 仅使用制造商批准的电源和配件，可在本产品的原包装中找到这些物品。
- 将系统连接到电源之前，请阅读安装说明。
- 对于因不当使用设备而导致的任何事故或损坏，我们无法保证不会发生。请谨慎使用本产品，风险自负！
- 如果设备发生故障，请断开其电源。最快的方法是将电源插头从电源插座中拔出。

客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员进行安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

- 打开以太网端口盖板；
- 将 SIM 卡插入卡槽，芯片朝上；
- 使用以太网线将设备连接到随附的 PoE 供电器，并接入 data+power 端；
- 将 PoE 供电器的 data 端连接到计算机；
- 将电源适配器连接到 PoE 供电器；
- 在网页浏览器中打开 http://192.168.88.1；
- 用户名：**admin**，无密码（某些型号的用户名和无线密码请查看标签）；
- 使用 check for update 选项将设备升级到最新版本。必须持有已激活且数据可用的 SIM 卡；
- 设备将重新启动；
- 再次连接，并在 **QuickSet** 菜单中设置所在国家，以应用国家法规设置；
- 保护设备并设置强密码。

## 供电 {#powering}

设备支持 PoE 802.3af/at 12-57 V DC ⎓。包装内附带 PoE 供电器。
最大功耗 6 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 PoE+DATA 端口。
- 将本地网络 (LAN) 的以太网线连接到 PoE 适配器。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 组装与安装 {#assembly-and-mounting}

该设备兼容标准偏置天线。按图示组装以太网线缆和护盖：

- 橡胶密封圈侧面已切开，以便套在以太网线缆上。组装时它需要位于 Housing nut 内，压紧螺母会将其压紧在以太网线缆上。

![LDF LTE6 kit Ethernet cable parts: connector, rubber seal, housing nut, compression nut](/img/51f7d72bc1477a77.webp)

![LDF LTE6 kit unit attached to the dish mount, clamp shown before and after fitting](/img/01ee54020effb25c.webp)

- 将设备安装到天线上，LDF 安装直径为 40 mm。请确保安装时箭头朝上。
![LDF LTE6 kit 已插入以太网线缆且 housing nut 已拧紧](/img/795edcfad2cc778d.webp)
- 插入以太网线缆，顺时针旋拧护盖将其拧紧。
该设备设计用于室外，安装在天线上，以太网线缆连接至设备背面。
务必将 LDF 设备以正确位置安装到偏置支架上——设备朝上对准天线。
天线将作为反射器放大信号。组装后的最终位置应放置在立杆上并安装固定。有关立杆安装说明，请参阅天线的安装说明。
确保线缆入口朝下。
该设备的 IPX 防护等级为 IP54。

警告！本设备的安装和运行应与人体保持至少 20 cm 的距离。在住宅环境中运行本设备可能造成无线电干扰。

*本设备的安装和配置应由具备资质的人员完成。*

## Sim 卡槽的使用 {#sim-slot-usage}

![LDF LTE6 kit underside with the cover open, showing the SIM slot, Mode and Reset, and arrows facing up](/img/135e991cc189ac69.webp)

Sim 卡槽位于盖板下方，请按图中所示插入 micro-SIM 卡。芯片朝上！

## 扩展槽和端口 {#extension-slots-and-ports}

- 一个以太网端口，支持自动纠正交叉/直通网线（Auto MDI/X），因此可使用直通或交叉网线连接其他网络设备。
- 带集成调制解调器的 MiniPCIe 插槽。
- Mode 按钮。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 启动期间按住此按钮，直到 LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开即可开启 CAP 模式。设备随后将查找 CAPsMAN 服务器（共 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（共 15 秒）。
无论使用上述哪种方式，如果在给设备通电之前按下按钮，系统将加载备份 RouterBOOT 加载器。适用于 RouterBOOT 调试和恢复。

## 随附部件 {#included-parts}

![LDF LTE6 kit included parts: power adapter and PoE injector](/img/a5c4f3acae885ab5.webp)

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废物处置场。请熟悉将设备正确运输至所在地区指定处置场的程序。

## Federal Communication Commission Interference Statement

| Model | Contains FCCID |
| --- | --- |
| RBLDFR&R11e-LTE6 | TV7R11ELTE6 |

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备会产生、使用并可能辐射射频能量，如果未按说明安装和使用，可能对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭再打开设备来确定），建议用户尝试采取以下措施之一来消除干扰：

- 重新调整接收天线的方向或位置。
- 增大设备与接收器之间的间隔。
- 将设备连接到与接收器所连接电路不同的插座上。
- 咨询经销商或有经验的无线电/电视技术人员以获取帮助。
**FCC 注意：** 未经合规责任方明确批准的任何更改或修改，都可能导致用户丧失操作本设备的权限。
本设备符合 FCC 规则第 15 部分的规定。操作须满足以下两个条件：（1）本设备不得产生有害干扰，且（2）本设备必须接受收到的任何干扰，包括可能导致意外操作的干扰。本设备及其天线不得与任何其他天线或发射机放置在同一位置或联合运行。
**重要：射频辐射暴露。**
本设备符合 FCC 针对非受控环境规定的射频辐射暴露限值。本设备安装和运行时，辐射体与您身体任何部位之间应保持至少 20 cm 的距离。
*使用 CBRS 频段时，最终主机设备的 CBSD 类别将取决于所使用的功率设置和天线增益。*

## Innovation, Science and Economic Development Canada

| Model | Contains IC |
| --- | --- |
| RBLDFR&R11e-LTE6 | 7442A-R11ELTE6 |

本设备包含符合加拿大创新、科学和经济发展部免许可 RSS 的免许可发射机/接收机。操作须满足以下两个条件：

- 本设备不得产生干扰；
- 本设备必须接受任何干扰，包括可能导致设备异常运行的干扰。
本设备中包含的免许可发射器/接收器符合加拿大创新、科学和经济发展部针对免许可无线电设备适用的 CNR。其运行须满足以下两个条件：

- 本设备不得产生干扰；
- 本设备必须接受任何无线电干扰，即使该干扰可能导致设备异常运行。
本 B 类数字设备符合加拿大 ICES-003 标准。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

**重要：射频辐射暴露。**
本设备符合 IC 为不受控环境规定的辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间的最小距离应为 20 cm。
本设备符合 IC 为不受控环境规定的辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间的最小距离应为 20 cm。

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

## 乌克兰国家通信与信息化监管委员会{#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

制造商：MikroTikls SIA，Brivibas gatve 214i，里加，拉脱维亚，LV1039。

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Mikrotīkls SIA 特此声明，无线电设备类型 RBLDFR&R11e-LTE6 符合指令 2014/53/EU。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products

| Operating Frequency / Maximum output power Betriebsfrequenz / maximale Ausgangsleistung Fréquence de fonctionnement / puissance de sortie maximale Frequenza operativa / massima potenza di uscita Frecuencia de funcionamiento / potencia de salida máxima Рабочая частота / максимальная выходная мощность | E-GSM-900 | 900 MHz / 33 dBm |
| --- | --- | --- |
| DCS-1800 | 1800 MHz / 30 dBm | |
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

客户有责任遵守当地国家的法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装！
