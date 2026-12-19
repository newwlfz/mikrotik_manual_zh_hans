---
title: "RB2011UiAS-2HnD-IN"
slug: /rb2011uias-2hnd-in
source: https://manual.mikrotik.com/hardware/rb2011uias-2hnd-in
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T17:30:54.211Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

本指南可下载为 <a href="/assets/files/rb2011uias-2hnd-in-c4f77c987d5f8a0e867e83cba999575b.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![RB2011UiAS-2HnD-IN](/img/82343a7161286309.webp)

## [RB2011UiAS-2HnD-IN](https://mikrotik.com/product/RB2011UiAS-2HnD-IN) (RB2011UiAS-2HnD-IN)

RouterBOARD 2011UiAS-2HnD 具备我们所有无线路由器的大部分功能和接口。它采用 Atheros 600 MHz 74K MIPS 处理器、128 MB 内存、5 个千兆 LAN 端口、5 个百兆 LAN 端口和 1 个 SFP 笼（不含 SFP 模块）。该设备配备双链 2.4 GHz 802.11b/g/n 射频，发射功率最高 1 W，另有 1 个 RJ45 串口和 1 个全尺寸 USB 端口。完整规格和宣传手册请参阅 [RB2011UiAS-2HnD-IN 产品页面](https://mikrotik.com/product/RB2011UiAS-2HnD-IN)。

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，请了解电路相关的危险，并熟悉防止事故的标准操作规范。
- 本产品的最终处置应依照所有国家法律法规进行。
- 设备的安装必须符合当地和国家的电气规范。
- 本设备设计用于安装在机架中。开始安装前，请仔细阅读安装说明。未使用正确的硬件或未遵循正确的操作步骤，可能导致人员危险和系统损坏。
- 本产品设计用于室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商批准且随本产品原包装提供的电源和附件。
- 在将系统连接到电源之前，请阅读安装说明。
- 无法保证因不当使用本设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的方法是从电源插座中拔出电源插头。
- 客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。
- 本设备为 A 类设备。在居住环境中，本产品可能产生无线电干扰，此时用户可能需要采取适当的措施。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

按照以下简要步骤设置设备：

- 确保互联网服务提供商（ISP）允许硬件变更并自动分配 IP 地址；
- 将 ISP 线缆连接到 ETH1 端口；
- 将其他本地计算机连接到其余以太网端口；
- 使用随附的电源适配器或 PoE 将设备连接到电源；
- 通过任一以太网端口或无线网络“MikroTik-...”连接到设备（务必查看贴纸上的无线密码）；
- 使用移动应用程序建立连接。或者，在网页浏览器中使用 WebFig，或使用“WinBox”配置工具（https://mt.lv/winbox）。**提供多种配置方法以确保可访问性；**
- 在所选工具中使用默认 IP 地址 192.168.88.1 开始配置。如果该 IP 地址不可用，请使用 WinBox 并选择“Neighbors”选项卡查找设备；
- 继续使用 MAC 地址进行连接。用户名为“admin”，没有密码（对于某些型号，请查看贴纸上的用户密码和无线密码）；
- 选择“Check for updates”按钮，将 RouterOS 更新到最新版本；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分查找所需软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 在“QuickSet”菜单中设置以下内容：选择您所在的国家/地区，以应用国家/地区法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## 供电 {#powering}

设备可通过电源插孔或 LAN1 以太网端口供电：

- 直流输入电源插孔（外径 5.5 mm、内径 2 mm，母头，中心正极插头）接受 8-30 V DC 输入（过压保护在 30 V 启动）。
- Eth1 端口接受来自非标准（无源）PoE 注入器的 8-30 V DC 输入（在板端测量；长电缆时需更高电压以补偿线路损耗）。本板不适用于符合 IEEE802.3af 的 48 V 供电注入器。
最大功耗 11 W。
**连接 POE 适配器：**

- 将设备的以太网线连接到 POE 适配器的 POE 端口。
- 将以太网线从 LAN 连接到 POE 适配器的 LAN 端口。按照箭头指示的数据和电源流向进行连接。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 电源输出 {#power-output}

设备支持从 Ethernet 10 端口输出 PoE，可为支持通过以太网供电的 MikroTik 设备供电。Ether10 上的 PoE 输出电压比输入电压低约 2 V，最大支持 0.58 A（因此，随附的 24 V PSU 将向 Ether10 PoE 端口提供 22 V、0.58 A 的输出）。

## 安装 {#mounting}

该设备设计用于室内，放置在平坦表面上，所有需要的线缆均连接到设备正面。
或者，可将设备安装在墙上，安装孔位于设备底部，包装内不包含螺丝。4x25 mm 的螺丝即可适配；根据墙体结构，必要时可使用 6x30 mm 的膨胀螺栓和 6 mm 钻头。
接地螺丝位于设备外壳背面，请按相应方式连接以实现有效接地。
安装在墙上时，确保线缆出口朝下。
使用 Cat5/6 屏蔽线缆。
*警告！本设备的安装和操作应保证设备与人体之间至少保持 20 cm 的距离。在居住环境中操作本设备可能造成无线电干扰。*

## 配置 {#configuration}

登录后，在 QuickSet 菜单中单击“Check for updates”按钮。将 RouterOS 更新到最新版本可获得最佳性能和稳定性。

对于无线型号，请确保已选择设备使用所在的国家/地区，以符合当地法规。

RouterOS 除本文档所述内容外还包含许多配置选项。有关概览，请参阅 [RouterOS 文档](https://mt.lv/help)。如果没有可用的 IP 连接，请使用 **WinBox** 工具 (https://mt.lv/winbox) 从 LAN 侧连接到设备的 MAC 地址。默认情况下，来自 Internet 端口的所有访问均被阻止。

如需恢复，请从网络启动设备，详情请参阅 [Buttons and jumpers](./hardware/rb2011uias-2hnd-in/#buttons-and-jumpers)。

## 扩展槽和端口 {#extension-slots-and-ports}

- 五个 10/100/1000 (Gigabit) 以太网端口（Auto MDI/X）。
- 五个 10/100 (Fast) 以太网端口（Auto MDI/X）。
- Ether10 支持 500 mA 输出功率，低于输入电压约 2 V。Power out 支持自动检测以保护设备。
- 一个 8-30 V DC 电源插孔。
- 用于 SFP 模块的 SFP 端口（不含模块，仅支持 Gigabit 模块）。
- 内置 2.4 GHz 802.11b/g/n 无线接入点，配备外置天线。
- 一个 USB 2.0 type A 端口。

## 按钮和跳线 {#buttons-and-jumpers}

复位按钮位于设备背面，需要使用至少 6 mm 长的工具才能触及。复位按钮有三种功能：

- 在启动期间按住此按钮，直到绿色 LED 指示灯开始闪烁，然后松开按钮以重置 RouterOS 配置。
- 继续按住复位按钮，直到 LED 变为常亮，然后松开以启用 CAP 模式。设备随后将开始搜索 CAPsMAN 服务器。
- 如需使用 [Netinstall](./docs/getting-started/installation-and-upgrade/netinstall/) 工具重新安装 RouterOS，请将设备进入 BOOTP 模式。提供两种 booter 选项：**Regular Booter** 和 **Backup Booter**。建议验证这两个选项，以防其中一个无法工作。
  - **Regular Booter:** 要进入 etherboot 模式，请在设备通电并等待 1–2 秒后按下 **Reset** 按钮。
  - **Backup Booter:** 关闭设备电源。按住 **Reset** 按钮，然后给设备通电。等待 **LED** 序列（闪烁 → 常亮 → 熄灭），然后松开按钮。设备将启动进入 **BOOTP** 模式，准备好使用 **Netinstall** 重新安装 RouterOS。具体取决于型号，这可能会通过 **USR, USER, System** 或 **ACT** LED 指示，或通过 SFP 端口 LED 指示。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装内含用于给设备供电的电源：

- EU/US 开关电源 24 V，DC ⎓，1.2 A，28.8 W，86.8%，VI，cable:220 cm RA。
- 设备出厂时已安装两根天线。

## 规格 {#specifications}

| Parameter | Value |
| --- | --- |
| **Product code** | RB2011UiAS-2HnD-IN |
| **Architecture** | MIPSBE |
| **CPU** | AR9344, 1 core, 600 MHz |
| **Switch chip model** | AR8327 |
| **Operating system** | RouterOS, license 5 |
| **RAM** | 128 MB |
| **Storage** | 128 MB NAND |
| **MTBF** | Approximately 200'000 hours at 25 °C |
| **Wireless 2.4 GHz** | 802.11b/g/n, 2x2, 4 dBi, Wi-Fi 4, 300 Mbit/s |
| **Ethernet** | 5 × 10/100, 5 × 1G |
| **SFP ports** | 1 |
| **USB** | 1, USB type A |
| **DC inputs** | 2 (DC jack, PoE-IN) |
| **DC jack input voltage** | 8-30 V |
| **PoE in** | Passive PoE |
| **PoE in voltage** | 8-30 V |
| **PoE-out ports** | Ether10 |
| **PoE-out** | Passive PoE |
| **PoE-out max current** | 510 mA |
| **Max USB current** | 1 A |
| **Max power consumption** | 11 W |
| **Cooling type** | Passive |
| **Dimensions** | 214mm x 86 mm for PCB |
| **Operating temperature** | -40 °C to +60 °C |
| **IP rating** | IP20 |
| **Beeper** | Yes |
| **PCB temperature monitor** | Yes |
| **Voltage monitor** | Yes |
| **Certification** | CE, FCC, IC, EAC, ROHS |

要了解本产品的详细信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/RB2011UiAS-2HnD-IN

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## MikroTik 移动应用 {#mikrotik-mobile-app}

![Get it on Google Play](/img/b0984aa3ad3c6d58.webp)

![Download on the App Store](/img/25f50553ffd86eaf.webp)

![MikroTik mobile app icon](/img/8d294e5cd375c591.webp)

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

## 注意 {#notice}

- 5.470-5.725 GHz 频段不允许用于商业用途。
- 如果 WLAN 设备的工作范围与上述规定不同，则必须对终端用户设备应用制造商或供应商提供的定制固件版本，并且必须防止终端用户重新配置。
- 用于室外时，终端用户需要获得 NTRA 的批准或许可。
- 任何设备的数据手册均可在制造商的官方网站上获取。
- 序列号末尾带有字母“EG”的产品，其无线频率范围限制为 2.400-2.4835 GHz，TX 功率限制为 20 dBm（EIRP）。
- 序列号末尾带有字母“EG”的产品，其无线频率范围限制为 5.150-5.250 GHz，TX 功率限制为 23 dBm（EIRP）。
- 序列号末尾带有字母“EG”的产品，其无线频率范围限制为 5.250-5.350 GHz，TX 功率限制为 20 dBm（EIRP）。

设备必须对终端用户设备应用锁定软件包（来自制造商的固件版本），以防止终端用户重新配置。产品标注有国家代码“-EG”。将设备更新到最新版本，以确保符合当地监管机构的规定。终端用户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。

## Federal Communication Commission Interference Statement

**FCC ID:** TV7RB2011-2HND
本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境中的有害干扰提供合理防护。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备产生、使用并可辐射射频能量，如未按说明书安装和使用，可能对无线电通信造成有害干扰。在居住区使用本设备很可能造成有害干扰，在此情况下，用户需自行承担费用纠正干扰。

**FCC 警告：** 未经合规责任方明确批准的任何更改或修改，均可能导致用户丧失操作此设备的权限。
本设备符合 FCC 规则第 15 部分的要求。运行须满足以下两个条件：(1) 本设备不得产生有害干扰；(2) 本设备必须接受收到的任何干扰，包括可能导致非预期操作的干扰。本设备及其天线不得与其他任何天线或发射器共址放置，也不得与其联合运行。
**重要提示：射频辐射暴露。**

本设备符合 FCC 针对非受控环境规定的射频辐射暴露限值。安装和操作本设备时，辐射器与身体任何部位之间的最小距离应为 20 cm。

## Innovation, Science and Economic Development Canada

**IC:** 7442A-RB20112HND
本设备符合加拿大工业部（Industry Canada）免许可 RSS 标准。运行须满足以下两个条件：（1）本设备不得产生干扰；（2）本设备必须接受任何干扰，包括可能导致设备运行异常的干扰。
本设备符合加拿大工业部针对免许可无线电设备适用的 CNR 标准。运行须满足以下两个条件：（1）本设备不得产生干扰；（2）设备用户必须接受所受到的任何无线电干扰，即使该干扰可能导致设备运行异常。

本 A 类数字设备符合加拿大 ICES-003。

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

**重要：射频辐射暴露。**

本设备符合 IC 针对非受控环境所规定的辐射暴露限值。安装和使用本设备时，辐射器与身体任何部位之间应保持至少 20 cm 的距离。
本设备符合 IC 针对非受控环境所规定的辐射暴露限值。安装和使用本设备时，辐射器与身体任何部位之间应保持至少 20 cm 的距离。

## UKCA Marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

| Частотный каналы | Мощность передатчика |
| --- | --- |
| 2400-2483.5 МГц | ≤10 Вт |

*Доступные частотные каналы могут различаться в зависимости от модели продукта и сертификации.

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

频率范围（最大输出功率）：2400-2483.5 MHz（30 dBm）。可用频率信道可能因型号和产品认证而异。

本设备的运行须满足以下两个条件：

本设备或装置可能不会造成有害干扰，并且。
本设备必须接受任何干扰，包括可能导致其非预期操作的干扰。

制造商：MikroTikls SIA，Brivibas gatve 214i，Riga，LV-1039，Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## 乌克兰国家通信与信息化监管委员会{#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

制造商：MikroTikls SIA，Brivibas gatve 214i，里加，拉脱维亚，LV1039。

Робоча частота (Максимальна вихідна потужність): 2400-2483.5 МГц (20 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Mikrotīkls SIA 特此声明，无线电设备类型 RB2011UiAS-2HnD-IN 符合指令 2014/53/EU。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products

### 频段使用条款 {#frequency-bands-terms-of-use}

| **频率范围（适用型号）** | **使用的信道** | **最大输出功率 (EIRP)** | **限制** |
| --- | --- | --- | --- |
| 2400-2483.5 MHz | 1 - 13 | 20 dBm | 在所有欧盟成员国使用均无任何限制 |

**客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。**

:::warning
本 MikroTik 设备符合 ETSI 法规规定的最大 WLAN 发射功率限值。详情请参阅上方的符合性声明。 This MikroTik device meets Maximum WLAN transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen WLAN Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.
:::
