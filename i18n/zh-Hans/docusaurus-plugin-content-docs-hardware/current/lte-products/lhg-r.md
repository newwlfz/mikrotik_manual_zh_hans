---
title: "LHG R"
slug: /lhg-r
source: https://manual.mikrotik.com/hardware/lhg-r
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T20:57:25.311Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

## [LHG R](https://mikrotik.com/product/rblhgr) (RBLHGR)

![LHG R dish antenna with a honeycomb grid and bracket](/img/7c2295886e9fa394.webp)

LHG R 未预装调制解调器，可自行选择解决方案。

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，应了解电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家法律和法规。
- 将接入点安装到任何墙面的所有安装方法均须获得当地管辖部门的认可。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计用于室外立杆安装。开始安装前，请仔细阅读安装说明。未使用正确的硬件和配置，或未遵循正确的操作步骤，可能对人身造成危险并损坏系统。
- 仅使用制造商认可的电源和附件，这些可在本产品的原包装中找到。
- 将系统连接到电源之前，请阅读安装说明。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。

**暴露于射频辐射：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 120 厘米。

## 快速入门 {#quickstart}

- 握住设备的中央立柱，按压用于固定锁扣的卡舌，直到锁扣弹开。
- 将 SIM 卡插入卡槽，芯片朝上。
- 安装所需的调制解调器。
- 将支脚安装到设备底座以组装机壳，请参阅“机壳组装”段落。
- 将设备安装到所需位置，请参阅“安装”段落。
- 将以太网线连接到以太网端口，将以太网线的另一端连接到随附的 PoE 注入器。
- 将 PoE 注入器插入 PC。
- 将随附电源插入 PoE 注入器以启动设备。请参阅“供电”段落。
- 将 LAN 计算机 IP 配置设置为 *自动*（DHCP）。
- 在 Web 浏览器中打开 http://192.168.88.1 以开始配置。
- 用户名：a*dmin*，默认没有密码，将自动登录到 Quick Set 屏幕（对于某些型号，请查看贴纸上的用户名和无线密码）。
- 选择右侧的“Check for updates”按钮并将 RouterOS 软件更新到最新版本，以更新设备，确保最佳性能和稳定性。必须插入有效的 SIM 卡。
- 要手动更新设备，请访问 https://mikrotik.com/download
- 为此设备选择 MIPSBE 软件包，并将其下载到 PC。
- 将下载的软件包上传到 WebFig 的“Files”菜单并重启设备。将 RouterOS 软件更新到最新版本可确保最佳性能、稳定性和安全更新。

## 扩展槽和端口 {#extension-slots-and-ports}

- 1 个 10/100 以太网端口，支持自动纠正交叉/直通线缆（Auto MDI/X）。连接其他网络设备时，直通线或交叉线均可使用。该以太网端口支持从无源 PoE 注入器接受 9-30 V DC 供电。
- MiniPCIe 插槽和 SIM 插槽（不能分开使用），用于配合 3G/4G/LTE 调制解调器使用。

## 供电 {#powering}

该设备可由 12-57 V 的 802.3af/at 电源以及 Passive PoE 注入器供电（随附一个电源和一个 PoE 注入器）。
最大功耗为 6 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 POE 适配器的 POE 端口。
- 将以太网线从 LAN 连接到 POE 适配器的 LAN 端口，注意箭头所示的数据和供电方向。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 打开外壳盖 {#opening-the-case-cover}

要访问 miniPCIe 插槽，需要打开设备顶盖。可使用大号一字螺丝刀或小硬币作为开启工具。打开时务必格外小心，因为卡扣开启不当会导致其断裂！
*本设备的安装和配置应由具备资质的人员完成。*
按以下步骤操作：

![LHG case cover opening in four steps with a screwdriver in the slots](/img/82b7fa2a4a679f2f.webp)

掀起盖子时的额外注意事项：不要用尖锐物体强行撬动。

## miniPCIe 插槽使用 {#minipcie-slot-usage}

该设备配备一个 miniPCIe 插槽，用于 3G/4G/LTE 调制解调器。提供一个 SIM 插槽，与 miniPCIe 调制解调器配合使用。SIM 插槽不单独使用。
此时，内部天线未连接（位于外壳内部）。安装 miniPCIe 模块应由具备资质的人员完成，处理电气设备时请遵守安全预防措施：

- 拆包和处理电气组件时，请使用腕带接地，以避免静电放电（ESD）损坏。
- 按前面的说明打开上盖。
- 天线位于 PCB 下方。
- 在 PCB 上找到 miniPCIe 插槽，并拆下两个出厂时固定的螺丝。
- 将随附的厚导热垫贴到卡上，然后将卡安装到 miniPCIe 插槽中，使导热垫位于 PCB 和卡之间。
![LHG 套件中板上的 miniPCIe 区域，带编号箭头 4、5、6 和 8](/img/3ce4a8956b2c2a41.webp)
- 插入所需的卡。
- 使用先前拆下的两个螺丝将卡固定到位。
- 将黑色 uFL 连接器连接到调制解调器的 MAIN 天线连接器，将灰色线缆连接到 DIV 连接器。
- 在卡顶部贴上较薄的导热垫。
- 按相反顺序重新组装。
重新组装后，将移动运营商的 SIM 卡滑入 SIM 插槽，芯片朝上，如端口标签所示。该插槽支持 MicroSIM (3FF)。

## 组装 {#assembly}

- 将两条支腿分别滑入 LHG 外壳两侧的对应位置以完成固定；两条支腿互不相同，不可互换（面对产品时，使以太网端口盖板朝向自己，标有 R 的支腿位于右侧，标有 L 的支腿位于左侧）。
- 将组装好的 LHG 单元卡入网格的相应中央位置。
- 使用随附的两颗自攻螺钉（十字螺丝刀 PH2）将两条支腿固定到位。
包装中还包含接地线连接器和 5 度角度适配器，便于更轻松地向上或向下调整倾角。

## 安装 {#mounting}

![LHG dish mounted on a pole with metal rings and numbered arrows, with a close-up of the mounting slot](/img/819eccc51163cf32.webp)

- 将随附的金属安装环滑入天线盘背面的两个槽中。
- 将设备安装到立杆上，使 Ethernet 端口朝下。
- 使用 PH2 螺丝刀拧紧金属安装环。
- 使用扎带将 Ethernet 线缆固定到立杆上，距设备小于 1 米，以免线缆从端口被拉出。
- 检查安装角度和位置。
- 可选：如有需要，可在安装设备前，将随附的 5 度调节适配器插入顶部或底部装有安装环的槽中。将设备紧固到垂直立杆上时，这会形成额外的向上或向下角度。
- 将 5 度角度适配器插入其中一个槽，然后重新安装设备。
在户外安装时，确保所有线缆开口朝下。使用 PoE 供电器并正确接地；该设备在端口盖下方配有专门设计的接地连接器。建议使用屏蔽 Cat5/6 线缆。该设备的 IP 防护等级为 IP54。

## 配置 {#configuration}

登录后，应在 QuickSet 菜单中选择“Check for updates”按钮，因为将 RouterOS 软件更新到最新版本可确保获得最佳性能和稳定性。对于无线型号，请确保已选择设备将使用的国家/地区，以符合当地法规。
除本文档所述内容外，RouterOS 还包含许多配置选项。建议从这里开始熟悉这些功能：https://mt.lv/help 如果无法建立 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自 Internet 端口的所有访问均被阻止）。
为便于恢复，可以从网络启动设备，请参阅相关章节。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 当绿色 LED 开始闪烁时松开按钮，将 RouterOS 配置重置为默认值。
- 当 LED 变为绿色常亮时松开按钮，清除所有配置并恢复默认设置。
- 当 LED 熄灭（约 20 秒）后松开按钮，使设备查找 Netinstall 服务器（通过网络重新安装 RouterOS 时需要）。
无论采用上述哪种选项，只要在设备通电前按下按钮，系统就会加载备份 RouterBOOT 加载程序。适用于 RouterBOOT 调试和恢复。
设备在以太网端口盖板后设有接地连接，应将其连接至使用设备的塔架或建筑物的接地装置。这可大幅降低 ESD 和雷击损坏的风险。

## 模式按钮 {#mode-button}

模式按钮的操作可以通过 RouterOS 软件进行配置，以执行任意用户提供的 RouterOS 脚本。你也可以禁用此按钮。模式按钮可在 RouterOS 菜单 `/system routerboard mode-button` 中配置。

## 规格 {#specifications}

有关此产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/rblhgr

## 配件 {#accessories}

![LHG kit accessories: 24 V 0.38 A power adapter, PoE injector, two metal rings and K-LHG kit](/img/a62040f544ef34ab.webp)

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## MikroTik 移动应用 {#mikrotik-mobile-app}

![MikroTik mobile app icon](/img/8d294e5cd375c591.webp)

![Download on the App Store](/img/25f50553ffd86eaf.webp)

![Get it on Google Play](/img/b0984aa3ad3c6d58.webp)

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉所在地区将设备妥善运输至指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境提供合理保护，防止有害干扰。

本设备会产生、使用并可能辐射射频能量，如果未按照使用说明书安装和使用，可能对无线电通信造成有害干扰。在居民区使用本设备很可能造成有害干扰，此时用户须自行承担费用来纠正该干扰。

**FCC 警告：** 任何未经合规责任方明确批准的变更或修改，均可能导致用户无权操作本设备。
本设备符合 FCC 规则 Part 15 的规定。操作须满足以下两个条件：（1）本设备不得造成有害干扰；（2）本设备必须接受任何接收到的干扰，包括可能导致非预期操作的干扰。本设备及其天线不得与其他任何天线或发射器共址或联合运行。
注意：本设备已在外围设备上使用屏蔽电缆进行测试。必须使用屏蔽电缆连接本设备，以确保合规。

## Innovation, Science and Economic Development Canada

本设备包含免许可发射器/接收器，符合加拿大创新、科学和经济发展部（Innovation, Science and Economic Development Canada）制定的免许可 RSS 标准。运行须满足以下两个条件：

- 本设备不得产生干扰；
- 本设备必须接受任何干扰，包括可能导致设备异常运行的干扰。
本设备中包含的免许可发射器/接收器符合加拿大创新、科学和经济发展部针对免许可无线电设备适用的 CNR。其运行须满足以下两个条件：

- 该设备不得产生干扰；
- 该设备必须接受所受到的任何无线电干扰，即使该干扰……
本 A 类数字设备符合加拿大 ICES-003 的规定。

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

**重要：射频辐射暴露。**
本设备符合针对非受控环境规定的 IC 辐射暴露限值。本设备安装和操作时，辐射体与身体任何部位之间的最小距离应为 120 cm。
本设备符合针对非受控环境规定的 IC 辐射暴露限值。本设备安装和使用时，辐射体与身体任何部位之间的最小距离应为 120 cm。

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

Mikrotīkls SIA 特此声明，无线电设备类型 RBLHGR 符合指令 2014/53/EU。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products

### WCDMA / LTE / 5G

| Operating Frequency / Maximum output power Betriebsfrequenz / maximale Ausgangsleistung Fréquence de fonctionnement / puissance de sortie maximale Frequenza operativa / massima potenza di uscita Frecuencia de funcionamiento / potencia de salida máxima Рабочая частота / максимальная выходная мощность | E-GSM-900 | 900 MHz / 33 dBm |
| --- | --- | --- |
| DCS-1800 | 1800 MHz / 30 dBm | |
| WCDMA Band I | 1922.4 MHz / 24 dBm ± 2.7 dB | |
| WCDMA Band VIII | 882.4 MHz / 24 dBm ± 2.7 dB | |
| LTE Band 1 | 2100 MHz / 23dBm ± 2.7 dB | |
| LTE Band 3 | 1800 MHz / 23dBm ± 2.7 dB | |
| LTE Band 7 | 2600 MHz / 23dBm ± 2.7 dB | |
| LTE Band 8 | 900 MHz / 23dBm ± 2.7 dB | |
| LTE Band 20 | 800 MHz / 23dBm ± 2.7 dB | |
| LTE Band 38 | 2600 MHz / 23dBm ± 2.7 dB | |
| LTE Band 40 | 2300 MHz / 23dBm ± 2.7 dB | |

本 MikroTik 设备符合 ETSI 法规规定的 WLAN 和 LTE 最大发射功率限制。有关详细信息，请参阅上方的符合性声明。 This MikroTik device meets Maximum WLAN and LTE transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen WLAN- und LTE-Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN et LTE conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN e LTE in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN y LTE de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN и LTE в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.
