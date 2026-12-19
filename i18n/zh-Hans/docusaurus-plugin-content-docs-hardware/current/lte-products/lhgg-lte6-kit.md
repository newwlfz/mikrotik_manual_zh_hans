---
title: "LHGG LTE6 kit"
slug: /lhgg-lte6-kit
source: https://manual.mikrotik.com/hardware/lhgg-lte6-kit
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T20:57:25.311Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![LHGG LTE6 kit](/img/9214d5a2d4899217.jpg)

## [LHGG LTE6 kit](https://mikrotik.com/product/lhgg_lte6_kit) (RBLHGGR&R11e-LTE6)

## 安全警告 {#safety-warnings}

- 在处理任何设备之前，请了解电气电路相关的危险，并熟悉防止事故的标准做法。完整规格和手册请参阅 [LHGG LTE6 kit 产品页面](https://mikrotik.com/product/lhgg_lte6_kit)。
- 本产品的最终处置应遵循所有国家法律和法规。
- 在任意墙面上安装接入点的所有安装方式均须获得当地主管部门的认可。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品拟安装在室外的立杆上。开始安装前请仔细阅读安装说明。未使用正确的硬件和配置，或未遵循正确的操作步骤，可能导致人员处于危险境地并对系统造成损坏。
- 仅使用制造商批准的电源和附件，这些可在本产品的原包装中找到。
- 连接系统电源之前，请阅读安装说明。
- 我们无法保证因不当使用设备而不会发生事故或损坏。使用本产品时请小心谨慎，风险自负！
- 设备发生故障时，请断开其电源。最快的方法是拔下电源插座上的电源插头。
- 客户有责任遵守当地国家的法规，包括在合法频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。
- 本设备为 A 类设备。在家庭环境中，本产品可能造成无线电干扰，此时用户可能需要采取适当的措施。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境所规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 130 厘米。

## 快速入门 {#quickstart}

- 打开以太网端口盖板；
- 将 SIM 卡插入卡槽，芯片朝上；
- 用以太网线将设备连接到随附的 PoE 注入器的 data+power 端；
- 将 PoE 注入器的 data 端连接到计算机；
- 将电源适配器连接到 PoE 注入器；
- 在浏览器中打开 http://192.168.188.1；
- 用户名：**admin**，无密码（或者，对于某些型号，请查看贴纸上的用户名和无线密码）；
- 如果移动网络运营商要求，请输入 PIN 码；
- 使用 check for update 选项将设备升级到最新版本。必须有一张已激活且具有可用数据流量的 SIM 卡；
- 设备将重启；
- 再次连接，然后在 **QuickSet** 菜单中设置强密码。

## 外壳组装 {#case-assembly}

- 将两条支腿分别滑入相应一侧，以安装到 LHG 外壳上；两条支腿不同，不能互换（观察产品时，使以太网端口盖板朝向您，标有 R 的支腿位于右侧，标有 L 的支腿位于左侧）。
- 将组装好的 LHG 设备卡入网格中适当的中心位置。
- 使用随附的两颗自攻螺钉固定两条支腿（PH2 十字螺丝刀）。
包装中还包含接地线连接器和 5 度角适配器，以便更方便地向上或向下调节倾斜角度。

## 打开外壳盖板 {#opening-the-case-cover}

可选 - 要访问 miniPCIe 插槽，需要打开设备顶盖。可使用大号一字螺丝刀或小硬币作为开启工具。打开时务必格外小心，因为卡扣开启不当可能会将其折断！
*本设备的安装和配置应由具备资质的人员完成。*
请按以下步骤操作：

![LHG case cover opening in four steps with a screwdriver in the slots](/img/82b7fa2a4a679f2f.webp)

抬起顶盖时的额外注意事项：请勿使用尖锐物体强行撬动。

## miniPCIe 插槽用法 {#minipcie-slot-usage}

该设备配备一个 miniPCIe 插槽，且已预装 LTE6 调制解调器。提供一个 SIM 插槽，与 miniPCIe 调制解调器配合使用。该 SIM 插槽不能单独使用。
更换 miniPCIe 模块应由具备资质的人员完成；处理电气设备时，请遵循安全预防措施：

- 拆箱和接触电子元件时，请使用接地腕带，以避免静电放电（ESD）损坏。
- 按前述说明打开上盖。
![LHG kit 的板载 miniPCIe 区域，带编号 4、5、6 和 8 的箭头](/img/3ce4a8956b2c2a41.webp)
- 天线位于 PCB 下方。
- 找到 PCB 上的 miniPCIe 插槽，并拆下两颗出厂时安装的螺丝。
- 将随附的厚导热垫贴到卡上，然后将卡安装到 miniPCIe 插槽中，使导热垫位于 PCB 与卡之间。
- 插入要安装的卡。
- 使用之前拆下的两颗螺丝将卡固定到位。
- 将灰色 uFL 接头连接到调制解调器的 MAIN 天线接头，将黑色线缆连接到 secondary（或 AUX）接头。
- 将较薄的导热垫贴到卡的顶部。
- 重新装配。
重新装配后，将移动运营商的 SIM 卡滑入 SIM 插槽，芯片朝上，如端口标签所示。该插槽支持 MicroSIM（3FF）。

## 供电 {#powering}

该设备可通过 12-57 V 802.3af/at 电源供电，也可通过无源 PoE 注入器供电（随附一个电源和一个 PoE 注入器）。
最大功耗 6 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将以太网线从设备连接到 PoE 适配器的 PoE+DATA 端口；
- 将以太网线从本地网络 (LAN) 连接到 PoE 适配器；
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 安装 {#mounting}

![LHG dish mounted on a pole with metal rings and numbered arrows, with a close-up of the mounting slot](/img/819eccc51163cf32.webp)

- 将随附的金属安装环滑入天线盘背面的两个插槽中。
- 将设备安装到立杆上，使以太网端口朝下。
- 使用 PH2 螺丝刀拧紧安装环。
- 使用扎带将以太网线缆固定在立杆上，距离设备不超过 1 米,以防线缆从端口被拉出。
- 检查安装角度和位置。
- 可选：如有需要，可在安装设备之前，将随附的 5 度调节适配器插入顶部或底部插槽（即安装环所插入的插槽）。这样在将设备拧紧到垂直立杆上时，会额外形成向上或向下的角度。
- 将 5 度角度适配器插入其中一个插槽，然后重新安装设备。
 在户外安装时，请确保所有线缆开口均朝下。使用 PoE 注入器和适当的接地；本设备在端口盖下方设有专门设计的接地连接器。建议使用屏蔽 Cat5/6 线缆。本设备的 IP 防护等级为 IP54。
*警告！本设备安装和运行时，与人体之间的最小距离应为 120 cm。本设备在住宅环境中运行可能会造成无线电干扰。*

## 配置 {#configuration}

登录后，应在 QuickSet 菜单中选择“Check for updates”按钮，因为将 RouterOS 软件更新到最新版本可确保最佳性能和稳定性。对于无线型号，请确保已选择设备将使用的国家/地区，以符合当地法规。
除本文档所述内容外，RouterOS 还包含许多配置选项。建议从此处开始熟悉这些功能：https://mt.lv/help 如果无法建立 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自 Internet 端口的所有访问均被阻止）。

## 配件 {#accessories}

包装包含以下随设备附带的配件和部件：

- ADAPT1_ EU/US 开关电源 24V，0.8A；
- CLAMP1,2_ 软管卡箍 SUS304（十字型；9 mm；夹持直径范围 25-70 mm），带 EPE 袋；
- POE1_ 千兆 PoE 注入器；
- K-SET_K_ 用于 LHGGR&R11e-LTE6 的套件；
- CASE1_ LHG-LTE-RHLEG-R0；
- CASE2_ LHG-LTE-LHLEG-R0；
- CASE10_ LHG-5G-390mm Dish 3,0x2.5x0,5mm；
- 已组装的 LHGGR 主杆。

## 扩展槽和端口 {#extension-slots-and-ports}

![LHGG LTE6 kit connector area with Gigabit Ethernet and SIM slot labelled](/img/67b78179c3a03815.webp)

- 1 个千兆以太网端口，支持交叉/直通线缆自动纠正（Auto MDI/X）。可使用直通线或交叉线连接其他网络设备。该以太网端口支持通过无源 PoE 注入器提供 9-30 V DC 供电。
- 带 LTE6 调制解调器的 MiniPCIe 插槽。
- SIM 插槽（不可单独使用）。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 在启动期间按住此按钮，直到 LED 开始闪烁，然后松开按钮以重置 RouterOS 配置（共 5 秒）；
- 继续按住 5 秒，LED 变为常亮，此时松开即可启用 CAP 模式。设备将开始查找 CAPsMAN 服务器（共 10 秒）；
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（共 15 秒）；
无论使用上述哪种方式，如果在给设备通电之前按下按钮，系统将加载备份 RouterBOOT 加载程序。这可用于 RouterBOOT 调试和恢复。

## 模式按钮 {#mode-button}

模式按钮的操作可以通过 RouterOS 软件进行配置，以执行任意用户提供的 RouterOS 脚本。你也可以禁用此按钮。模式按钮可在 RouterOS 菜单 `/system routerboard mode-button` 中配置。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉所在地区将设备妥善运输至指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

| Model | Contains FCC ID |
| --- | --- |
| RBLHGGR&R11e-LTE6 | TV7R11ELTE6 |

本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境提供合理保护，防止有害干扰。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备产生、使用并可辐射射频能量，如未按说明书安装和使用，可能对无线电通信造成有害干扰。在居住区使用本设备很可能造成有害干扰，在此情况下，用户需自行承担费用纠正干扰。

FCC 警告：未经合规责任方明确批准的任何变更或改装，都可能导致用户失去操作本设备的权限。

本设备符合 FCC 规则第 15 部分的规定。其运行须满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致意外运行的干扰。

注意：本设备已在外围设备上使用屏蔽电缆进行测试。必须使用屏蔽电缆连接本设备，以确保合规。

## Innovation, Science and Economic Development Canada

| Model | Contains IC |
| --- | --- |
| RBLHGGR&R11e-LTE6 | 7442A-R11ELTE6 |

本设备包含符合加拿大创新、科学和经济发展部免许可 RSS 标准的免许可发射器/接收器。操作须符合以下两个条件：(1) 本设备不得造成干扰。(2) 本设备必须接受任何干扰，包括可能导致设备运行异常的干扰。

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes : 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

本 A 类数字设备符合加拿大 ICES-003。

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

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

Mikrotīkls SIA 特此声明，无线电设备类型 RBLHGGR&R11e-LTE6 符合 Directive 2014/53/EU。欧盟符合性声明全文可在以下网址获取：https://mikrotik.com/products

### GSM / WCDMA / LTE

| Operating Frequency / Maximum output power Betriebsfrequenz / maximale Ausgangsleistung Fréquence de fonctionnement / puissance de sortie maximale Frequenza operativa / massima potenza di uscita Frecuencia de funcionamiento / potencia de salida máxima Рабочая частота / максимальная выходная мощность | E-GSM-900 | 900 MHz / 33dBm |
| --- | --- | --- |
| DCS-1800 | 1800 MHz / 30dBm | |
| WCDMA Band I | 1922.4 MHz / 24dBm ± 2.7 dB | |
| WCDMA Band VIII | 882.4 MHz / 24dBm ± 2.7 dB | |
| LTE Band 1 | 2100 MHz / 23dBm ± 2.7 dB | |
| LTE Band 3 | 1700 MHz / 23dBm ± 2.7 dB | |
| LTE Band 7 | 2600 MHz / 23dBm ± 2.7 dB | |
| LTE Band 8 | 900 MHz / 23dBm ± 2.7 dB | |
| LTE Band 20 | 800 MHz / 23dBm ± 2.7 dB | |
| LTE Band 38 | 2600 MHz / 23dBm ± 2.7 dB | |
| LTE Band 40 | 2300 MHz / 23dBm ± 2.7 dB | |

本 MikroTik 设备符合 ETSI 法规规定的 WLAN 和 LTE 最大发射功率限制。有关详细信息，请参阅上方的符合性声明。 This MikroTik device meets Maximum WLAN and LTE transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen WLAN- und LTE-Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN et LTE conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN e LTE in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN y LTE de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN и LTE в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.

![Read the instructions pictogram](/img/0561b3ba8c95a35c.webp)

本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。
