---
title: "cAP"
slug: /cap
source: https://manual.mikrotik.com/hardware/cap
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T17:59:39.669Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

本指南可下载为 <a href="/assets/files/cap-327b1ccd87567d9c12fb6e7dc6e6e159.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![cAP](/img/64fa735a50b61e30.jpg)

## [cAP](https://mikrotik.com/product/RBcAP2nD) (RBcAP2nD)

cAP 是一款小型 AP 设备，具有一个以太网端口，支持通过 PoE 供电，并可选由 CAPsMAN 管理服务器进行管理。完整规格和宣传手册请参阅 [cAP 产品页面](https://mikrotik.com/product/RBcAP2nD)。

## 安全警告 {#safety-warnings}

- 在处理任何设备前，应了解电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本设备设计用于安装在机架中。开始安装前请仔细阅读安装说明。使用错误的硬件或不遵循正确的操作步骤可能会导致人身危险和系统损坏。
- 本产品设计用于室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商批准且可在本产品原包装中找到的电源和附件。
- 连接系统电源前，请阅读安装说明。
- 我们无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 如果设备发生故障，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 用户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

- 确保互联网服务提供商（ISP）允许硬件更改并自动分配 IP 地址；
- 将 ISP 线缆连接到以太网端口；
- 将设备连接到电源；
- 通过无线网络“MikroTik-...”连接到设备（请务必查看贴纸上的无线密码）；
- 使用移动应用程序建立连接。或者，在网页浏览器中使用 WebFig，或使用位于 https://mt.lv/winbox 的“WinBox”配置工具。**提供多种配置方法以确保可访问性；**
- 在所选工具中使用默认 IP 地址 192.168.88.1 开始配置。如果该 IP 地址不可用，请使用 WinBox 并选择“Neighbors”选项卡查找设备；
- 继续使用 MAC 地址进行连接。用户名为“admin”，没有密码（或者，对于某些型号，请查看贴纸上的用户密码和无线密码）；
- 选择“Check for updates”按钮，将 RouterOS 更新到最新版本；
- 如需手动更新设备，请访问 mikrotik.com，选择型号，并在“Downloads”部分找到所需软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保最佳性能、稳定性和安全更新；
- 在“QuickSet”菜单中设置以下内容：选择国家/地区，以应用国家/地区法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## 供电 {#powering}

设备可通过以太网端口供电：

- 以太网端口接受 12-57 V DC **⎓**（802.3af/at 或无源 PoE）。
最大负载下的功耗可达 4 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 POE 适配器的 POE 端口。
- 将以太网线从 WAN 连接到 POE 适配器的 LAN 端口。按箭头方向对齐数据和供电的流向。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 安装 {#mounting}

可以将设备安装到墙壁或天花板上，使用设备背面的随附安装支架。

![cAP ac mounting bracket on a ceiling panel with screws and cable](/img/4f5fb86cf27278d8.webp)

- 使用随附的三颗螺丝将安装支架固定到墙壁或天花板上。
- 如有需要，使用 5 mm 钻头配合随附的膨胀管。
- 将所需线缆连接到设备。
- 如有需要，可在薄天花板或墙壁上使用第二个安装支架提供额外支撑，所用螺丝长度为 20 mm。
- 将第二个支架固定到天花板的另一侧，并通过第一个支架用螺丝固定。
- 将设备安装到安装支架上，顺时针旋转直至设备固定到位。
使用 Cat5/6 线缆。该设备的 IP 等级为 IPX0。
*该设备的安装和配置应由具备资质的人员完成。*
警告！安装和操作该设备时，设备与人体之间应保持至少 20 cm 的距离。在住宅环境中操作该设备可能造成无线电干扰。

## 配置 {#configuration}

登录后，在 QuickSet 菜单中选择“Check for updates”按钮。将 RouterOS 更新到最新版本可获得最佳性能和稳定性。

对于无线型号，请确保已选择设备使用所在的国家/地区，以符合当地法规。

除本文档所述内容外，RouterOS 还包含许多配置选项。概览请参阅 [RouterOS 文档](https://mt.lv/help)。如果无法建立 IP 连接，可使用 **WinBox** 工具 (https://mt.lv/winbox) 从 LAN 侧连接到设备的 MAC 地址。默认情况下，来自 Internet 端口的所有访问均被阻止。

如需恢复，请从网络启动设备，详情请参阅 [Reset 按钮](./hardware/cap/#reset-button)。

## 扩展槽和端口 {#extension-slots-and-ports}

- 1 个 10/100 以太网端口，支持自动交叉/直通线缆纠正（Auto MDI/X）。连接其他网络设备时，直通线或交叉线均可使用。
- 1 个集成 2.4 GHz 802.11b/g/n 无线模块。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 在启动过程中按住此按钮，直到绿色 LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置。
- 继续按住复位按钮，直到 LED 变为常亮，然后松开以启用 CAP 模式。设备随后将开始搜索 CAPsMAN 服务器。
- 要使用 [Netinstall](./docs/getting-started/installation-and-upgrade/netinstall/) 实用程序重新安装 RouterOS，请使设备进入 BOOTP 模式。有两个 booter 选项可用：**Regular Booter** 和 **Backup Booter**。建议验证这两个选项，以防其中一个无法使用。
  - **Regular Booter：**要进入 etherboot 模式，请在设备通电并等待 1–2 秒后按 **Reset** 按钮。
  - **Backup Booter：**关闭设备电源。按住 **Reset** 按钮，然后开启设备电源。等待 **LED** 序列（闪烁 → 常亮 → 熄灭），然后松开按钮。设备将启动进入 **BOOTP** 模式，准备好使用 **Netinstall** 重新安装 RouterOS。根据型号不同，这可能通过 **USR、USER、System** 或 **ACT** LED 指示，或通过 SFP 端口 LED 指示。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

## 模式按钮 {#mode-button}

模式按钮的操作可以通过 RouterOS 软件进行配置，以执行任意用户提供的 RouterOS 脚本。你也可以禁用此按钮。模式按钮可在 RouterOS 菜单 `/system routerboard mode-button` 中配置。

## 配件 {#accessories}

包装包含随设备附带的以下配件：

- K-46 安装套件。
- DC ⎓ EU/US 开关电源 24 V、0.2 A、4.8 W、Level VI，线缆：1.5 m。
- 带屏蔽以太网线缆/连接器的 POE Injector（RBPOE）。
- cAP 天花板安装附件。

## 规格 {#specifications}

| Parameter | Value |
| --- | --- |
| **Product code** | RBcAP2nD |
| **Architecture** | MIPSBE |
| **CPU** | QCA9533, 1 core, 650 MHz |
| **Operating system** | RouterOS, license 4 |
| **RAM** | 64 MB |
| **Storage** | 16 MB FLASH |
| **MTBF** | Approximately 100'000 hours at 25 °C |
| **Wireless 2.4 GHz** | 802.11b/g/n, 2x2, 2 dBi, Wi-Fi 4, 300 Mbit/s |
| **Ethernet** | 1 × 10/100 |
| **DC inputs** | 1 (PoE-IN) |
| **PoE in** | 802.3af/at |
| **PoE in voltage** | 11-57 V |
| **Max power consumption** | 4 W |
| **Cooling type** | Passive |
| **Dimensions** | 185mm diameter, 31 mm height |
| **Operating temperature** | -40 °C to +70 °C |
| **IP rating** | IP20 |
| **Mode button** | Yes |
| **Certification** | CE, FCC, IC, EAC, ROHS |

有关本产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/RBcAP2nD

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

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

**FCC ID：** TV7RBCM2ND
本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理保护。
本设备会产生、使用并可能辐射射频能量，如果未按照说明安装和使用，可能对无线电通信造成有害干扰。但在特定安装环境中，无法保证不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭并重新开启设备来确定），建议用户尝试采取以下措施之一来纠正干扰：

- 调整接收天线的方向或位置。
- 增大设备与接收器之间的距离。
- 将设备连接到与接收器所连电路不同的插座上。
- 咨询经销商或有经验的无线电/电视技术人员以获得帮助。
FCC 警告：未经合规责任方明确批准的任何更改或修改，均可能导致用户操作本设备的权限失效。
本设备符合 FCC 规则第 15 部分的规定。其运行需满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受接收到的任何干扰，包括可能导致意外运行的干扰。本设备及其天线不得与任何其他天线或发射器位于同一位置，也不得与其共同运行。

**重要提示：暴露于射频辐射。**

本设备符合 FCC 针对非受控环境规定的射频辐射暴露限值。安装和操作本设备时，辐射器与身体任何部位之间的最小距离应保持 20 cm。

## Innovation, Science and Economic Development Canada

**IC:** 7442A-CM2ND
本设备符合加拿大工业部的免许可 RSS 标准。其运行须满足以下两个条件：（1）本设备不得造成干扰；（2）本设备必须接受任何干扰，包括可能导致设备运行异常的干扰。

本设备符合加拿大工业部适用于免许可无线电设备的 CNR。本设备的使用须满足以下两个条件：（1）本设备不得产生干扰，且（2）本设备用户必须接受所受到的任何无线电干扰，即使该干扰可能影响其正常运行。

**重要：射频辐射暴露。**

本设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和操作本设备时，辐射器与身体任何部位之间应保持至少 20 cm 的距离。
本设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和操作本设备时，辐射器与身体任何部位之间应保持至少 20 cm 的距离。

本 B 类数字设备符合加拿大 ICES-003 标准。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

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

本设备的运行须满足以下两个条件：

- 该设备可能不会产生有害干扰，并且
- 该设备必须接受任何干扰，包括可能导致其非预期运行的干扰。
制造商：MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## 乌克兰国家通信与信息化监管委员会{#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

制造商：MikroTikls SIA，Brivibas gatve 214i，里加，拉脱维亚，LV1039。

Робоча частота (Максимальна вихідна потужність): 2400-2483.5 МГц (20 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Mikrotīkls SIA 特此声明，无线电设备类型 RouterBOARD 符合指令 2014/53/EU 的要求。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products

### 频段使用条款 {#frequency-bands-terms-of-use}

| **频率范围（适用型号）** | **使用的信道** | **最大输出功率 (EIRP)** | **限制** |
| --- | --- | --- | --- |
| 2400-2483.5 MHz | 1 - 13 | 20 dBm | 在所有欧盟成员国使用均无任何限制 |

**客户有责任遵守当地国家/地区的法规，包括在合法信道上工作、输出功率、布线要求以及动态频率选择 (DFS) 要求。所有 MikroTik 无线设备必须由专业人员安装。**

:::warning
本 MikroTik 设备符合 ETSI 法规规定的最大 WLAN 发射功率限值。详细信息请参阅上方的合规声明 / Dieses MikroTik-Gerät erfüllt die maximalen WLAN- Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.
:::
