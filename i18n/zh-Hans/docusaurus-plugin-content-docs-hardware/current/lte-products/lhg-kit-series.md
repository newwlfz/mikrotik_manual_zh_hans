---
title: "LHG kit-series"
slug: /lhg-kit-series
source: https://manual.mikrotik.com/hardware/lhg-kit-series
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T20:57:25.311Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![LHG kit-series](/img/7c2295886e9fa394.webp)

:::info[本文涵盖]

- **LHG LTE6 kit** (RBLHGR&R11e-LTE6)
- **LHG LTE kit** (RBLHGR&R11e-LTE)
- **LHG LTE kit-US** (RBLHGR&R11e-LTE-US)
:::

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，请了解电气电路的相关危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应按照所有国家法律法规进行。
- 在任何墙面上安装接入点的所有安装方式，均须获得当地管辖机构的认可。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计用于安装在户外的立杆上。开始安装前，请仔细阅读安装说明。未使用正确的硬件和配置，或未遵循正确的操作步骤，可能对人员造成危险并损坏系统。
- 仅使用制造商认可的电源和附件，这些物品可在本产品的原包装中找到。
- 将系统连接到电源之前，请阅读安装说明。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家的法规，包括在合法频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。
- 本设备为 A 类设备。在家庭环境中，本产品可能产生无线电干扰，此时用户可能需要采取适当措施。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。安装和操作本 MikroTik 设备时，与您的身体、职业用户或公众的距离不得小于 130 厘米。

## 快速入门 {#quickstart}

默认配置 CPE RouterMode：

- *WAN 端口受防火墙保护，并启用 DHCP Client。
- LAN 配置：
- 在 ether1（LAN 端口）上设置 IP 地址 192.168.188.1/24；
- 启用 DHCP Server；
- DNS：已启用；
- WAN（网关）配置：
- 网关：lte1；
- ip4 防火墙：已启用；
- NAT：已启用。
- 按住设备的中心柱，对固定锁扣的凸片施加力，直到锁扣弹开。
- 将 SIM 卡插入插槽，芯片朝上。
- 将支脚安装到设备底部以组装外壳，请参阅 (link) 段落。
- 将设备安装到所需位置，请参阅 (link) 段落。
- 将 LAN 计算机的 IP 配置设置为 *automatic*（DHCP）。
- 在 Web 浏览器中打开 http://192.168.188.1 以开始配置。
- 用户名：a*dmin*，默认没有密码，将自动登录到 Quick Set 屏幕（或者，对于某些型号，请查看贴纸上的用户和无线密码）。
- 选择右侧的“Check for updates”按钮更新设备，并将 RouterOS 软件更新到最新版本，以确保最佳性能和稳定性。必须插入有效的 SIM 卡。
- 要手动更新设备，请访问 https://mikrotik.com/download
- 为该设备选择 MIPSBE 软件包，并将其下载到 PC。
- 将下载的软件包上传到 WebFig 的“Files”菜单，然后重启设备。
- 将 RouterOS 软件更新到最新版本可确保最佳性能、稳定性和安全更新。
- 在右侧底部的“Password”字段中设置路由器密码，并在“Confirm Password”字段中重复输入，下次将使用该密码登录。
- 选择“Apply Configuration”保存更改。
所有 7.1.4 之前的 ROS 版本默认 IP 均设置为 192.168.88.1，升级到 7.1.4 后，默认 IP 设置为 192.168.188.1。

## 外壳组装 {#case-assembly}

- 将两个支脚滑入 LHG 外壳的相应侧面以将其安装，支脚不同且不可互换（从正面观察产品时，使以太网端口盖朝向自己，标记为 R 的支脚用于右侧，标记为 L 的支脚用于左侧）。
- 将组装好的 LHG 设备卡入网格相应的中央位置。
- 使用随附的两颗自攻螺钉固定两个支脚（十字螺丝刀 PH2）。
包装中还包含接地线连接器和 5 度角度适配器，便于向上或向下倾斜调整。请参阅相关段落。

## 打开机壳盖 {#opening-the-case-cover}

可选：如需访问 miniPCIe 插槽，需要打开设备顶盖。可使用大号一字螺丝刀或一枚小硬币作为开盖工具。开盖时务必格外小心，因为错误地打开卡扣可能导致其断裂！
*本设备的安装和配置应由具备资质的人员完成。*
执行以下步骤：

![LHG case cover opening in four steps with a screwdriver in the slots](/img/82b7fa2a4a679f2f.webp)

抬起盖子时需额外注意，切勿使用尖锐物体强行撬动。

## miniPCIe 插槽用法 {#minipcie-slot-usage}

设备配备一个 miniPCIe 插槽，并根据具体型号已安装调制解调器。提供一个 SIM 插槽，用于配合 miniPCIe 调制解调器使用。该 SIM 插槽不单独使用。
更换 miniPCIe 模块应由具备资质的人员执行，处理电气设备时请遵循安全预防措施：

- 拆包和操作电气组件时，请使用腕部接地带，以避免静电放电（ESD）损坏；
- 按前述说明打开上盖；
- 天线位于 PCB 下方；
- 找到 PCB 上的 miniPCIe 插槽，并拆下出厂时安装的两颗螺丝；
![LHG kit 主板上带编号箭头 4、5、6 和 8 的 miniPCIe 区域](/img/3ce4a8956b2c2a41.webp)
- 将随附的厚导热垫贴到卡上，然后将卡安装到 miniPCIe 插槽中，使导热垫位于 PCB 和卡之间；
- 插入所需的卡；
- 使用之前拆下的两颗螺丝将卡固定到位；
- 将灰色 uFL 连接器连接到调制解调器的 MAIN 天线接口，将黑色线缆连接到次级（或 AUX）接口；
- 将较薄的导热垫贴到卡的顶部；
- 重新组装。
重新组装后，将移动运营商的 SIM 卡滑入 SIM 插槽，芯片朝上，如端口标签所示。该插槽支持 MicroSIM（3FF）。

## 供电 {#powering}

设备可由 12-57 V 的 802.3af/at 电源和 Passive PoE 注入器供电（随附一个电源和一个 PoE 注入器）。
最大功耗 6 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将以太网线从设备连接到 PoE 适配器的 PoE+DATA 端口；
- 将以太网线从本地网络 (LAN) 连接到 PoE 适配器；
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 安装 {#mounting}

![LHG dish mounted on a pole with metal rings and numbered arrows, with a close-up of the mounting slot](/img/819eccc51163cf32.webp)

- 将随附的金属安装环滑入天线盘背面的两个槽中。
- 将设备安装到立杆上，使以太网端口朝下。
- 使用 PH2 螺丝刀拧紧金属环。
- 使用扎带将以太网线缆固定在立杆上，距设备不超过 1 米，以免线缆从端口被拉出。
- 检查安装角度和位置。
- 可选：如有需要，可在安装设备之前，将随附的 5 度调节适配器插入顶部或底部安装环所在的槽中。这样，当设备拧紧固定在垂直立杆上时，会产生额外的向上或向下角度。
- 将 5 度角度适配器插入其中一个槽，然后重新安装设备。
 在室外安装时，确保所有线缆开口朝下。使用 PoE 注入器并正确接地，该设备在端口盖下方配有专门设计的接地连接器。建议使用屏蔽 Cat5/6 线缆。该设备的 IP 等级为 IP54。
*警告！本设备安装和运行时，设备与人体之间应保持至少 120 cm 的距离。在居住环境中运行本设备可能会产生无线电干扰。*

## 配置 {#configuration}

登录后，应在 QuickSet 菜单中选择“Check for updates”按钮，因为将 RouterOS 软件更新到最新版本可确保获得最佳性能和稳定性。对于无线型号，请确保已选择设备使用所在的国家/地区，以符合当地法规。
除本文档所述内容外，RouterOS 还包含许多配置选项。建议从此处开始熟悉各种功能：https://mt.lv/help 如果无法建立 IP 连接，可以使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自 Internet 端口的所有访问均被阻止）。
为便于恢复，可以将设备引导进入重新安装模式，请参阅相关章节 。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

![LHG kit accessories: 24 V 0.38 A power adapter, PoE injector, two metal rings and K-LHG kit](/img/a62040f544ef34ab.webp)

## 扩展槽和端口 {#extension-slots-and-ports}

- 1 个 10/100 以太网端口，支持自动纠正交叉线/直通线（Auto MDI/X）。连接其他网络设备时，可使用直通线或交叉线。该以太网端口可从无源 PoE 注入器接受 9-30 V DC 供电。
- MiniPCIe 插槽和 SIM 插槽（不能单独使用），用于配合 3G/4G/LTE 调制解调器使用。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 在启动期间按住该按钮，直到 LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置（共 5 秒）；
- 继续按住 5 秒，LED 变为常亮，此时松开按钮即可启用 CAP 模式。设备随即开始查找 CAPsMAN 服务器（共 10 秒）；
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开按钮，使 RouterBOARD 查找 Netinstall 服务器（共 15 秒）；
无论使用上述哪种方式，只要在设备通电之前按住该按钮，系统就会加载备份 RouterBOOT 加载程序。这对于 RouterBOOT 调试和恢复很有用。

## 模式按钮 {#mode-button}

可以在 RouterOS 软件中配置模式按钮的操作，以执行任意用户提供的 RouterOS 脚本。也可以禁用此按钮。模式按钮可在 RouterOS 菜单 `/system routerboard mode-button` 中进行配置。

## 规格 {#specifications}

如需了解有关本产品的更多信息、规格、图片、下载和测试结果，请访问网页：https://mikrotik.com/product/lhg_lte6_kit

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废物处置场。请熟悉将设备正确运输至所在地区指定处置场的程序。

## Federal Communication Commission Interference Statement

| Model | Contains FCCID |
| --- | --- |
| RBLHGR&R11e-LTE6 | TV7R11ELTE6 |
| RBLHGR&R11e-LTE-US | TV7R11ELTE |

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境提供合理保护，防止有害干扰。

本设备会产生、使用并可能辐射射频能量，如果未按照使用说明书安装和使用，可能对无线电通信造成有害干扰。在居民区使用本设备很可能造成有害干扰，此时用户须自行承担费用来纠正该干扰。

**FCC 注意事项：** 未经负责合规的一方明确批准的任何更改或修改，均可能使用户操作本设备的授权失效。
本设备符合 FCC 规则第 15 部分的规定。操作须满足以下两个条件：(1) 本设备不得产生有害干扰；(2) 本设备必须接受收到的任何干扰，包括可能导致意外操作的干扰。本设备及其天线不得与任何其他天线或发射器共址或联合操作。
**重要提示：射频辐射暴露。**
本设备符合 FCC 针对非受控环境规定的射频辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间应保持至少 130 cm 的距离。
使用 CBRS 频段时，最终主机设备的 CBSD Category 取决于所用的功率设置和天线增益。

## 加拿大创新、科学和经济发展部 {#innovation-science-and-economic-development-canada}

| Model | Contains FCCID |
| --- | --- |
| RBLHGR&R11e-LTE6 | 7442A-R11ELTE6 |
| RBLHGR&R11e-LTE-US | 7442A-R11ELTE |

本设备包含免许可发射器/接收器，符合加拿大创新、科学和经济发展部（Innovation, Science and Economic Development Canada）制定的免许可 RSS 标准。运行须满足以下两个条件：

- 本设备不得产生干扰；
- 本设备必须接受任何干扰，包括可能导致设备异常运行的干扰。
本设备中包含的免许可发射器/接收器符合加拿大创新、科学和经济发展部针对免许可无线电设备适用的 CNR。其运行须满足以下两个条件：

- 本设备不得产生干扰；
- 本设备必须接受任何无线电干扰，即使该干扰可能导致设备异常运行。
本 B 类数字设备符合加拿大 ICES-003 标准。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

**重要：射频辐射暴露。**
本设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间的最小距离应为 130 cm。
本设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间的最小距离应为 130 cm。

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

Mikrotīkls SIA 特此声明，无线电设备类型 RouterBOARD 符合指令 2014/53/EU。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/product/lhg_lte_kit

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
