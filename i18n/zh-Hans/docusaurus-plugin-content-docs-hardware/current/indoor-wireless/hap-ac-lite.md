---
title: "hAP ac lite"
slug: /hap-ac-lite
source: https://manual.mikrotik.com/hardware/hap-ac-lite
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T17:59:39.669Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/hap-ac-lite-8e8dbc8143c0f5fba2a1fbca19eb0b27.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![hAP ac lite](/img/757b607ba8569550.jpg)

## [hAP ac lite](https://mikrotik.com/product/RB952Ui-5ac2nD) (RB952Ui-5ac2nD)

hAP ac lite 是一款简单的家用无线接入点。它开箱即已配置好，只需插入网线即可使用无线网络。请按照以下步骤设置密码以保护设备。完整规格和手册请参阅 [hAP ac lite 产品页面](https://mikrotik.com/product/RB952Ui-5ac2nD)。

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，请了解电路相关的危险，并熟悉预防事故的标准做法。
- 本产品的最终处置应遵循所有国家法律和法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本设备用于机架式安装。开始安装前，请仔细阅读安装说明。未使用正确的硬件或未遵循正确的操作步骤，可能导致人员处于危险境地，并损坏系统。
- 本产品用于室内安装。请使本产品远离水、火、湿气或高温环境。
- 仅使用制造商认可的电源和配件，这些可在本产品的原包装中找到。
- 将系统连接到电源前，请阅读安装说明。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自行承担！
- 设备出现故障时，请断开其电源。最快的方法是从电源插座上拔下电源插头。
- 客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

确保 ISP 允许硬件变更并自动分配 IP 地址，然后按照以下步骤操作：

- 确保互联网服务提供商（ISP）允许硬件变更并自动分配 IP 地址；
- 将 ISP 线缆连接到 Ethernet1 端口；
- 将设备连接到电源；
- 通过除 Ethernet1 之外的任意端口或无线网络“MikroTik-...”连接到设备（请务必查看贴纸上的无线密码）；
- 使用移动应用程序建立连接。或者，在网页浏览器中使用 WebFig，或使用位于 https://mt.lv/winbox 的“WinBox”配置工具。**提供多种配置方法以确保可访问性；**
- 在所选工具中，使用默认 IP 地址 192.168.88.1 开始配置。如果该 IP 地址不可用，请使用 WinBox 并选择“Neighbors”选项卡查找设备；
- 继续使用 MAC 地址进行连接。用户名为“admin”，没有密码（或者，对于某些型号，请查看贴纸上的用户密码和无线密码）；
- 选择“Check for updates”按钮，并将 RouterOS 更新到最新版本；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分查找所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性以及安全更新；
- 在“QuickSet”菜单中设置以下内容：选择所在国家，以应用国家法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 扫描二维码并选择所需操作系统。
- 安装并打开应用程序。
- 默认情况下，IP 地址和用户名已预先填入。
- 选择 **Connect**，通过无线网络与设备建立连接。
- 选择 Quick setup，应用程序将通过几个简单步骤引导完成所有基本配置。
- 可使用高级菜单完整配置所有必需设置。

## 供电 {#powering}

设备可由电源插孔或第一个以太网端口（Passive PoE）供电：

- 直接输入电源插孔（外径 5.5 mm、内径 2 mm，母头，中心正极插头）接受 10-28 V DC。
- 第一个以太网端口接受被动式 PoE 供电，接受 12-28 V DC。
最大负载下的功耗可达 5 W。
Ether5 端口支持 PoE 输出，可为其他 RouterBOARD 设备供电。该端口具有自动检测功能，因此可以连接笔记本电脑和其他非 PoE 设备而不会损坏它们。Ether5 上的 PoE 输出电压比输入电压约低 2 V，支持最高 0.58 A（因此随附的 24 V PSU 会向 Ether5 PoE 端口提供 22 V/0.58 A 输出）。

## 配置 {#configuration}

登录后，在 QuickSet 菜单中选择“Check for updates”按钮。将 RouterOS 更新到最新版本可获得最佳性能和稳定性。

对于无线型号，请确保已选择设备将使用的国家，以符合当地法规。

除本文档所述内容外，RouterOS 还包含许多配置选项。有关概述，请参阅 [RouterOS 文档](https://mt.lv/help)。如果无法建立 IP 连接，请使用 **WinBox** 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址。默认情况下，来自 Internet 端口的所有访问均被阻止。

如需恢复，请从网络启动设备，详情请参阅 [Buttons and jumpers](./hardware/hap-ac-lite/#buttons-and-jumpers)。

## 安装 {#mounting}

该设备设计用于室内，放置在平整表面上，所有需要的线缆均连接至设备正面。
也可以将设备安装在墙上，安装孔位位于设备底部，包装内不包含螺钉。4x25 mm 规格的螺钉可很好地适配，根据墙体结构，如有需要可使用 6x30 mm 的膨胀管和 6 mm 钻头。
安装在墙上时，确保线缆出口朝下。
警告！本设备的安装和操作应与人体保持至少 20 cm 的距离。在住宅环境中操作本设备可能会造成无线电干扰。

## 扩展槽和端口 {#extension-slots-and-ports}

- 五个独立的 10/100 以太网端口，支持自动交叉/直通线缆校正（Auto MDI/X），因此可以使用直通线或交叉线连接其他网络设备。
- 集成 2.4 GHz 和 5 GHz 802.11 a/b/g/n/ac 无线功能，双频同时工作的射频，配备板载 PIF 天线，最大增益 1.5 dBi。

## 按钮和跳线 {#buttons-and-jumpers}

`reset` 按钮有三种功能：

- 在启动过程中按住此按钮，直到绿色 LED 开始闪烁，松开按钮即可重置 RouterOS 配置。
- 继续按住复位按钮，直到 LED 变为常亮，然后松开以启用 CAP 模式。设备随后将开始搜索 CAPsMAN 服务器。
- 要使用 [Netinstall](./docs/getting-started/installation-and-upgrade/netinstall/) 工具重新安装 RouterOS，请将设备进入 BOOTP 模式。有两个 booter 选项可用：**Regular Booter** 和 **Backup Booter**。建议在其中一个选项不起作用时验证两个选项。
  - **Regular Booter：**要进入 etherboot 模式，请在设备上电后等待 1–2 秒，然后按下 **Reset** 按钮。
  - **Backup Booter：**关闭设备电源。按住 **Reset** 按钮，然后给设备上电。等待 **LED** 序列（闪烁 → 常亮 → 熄灭），然后松开按钮。设备将启动进入 **BOOTP** 模式，准备好使用 **Netinstall** 重新安装 RouterOS。根据型号不同，这可能由 **USR**、**USER**、**System** 或 **ACT** LED 指示，也可能由 SFP 端口 LED 指示。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装包含随设备附带的以下配件：

- 欧盟开关电源 24 V。

## 规格 {#specifications}

| Parameter | Value |
| --- | --- |
| **Product code** | RB952Ui-5ac2nD |
| **Architecture** | MIPSBE |
| **CPU** | QCA9531, 1 core, 650 MHz |
| **Switch chip model** | QCA9531 |
| **Operating system** | RouterOS, license 4 |
| **RAM** | 64 MB |
| **Storage** | 16 MB FLASH |
| **MTBF** | Approximately 100'000 hours at 25 °C |
| **Wi-Fi speed** | AC750 |
| **Wireless 2.4 GHz** | 802.11b/g/n, 2x2, 1.5 dBi, Wi-Fi 4, 300 Mbit/s |
| **Wireless 5 GHz** | 802.11a/n/ac, 1x1, 2 dBi, Wi-Fi 5, 433 Mbit/s |
| **Ethernet** | 5 × 10/100 |
| **USB** | 1, USB type A |
| **DC inputs** | 2 (DC jack, PoE-IN) |
| **DC jack input voltage** | 10-28 V |
| **PoE in** | Passive PoE |
| **PoE in voltage** | 10-28 V |
| **PoE-out ports** | Ether5 |
| **PoE-out** | Passive PoE |
| **PoE-out max current** | 500 mA |
| **Max USB current** | 1 A |
| **Max power consumption** | 20 W |
| **Max power consumption without attachments** | 8 W |
| **Cooling type** | Passive |
| **Dimensions** | 113 × 89 × 28 mm |
| **Operating temperature** | -30 °C to +70 °C |
| **IP rating** | IP20 |
| **Certification** | CE, FCC, IC, EAC, ROHS |

有关该产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/RB952Ui-5ac2nD

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

**FCC ID:** TV7RB952-5AC2ND
![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。
本设备会产生、使用并可能辐射射频能量，如果未按说明安装和使用，可能会对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和开启设备来判断），建议用户尝试采取以下措施之一来纠正干扰：

- 调整接收天线的方向或位置。
- 增大设备与接收器之间的间距。
- 将设备连接到与接收器所接电路不同的插座上。
- 咨询经销商或有经验的无线电／电视技术人员以寻求帮助。

**FCC 警告：** 未经合规责任方明确批准的任何更改或修改，均可能导致用户丧失操作此设备的权限。
本设备符合 FCC 规则第 15 部分的要求。运行须满足以下两个条件：(1) 本设备不得产生有害干扰；(2) 本设备必须接受收到的任何干扰，包括可能导致非预期操作的干扰。本设备及其天线不得与其他任何天线或发射器共址放置，也不得与其联合运行。
**重要提示：射频辐射暴露。**

本设备符合 FCC 针对非受控环境规定的辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间应保持至少 20 cm 的距离。

**天线安装。警告：** 安装人员有责任确保：在美国（或 FCC 规则适用的地区）使用经授权的天线时，仅使用与本产品一同获得认证的天线。根据 FCC 规则 CFR47 第 15.204 条，严禁使用任何未与本产品一同获得认证的天线。安装人员应根据国家法规和天线类型配置天线的输出功率级别。带连接器的设备需要由专业人员安装，以确保符合健康与安全要求。

## Innovation, Science and Economic Development Canada

**IC：** 7442A-9525AC
本设备包含符合加拿大创新、科学和经济发展部免许可 RSS 的免许可发射器/接收器。运行须满足以下两个条件：

- 本设备不得产生干扰；
- 本设备必须接受任何干扰，包括可能导致设备异常运行的干扰。
本设备中包含的免许可发射器/接收器符合加拿大创新、科学和经济发展部针对免许可无线电设备适用的 CNR。其运行须满足以下两个条件：

- 本设备不得产生干扰；
- 本设备必须接受任何无线电干扰，即使该干扰可能导致设备异常运行。
本 B 类数字设备符合加拿大 ICES-003 标准。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

**重要：射频辐射暴露。**

本设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间的最小距离应至少为 20 cm。
本设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和使用本设备时，辐射体与身体任何部位之间的最小距离应至少为 20 cm。

在 5150–5250 MHz 频段内工作的设备仅限室内使用，以减少对同信道移动卫星系统造成有害干扰的可能性。
在 5150–5250 MHz 频段内工作的设备仅限室内使用，以减少对使用相同信道的移动卫星系统造成有害干扰的风险。

## UKCA marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

| Частотный диапазон | Мощность передатчика |
| --- | --- |
| 2400-2483.5 МГц, 5150-5350 МГц, 5650-5850 МГц | ≤100 мВт |

*Доступные частотные каналы могут различаться в зависимости от модели продукта и сертификации.

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

频率范围（最大输出功率）：2400-2483.5 MHz（30 dBm）、5725-5850 MHz（30 dBm）。可用频道可能因型号和产品认证而异。

本设备的运行须满足以下两个条件：

- 该设备可能不会产生有害干扰，并且
- 该设备必须接受任何干扰，包括可能导致其非预期运行的干扰。
制造商：MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## 乌克兰国家通信与信息化监管委员会{#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

制造商：MikroTikls SIA，Brivibas gatve 214i，里加，拉脱维亚，LV1039。

Робоча частота (Максимальна вихідна потужність): 2480-2483.5 МГц (20 дБм), 5150-5250 МГц (23 дБм), 5250-5350 МГц (20 дБм), 5470-5725 МГц (27 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Mikrotīkls SIA 特此声明，无线电设备型号 RB952Ui-5ac2nD 符合指令 2014/53/EU。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products

### 频段使用条款 {#frequency-bands-terms-of-use}

| 频率范围（适用型号） | 使用信道 | 最大输出功率（EIRP） | 限制 |
| --- | --- | --- | --- |
| 2400-2483.5 MHz | 1 - 13 | 20 dBm | 在所有欧盟成员国使用均不受任何限制 |
| 5150-5250 MHz | 26 - 48 | 23 dBm | 仅限室内使用* |
| 5250-5350 MHz | 52 - 64 | 20 dBm | 仅限室内使用* |
| 5470-5725 MHz | 100 - 140 | 27 dBm | 在所有欧盟成员国使用均不受任何限制 |

**客户有责任遵守当地国家法规，包括在合法频率信道内运行，以及满足输出功率、布线要求和动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。**

:::warning
该 MikroTik 设备符合 ETSI 法规规定的最大 WLAN 发射功率限值。更多详细信息请参阅上文的符合性声明 / 该 MikroTik 设备符合 ETSI 规定中的最大 WLAN 发射功率限值。更多信息请参阅上文的符合性声明 / 该 MikroTik 设备符合 ETSI 法规规定的最大 WLAN 发射功率限制。详情请参阅上文的符合性声明 / 该 MikroTik 设备符合 ETSI 规定中的最大 WLAN 发射功率限值。更多信息请参阅上文的符合性声明 / 该 MikroTik 设备符合 ETSI 法规规定的最大 WLAN 发射功率限值。更多详细信息请参阅上文的符合性声明 / 该 MikroTik 设备符合 ETSI 规定中的最大 WLAN 发射功率限制。更多详细信息请参阅上文的符合性声明。

![Read the instructions pictogram](/img/0561b3ba8c95a35c.webp)

在 5150 至 5350 MHz 频段运行时，本设备的 WLAN 功能仅限于室内使用。 / 在 5150 至 5350 MHz 频率范围内运行时，本设备的 WLAN 功能仅限室内使用。 / 在 5150 至 5350 MHz 频段运行时，本设备的 WLAN 功能仅限于室内使用。 / 在 5150 至 5350 MHz 频率范围内运行时，本设备的 WLAN 功能仅限室内使用。 / 在 5150 至 5350 MHz 频段运行时，本设备的 WLAN 功能仅限于室内使用。 / 在 5150 至 5350 MHz 频率范围内运行时，本设备的 WLAN 功能仅限室内使用。
:::
