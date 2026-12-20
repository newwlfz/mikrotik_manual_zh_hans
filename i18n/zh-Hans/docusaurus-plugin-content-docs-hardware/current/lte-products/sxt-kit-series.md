---
title: "SXT kit-series"
slug: /sxt-kit-series
source: https://manual.mikrotik.com/hardware/sxt-kit-series
captured_at: '2026-12-20T08:59:41.843Z'
translated_at: "2026-12-20T09:26:00.403Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

![SXT kit-series](/img/7b4d436fcd14582c.webp)

:::info[本文涵盖]

- **SXT 4G kit**
- **SXT LTE6 kit**
- **SXT LTE kit-US**
- **SXT LTE kit**
- **SXT LTE6 kit** (2023)
:::

SXT kit 为完整套装，内含与内置天线相连的内置调制解调器。它配备两个 10/100 以太网接口，支持 MDI-X 自动识别。另提供两个 micro SIM 卡槽，可在不同蜂窝运营商之间切换。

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

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。安装和操作本 MikroTik 设备时，与人体、职业用户或公众的距离不得小于 45 厘米。

## 首次使用 {#first-use}

- 打开底部盖板。
- IMEI 号码可在机壳和包装标签上找到。
- 将 SIM 卡插入 micro-SIM 插槽（默认使用 SIM A 插槽）。如果使用其他插槽，可在 RouterOS 中通过 CLI 命令更改配置：/system routerboard modem set sim-slot=down。更改 SIM 插槽后，LTE 调制解调器将重启。完全初始化可能需要一些时间（取决于调制解调器和板卡，约 30 秒），因此请务必测试调制解调器。有关配置详情，请参阅 [双 SIM 应用](./docs/mobile-networking/dual-sim-application/)。
- 将设备连接到电源（参见“”）。
- 使用 Web 浏览器通过 **WebFig** 或 **WinBox** 工具配置设备，工具地址为 https://mt.lv/winbox。打开 http://192.168.188.1 即可访问 **WebFig**；对于 **WinBox**，请下载工具，转到 **Neighbors** 选项卡，并选择 MAC 地址。用户名为“**admin**”，无密码（或对于某些型号，请查看贴纸上的用户密码和无线密码）；
- 选择“Check for updates”按钮并将 RouterOS 更新到最新版本。必须插入有效的 SIM 卡并保持互联网连接正常；
- 如需手动更新设备，请访问 mikrotik.com，选择型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保最佳性能、稳定性和安全更新；
- 设置路由器密码。
所有 7.1.4 之前的 ROS 版本默认 IP 均设置为 192.168.88.1；升级到 7.1.4 后，默认 IP 设置为 192.168.188.1。

## 安装 {#mounting}

SXT 设计用于安装在杆上，包装内含安装支架和钢制卡箍。

- 使卡扣朝前，将安装支架滑入机壳底部的导轨，直到卡扣卡入到位。
- 将卡箍穿过支架上的开口。
- 将设备安装到杆上，使以太网端口朝下。
![SXT kit-series 设备背面，带有编号 1 至 3 的箭头，指向支架、支架开口和螺丝孔](/img/cb77d7c81af721ab.webp)
- 对齐完成后，使用 PH2 螺丝刀拧紧卡环。
- 使用扎带将以太网线缆固定在杆上，固定点距设备不超过 1 米，以避免线缆从端口被拉出。
- 检查安装角度和位置。
同时使用两个以太网端口时，确保在塑料盖上切出更宽的线缆开口。可以使用钳子撕掉保护线缆开口的塑料片。关闭塑料盖时，确保用力按压，直到其“咔哒”一声卡入到位。
*本设备的安装和配置应由具备资质的人员完成。*

壁挂安装时，确保线缆入口朝下。
本设备的 IPX 防护等级为 IP54。应使用 Cat6 屏蔽线缆。
警告！本设备安装和运行时，设备与人体之间应保持至少 20 cm 的距离。

## 接地 {#grounding}

 安装基础设施（塔和桅杆）以及路由器本身必须正确接地。设备在机箱门后设有接地线固定螺丝。将接地线连接到接地螺丝，然后将接地线的另一端连接到已接地的桅杆。这样可以大幅降低 ESD 和雷击损坏的风险。

## 供电 {#powering}

设备可通过以太网端口供电：

- 12 - 57 V DC ⎓ 被动式 PoE 和 802.3af/at PoE 接入 ETH1 端口。
最大负载下功耗可达 5 W，连接附件时可达 22 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 使用以太网线缆将设备连接到 PoE 适配器的 PoE 输出（PoE+DATA 或 Data+Power）端口。
- 将 PoE 适配器的 RJ45 连接器插入本地路由器、交换机或计算机的以太网端口。
- 将 PSU 的 DC 插头插入 PoE 适配器，然后将 PSU 连接到交流电源。

## 配置 {#configuration}

登录后，请在 QuickSet 菜单中单击“检查更新”按钮，因为将 RouterOS 软件更新到最新版本可确保最佳性能和稳定性。对于无线型号，请确保已选择设备将使用的国家，以符合当地法规。
除本文档所述内容外，RouterOS 还包含许多配置选项。建议从这里开始熟悉各项功能：https://mt.lv/help 如果无法建立 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，Internet 端口的所有访问均被阻止）。
如需恢复，可启动设备进行重新安装，请参阅相关章节。

默认配置为 CPE RouterMode：

*LTE 接口连接到提供商网络（WAN 端口）；

*WAN 端口受防火墙保护，并已启用 DHCP Client。

LAN Configuration:

IP Address 192.168.88.1/24 设置于网桥（LAN 端口）上

所有 7.1.4 之前的 ROS 版本默认 IP 都设置为 192.168.88.1，升级至 7.1.4 后，默认 IP 设置为 192.168.188.1。

DHCP Server 已启用；

DNS: enabled.

WAN（网关）配置：

gateway: lte1;

ip4 firewall：已启用；

NAT: enabled.

## 扩展槽和端口 {#extension-slots-and-ports}

- 两个以太网端口支持自动交叉/直通线缆校正（Auto MDI/X），因此可以使用直通线缆或交叉线缆连接其他网络设备。
- ETH2 端口可通过被动 PoE（最高 57 V）为另一台 RouterBOARD 设备供电。使用低于 30 V 的电压为本设备供电时，最大输出电流为 600 mA；使用高于 30 V 的电压时，最大输出电流为 400 mA。
- MiniPSIe 插槽。
- 两个 micro SIM 插槽。
- 集成 LTE 模块，支持的频段取决于所在地区（请查阅宣传册）。

## SIM 卡槽使用 {#sim-slot-usage}

![Three SIM cards: small card in an adapter, micro SIM with a check mark, large card with a cross](/img/a0db691ac4861274.webp)

SIM 卡槽专为 Micro SIM 卡设计。
Nano SIM 卡厚度不同，不建议配合转接器使用。

## Reset 按钮 {#reset-button}

reset 按钮有三种功能：

- 在启动期间按住此按钮，直到 LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置（共 5 秒）；
- 继续按住 5 秒，LED 变为常亮，此时松开以开启 CAP 模式。设备将开始查找 CAPsMAN 服务器（共 10 秒）；
- 或继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（共 15 秒）；
无论采用上述哪种方式，如果在设备通电前按下按钮，系统将加载备份 RouterBOOT 加载器。适用于 RouterBOOT 调试和恢复。

## 模式按钮 {#mode-button}

可通过 RouterOS 软件配置 Mode 按钮的操作，以执行用户提供的任意 RouterOS 脚本。也可禁用该按钮。Mode 按钮可在 RouterOS 菜单 /system routerboard mode-button 中配置

## 配件 {#accessories}

包装中包含设备随附的以下配件：

- ADAPT1_EU/US 开关电源 24 V、0.8 A、19.2 W、85.3%、VI，线缆：150 cm Hor CMC；
- CLAMP1_Hose 软管卡箍 SUS304（Philips 型；夹紧直径范围 35-70 mm）；
- POE1_POE 注入器，带屏蔽连接器；
- BRAC1_SXT5D 安装支架；

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

**要排查任何问题，请访问所提供的页面，并进入专门的故障排查部分，以获取详细的指导和解决方案：故障排查文章**

## Federal Communication Commission Interference Statement

| Model | Contains FCCID |
| --- | --- |
| RBSXTR&R11e-4G | TV7R11E4G |
| RBSXTR&R11e-LTE6 | TV7R11ELTE6 |
| RBSXTR&R11e-LTE-US | TV7R11ELTE |
| RBSXTR&R11e-LTE | - |

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境提供合理保护，防止有害干扰。

本设备产生、使用并可辐射射频能量，如未按说明书安装和使用，可能对无线电通信造成有害干扰。在居住区使用本设备很可能造成有害干扰，在此情况下，用户需自行承担费用纠正干扰。

**FCC 警告：** 任何未经合规责任方明确批准的更改或修改，均可能使用户无权操作本设备。
本设备符合 FCC 规则第 15 部分。操作须满足以下两个条件：（1）本设备不得造成有害干扰；（2）本设备必须接受任何接收到的干扰，包括可能导致非预期操作的干扰。本设备及其天线不得与任何其他天线或发射器共址或一同操作。
**重要：射频辐射暴露。**
本设备符合针对非受控环境规定的 FCC 射频辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间应保持至少 45 cm 的距离。
对于 CBRS 频段的使用，最终主机设备的 CBSD 类别将取决于所使用的功率设置和天线增益。

## 加拿大创新、科学和经济发展部 {#innovation-science-and-economic-development-canada}

| Model | Contains IC |
| --- | --- |
| RBSXTR&R11e-4G | 7442A-R11E4G |
| RBSXTR&R11e-LTE6 | 7442A-R11ELTE6 |
| RBSXTR&R11e-LTE-US | 7442A-R11ELTE |
| RBSXTR&R11e-LTE | - |

本设备包含免许可发射器/接收器，符合加拿大创新、科学和经济发展部（Innovation, Science and Economic Development Canada）制定的免许可 RSS 标准。运行须满足以下两个条件：

- 本设备不得产生干扰；
- 本设备必须接受任何干扰，包括可能导致设备异常运行的干扰。
本设备中包含的免许可发射器/接收器符合加拿大创新、科学和经济发展部针对免许可无线电设备适用的 CNR。其运行须满足以下两个条件：

- 该设备不得产生干扰；
- 该设备必须接受所受到的任何无线电干扰，即使该干扰……
本 A 类数字设备符合加拿大 ICES-003 的规定。

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

**重要提示：射频辐射暴露。**
本设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和操作本设备时，辐射体与您身体任何部位之间的最小距离应保持 45 cm。
Cet equipement est conforme aux limites d'exposition au rayonnement IC definies pour un environnement non controle. Cet equipement doit etre installe et utilise a une distance minimale de 45 cm entre le radiateur et toute partie de votre corps.

## UKCA marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу.

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

本设备的运行须满足以下两个条件：

- 本设备可能不会造成有害干扰，且。
- 本设备必须接受任何干扰，包括可能导致其非预期操作的干扰。
制造商：MikroTikls SIA, Unijas iela 2, Riga, LV-1039, Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## 乌克兰国家通信与信息化监管委员会{#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

制造商：MikroTikls SIA，Unijas iela 2，里加，拉脱维亚，LV1039。

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

制造商：MikroTikls SIA，Unijas iela 2，Riga，Latvia，LV1039。

Mikrotīkls SIA 特此声明，无线电设备类型 RouterBOARD 符合指令 2014/53/EU 的要求。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products

### GSM / WCDMA / LTE /

| Operating Frequency / Maximum output power Betriebsfrequenz / maximale Ausgangsleistung Fréquence de fonctionnement / puissance de sortie maximale Frequenza operativa / massima potenza di uscita Frecuencia de funcionamiento / potencia de salida máxima Рабочая частота / максимальная выходная мощность | E-GSM-900 | 900 MHz / 33 dBm |
| --- | --- | --- |
| DCS-1800 | 1800 MHz 30 dBm | |
| WCDMA Band I | 1922.4 MHz / 24 dBm ± 2.7 dB | |
| WCDMA Band VIII | 882.4 MHz / 24 dBm ± 2.7 dB | |
| LTE Band 1 (except SXT 4G kit) | 2100 MHz / 23dBm ± 2.7 dB | |
| LTE Band 3 | 1800 MHz / 23dBm ± 2.7 dB | |
| LTE Band 7 | 2600 MHz / 23dBm ± 2.7 dB | |
| LTE Band 8 (except SXT 4G kit) | 900 MHz / 23dBm ± 2.7 dB | |
| LTE Band 20 | 800 MHz / 23dBm ± 2.7 dB | |
| LTE Band 31 (only SXT 4G kit) | 450 MHz / 23dBm ± 2.7 dB | |
| LTE Band 38 (except SXT 4G kit) | 2600 MHz / 23dBm ± 2.7 dB | |
| LTE Band 40 | 2300 MHz / 23dBm ± 2.7 dB | |
| LTE Band 42 (only SXT 4G kit) | 3500 MHz / 23 dBm ± 3 dB | |
| LTE Band 43 (only SXT 4G kit) | 3700 MHz / 23 dBm ± 3 dB | |

本 MikroTik 设备符合 ETSI 法规规定的最大 LTE 发射功率限值。详细信息请参阅上方的符合性声明。 This MikroTik device meets Maximum LTE transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen LTE-Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission LTE conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione LTE in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión LTE de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи LTE в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.

- -
