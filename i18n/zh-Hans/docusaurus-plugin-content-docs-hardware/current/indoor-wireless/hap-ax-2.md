---
title: "hAP ax²"
slug: /hap-ax-2
source: https://manual.mikrotik.com/hardware/hap-ax-2
captured_at: '2026-12-20T08:59:41.843Z'
translated_at: "2026-12-20T15:53:59.930Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/hap-ax-2-081181928e81c70efdbe1b420d477b7f.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![hAP ax²](/img/039ae3f4916c9df7.jpg)

## [hAP ax²](https://mikrotik.com/product/hap_ax2) (C52iG-5HaxD2HaxD-TC)

hAP ac² 的 Wi-Fi 6（802.11ax）后继型号。支持 PoE-in 和 PoE-out，配备双频 2x2 MIMO 射频、1 GB RAM、四核 ARM CPU，以及紧凑外壳中的五个千兆以太网端口。完整规格和产品手册请参阅 [hAP ax² 产品页面](https://mikrotik.com/product/hap_ax2)。

## 安全警告 {#safety-warnings}

- 在处理任何设备之前，应了解与电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应按照所有国家法律法规进行处理。
- 设备的安装必须符合当地和国家的电气规范。
- 本设备设计用于机架安装。开始安装前请仔细阅读安装说明。未使用正确的硬件或未遵循正确的操作步骤，可能导致人身危险和系统损坏。
- 本产品设计用于室内安装。使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商认可的电源和附件，这些可在本产品的原始包装中找到。
- 将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 设备发生故障时，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 用户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 供电 {#powering}

- DC 输入数量 2（PoE-in、DC jack）
- PoE-in 输入电压 18-28 V
- DC jack 输入电压 12-28 V
- PoE-out 被动 PoE Ether1，每端口最大输出（输入 &lt; 30 V）：600 mA
- 最大总输出 0.6 A
- 总输出功率 16.8 W
- 电源适配器标称电压 24 V
- 电源适配器标称电流 1.2 A
- 最大功耗（不含附件）12 W
- 最大功耗 27 W

## 快速入门 {#quickstart}

- 确保互联网服务提供商 (ISP) 允许硬件变更并自动分配 IP 地址；
- 将 ISP 网线连接到 Ethernet1 端口；
- 将设备连接到电源；
- 通过任意端口（Ethernet1 除外）或无线网络“MikroTik-...”连接到设备（务必查看贴纸上的无线密码）；
- 使用移动应用程序建立连接。或者，在网页浏览器中使用 WebFig，或使用位于 https://mt.lv/winbox 的“WinBox”配置工具。**提供多种配置方法以确保可访问性；**
- 使用默认 IP 地址 192.168.88.1 在所选工具中开始配置。如果该 IP 地址不可用，请使用 WinBox 并选择“Neighbors”标签页查找设备；
- 继续使用 MAC 地址进行连接。用户名为“admin”，没有密码（或者，对于某些型号，请查看贴纸上的用户密码和无线密码）；
- 选择“Check for updates”按钮，将 RouterOS 更新到最新版本；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 在“QuickSet”菜单中设置以下内容：选择您所在的国家/地区，以应用国家/地区法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## 配置 {#configuration}

RouterOS 除本文档所述内容外还包含许多配置选项。有关概览，请参阅 [RouterOS 文档](https://mt.lv/help)。如果没有可用的 IP 连接，请使用 **WinBox** 工具 (https://mt.lv/winbox) 从 LAN 侧连接到设备的 MAC 地址。默认情况下，来自 Internet 端口的所有访问均被阻止。

如需恢复，请从网络启动设备，详情请参阅 [Buttons and jumpers](./hardware/hap-ax-2/#buttons-and-jumpers)。

## 扩展槽和端口 {#extension-slots-and-ports}

- 5 个独立的 10/100/1000 千兆以太网端口，支持自动交叉/直通线缆纠正（Auto MDI/X），因此可以使用直通线或交叉线连接其他网络设备。

## 按钮和跳线 {#buttons-and-jumpers}

`reset` 按钮有三种功能：

- 在启动期间按住此按钮，直到绿色 LED 指示灯开始闪烁，然后松开按钮以重置 RouterOS 配置。
- 继续按住复位按钮，直到 LED 变为常亮，然后松开以启用 CAP 模式。设备随后将开始搜索 CAPsMAN 服务器。
- 如需使用 [Netinstall](./docs/tags/netinstall/) 工具重新安装 RouterOS，请将设备进入 BOOTP 模式。提供两种 booter 选项：**Regular Booter** 和 **Backup Booter**。建议验证这两个选项，以防其中一个无法工作。
  - **Regular Booter:** 要进入 etherboot 模式，请在设备通电并等待 1–2 秒后按下 **Reset** 按钮。
  - **Backup Booter:** 关闭设备电源。按住 **Reset** 按钮，然后给设备通电。等待 **LED** 序列（闪烁 → 常亮 → 熄灭），然后松开按钮。设备将启动进入 **BOOTP** 模式，准备好使用 **Netinstall** 重新安装 RouterOS。具体取决于型号，这可能会通过 **USR, USER, System** 或 **ACT** LED 指示，或通过 SFP 端口 LED 指示。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

## 规格 {#specifications}

| 参数 | 值 |
| --- | --- |
| **Product code** | C52iG-5HaxD2HaxD-TC |
| **Architecture** | ARM 64bit |
| **CPU** | IPQ-6010，4 核，864 MHz |
| **Switch chip model** | IPQ-6010 |
| **Operating system** | RouterOS, license 4 |
| **RAM** | 1 GB |
| **Storage** | 128 MB NAND |
| **MTBF** | 25 °C 下约 100'000 小时 |
| **Wi-Fi 速率** | AX1800 |
| **Wireless 2.4 GHz** | 802.11b/g/n/ax, 2x2, 4 dBi, Wi-Fi 6, 574 Mbit/s |
| **Wireless 5 GHz** | 802.11a/n/ac/ax, 2x2, 4.5 dBi, Wi-Fi 6, 1200 Mbit/s |
| **Ethernet** | 5 × 1G |
| **DC 输入** | 2（DC jack，PoE-IN） |
| **DC jack input voltage** | 12-28 V |
| **PoE 输入** | Passive PoE |
| **PoE in voltage** | 18-28 V |
| **PoE-out 端口** | Ether 1 |
| **PoE-out** | Passive PoE |
| **PoE-out max current** | 0.6 A |
| **PoE-out total power** | 16.8 W |
| **Max power consumption** | 27 W |
| **Max power consumption without attachments** | 12 W |
| **Cooling type** | Passive |
| **Operating temperature** | -40 °C to +50 °C |
| **IP 等级** | IP20 |
| **Mode button** | Yes |
| **CPU temperature monitor** | Yes |
| **Certification** | CE, FCC, IC, EAC, ROHS |

如需了解有关本产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/hap_ax2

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

| Model | FCC ID |
| --- | --- |
| C52iG-5HaxD2HaxD-TC-US | TV7C52-5AXD2AXD |

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境提供合理保护，防止有害干扰。

本设备产生、使用并可辐射射频能量，如未按说明书安装和使用，可能对无线电通信造成有害干扰。在居住区使用本设备很可能造成有害干扰，在此情况下，用户需自行承担费用纠正干扰。

FCC 警告：未经合规责任方明确批准的任何变更或改装，都可能导致用户失去操作本设备的权限。

本设备符合 FCC 规则第 15 部分的规定。其运行须满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致意外运行的干扰。

注意：本设备已在外围设备上使用屏蔽电缆进行测试。必须使用屏蔽电缆连接本设备，以确保合规。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC 针对非受控环境所规定的辐射暴露限值。安装和操作本 MikroTik 设备时，设备与您的身体、职业用户或公众之间的距离不得小于 38 厘米。

**FCC 法规限制本设备仅可在室内使用。**

## Innovation, Science and Economic Development Canada

| Model | IC |
| --- | --- |
| C52iG-5HaxD2HaxD-TC-US | 7442A-C52AX |

本设备包含符合加拿大创新、科学和经济发展部免许可 RSS 标准的免许可发射器/接收器。操作须符合以下两个条件：(1) 本设备不得造成干扰。(2) 本设备必须接受任何干扰，包括可能导致设备运行异常的干扰。

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes: 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

本 A 类数字设备符合加拿大 ICES-003。

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

在 5150–5250 MHz 频段内工作的设备仅限室内使用，以降低对同信道移动卫星系统产生有害干扰的可能性。

在 5 150 至 5 250 MHz 频段内工作的设备仅限室内使用，以降低对使用相同信道的移动卫星系统产生有害干扰的风险。

**射频辐射暴露：** 本 MikroTik 设备符合 IC 针对非受控环境规定的辐射暴露限值。本 MikroTik 设备安装和运行时，应与人体、职业用户或公众保持不少于 38 厘米的距离。

**射频辐射暴露：** 本 MikroTik 设备符合 IC 针对非受控环境规定的辐射暴露限值。本 MikroTik 设备安装和运行时，应与人体、职业用户或公众保持不少于 38 厘米的距离。

## UKCA marking

![UKCA mark](/img/387853c20d5a4c82.gif)

## CE Declaration of Conformity

| BG | Mikrotīkls SIA 特此声明，无线电设备类型 C52iG-5HaxD2HaxD-TC 符合 2014/53/EU 指令。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products |
| --- | --- |
| CS | Mikrotīkls SIA 特此声明，无线电设备类型 C52iG-5HaxD2HaxD-TC 符合 2014/53/EU 指令。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products |
| DA | Mikrotīkls SIA 特此声明，无线电设备类型 C52iG-5HaxD2HaxD-TC 符合 2014/53/EU 指令。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products |
| DE | Mikrotīkls SIA 特此声明，无线电设备类型 C52iG-5HaxD2HaxD-TC 符合 2014/53/EU 指令。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products |
| EL | Mikrotīkls SIA 特此声明，无线电设备类型 C52iG-5HaxD2HaxD-TC 符合 2014/53/EU 指令。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products |
| EN | Mikrotīkls SIA 特此声明，无线电设备类型 C52iG-5HaxD2HaxD-TC 符合 2014/53/EU 指令。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products |
| ES | Mikrotīkls SIA 特此声明，无线电设备类型 C52iG-5HaxD2HaxD-TC 符合 2014/53/EU 指令。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products |
| ET | Mikrotīkls SIA 特此声明，无线电设备类型 C52iG-5HaxD2HaxD-TC 符合 2014/53/EU 指令。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products |
| FI | Mikrotīkls SIA 特此声明，无线电设备类型 C52iG-5HaxD2HaxD-TC 符合 2014/53/EU 指令。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products |
| FR | Mikrotīkls SIA 特此声明，无线电设备类型 C52iG-5HaxD2HaxD-TC 符合 2014/53/EU 指令。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products |
| HR | Mikrotīkls SIA 特此声明，无线电设备类型 C52iG-5HaxD2HaxD-TC 符合 2014/53/EU 指令。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products |
| HU | Mikrotīkls SIA 特此声明，无线电设备类型 C52iG-5HaxD2HaxD-TC 符合 2014/53/EU 指令。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products |
| IT | Mikrotīkls SIA 特此声明，无线电设备类型 C52iG-5HaxD2HaxD-TC 符合 2014/53/EU 指令。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products |
| IS | Mikrotīkls SIA 特此声明，无线电设备类型 C52iG-5HaxD2HaxD-TC 符合 2014/53/EU 指令。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products |
| LT | Mikrotīkls SIA 特此声明，无线电设备类型 C52iG-5HaxD2HaxD-TC 符合 2014/53/EU 指令。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products |
| LV | Mikrotīkls SIA 特此声明，无线电设备类型 C52iG-5HaxD2HaxD-TC 符合 2014/53/EU 指令。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products |
| MT | Mikrotīkls SIA 特此声明，无线电设备类型 C52iG-5HaxD2HaxD-TC 符合 2014/53/EU 指令。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products |
| NL | Mikrotīkls SIA 特此声明，无线电设备类型 C52iG-5HaxD2HaxD-TC 符合 2014/53/EU 指令。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products |
| NO | Mikrotīkls SIA 特此声明，无线电设备类型 C52iG-5HaxD2HaxD-TC 符合 2014/53/EU 指令。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products |
| PL | Mikrotīkls SIA 特此声明，无线电设备类型 C52iG-5HaxD2HaxD-TC 符合 2014/53/EU 指令。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products |
| PT | Mikrotīkls SIA 特此声明，无线电设备类型 C52iG-5HaxD2HaxD-TC 符合 2014/53/EU 指令。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products |
| RO | Mikrotīkls SIA 特此声明，无线电设备类型 C52iG-5HaxD2HaxD-TC 符合 2014/53/EU 指令。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products |
| SK | Mikrotīkls SIA 特此声明，无线电设备类型 C52iG-5HaxD2HaxD-TC 符合 2014/53/EU 指令。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products |
| SL | Mikrotīkls SIA 特此声明，无线电设备类型 C52iG-5HaxD2HaxD-TC 符合 2014/53/EU 指令。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products |
| SV | Mikrotīkls SIA 特此声明，无线电设备类型 C52iG-5HaxD2HaxD-TC 符合 2014/53/EU 指令。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products |

## WLAN

| 工作频率 / 最大输出功率 | WLAN | 2400-2483.5 MHz / 20dBm |
| --- | --- | --- |
| WLAN | 5150-5250 MHz / 23 dBm | |
| WLAN | 5250-5350 MHz / 20 dBm | |
| WLAN | 5470-5725 MHz / 27 dBm | |
| WLAN | 5725-5850 MHz / 14 dBm | |
| WLAN | 5850-5895 MHz / 14 dBm | |

:::warning
本 MikroTik 设备符合 ETSI 法规规定的最大 TX 功率限制。有关详细信息，请参阅上文的符合性声明。 / Dieses MikroTik-Gerät erfüllt die maximalen Sendeleistungsgrenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben in der Konformitätserklärung. Nähere Informationen finden Sie oben in der Konformitätserklärung / Cet appareil MikroTik respecte les limites de puissance TX maximale via les réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik soddisfa i limiti di potenza massima TX tramite le normative ETSI. Per informazioni più dettagliate consultare la Dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia TX a través de las normas ETSI. Para obtener información más detallada, consulte la Declaración de conformidad anterior / Это устройство MikroTik соответствует ограничениям максимальной мощности передачи согласно правилам ETSI. Для получения более подробной информации см. Декларацию соответствия выше.

在 5150 至 5350 MHz 频段内工作时，本设备的 WLAN 功能仅限室内使用。 / Die WLAN-Funktion dieses Geräts ist nur für die Verwendung in Innenräumen im Frequenzbereich 5150 bis 5350 MHz beschränkt. / La fonction WLAN de cet appareil est limitée à une utilisation en intérieur uniquement lorsqu'il fonctionne dans la gamme de fréquences 5150 à 5350 MHz. / La funzione WLAN per questo dispositivo è limitata all'uso interno solo quando si opera nella gamma di frequenza da 5150 a 5350 MHz. / La función WLAN para este dispositivo está restringida al uso en interiores solo cuando se opera en el rango de frecuencia de 5150 a 5350 MHz. / Функция WLAN для этого устройства ограничена использованием внутри помещения только при работе в диапазоне частот от 5150 до 5350 МГц.
:::

![Table of country codes with a book icon marked with an exclamation mark](/img/6250b391e18aff84.webp)

在 5150 至 5350 MHz 频率范围内工作时，本设备的 WLAN 功能仅限室内使用。
:::

（EN）技术规格 / （DE）技术规格 / （FR）技术规格 / （IT）技术规格 / （ES）技术规格 / （RU）技术规格：

(EN) 产品电源输入选项(DE) 产品电源输入选项(FR) 产品电源输入选项(IT) 产品电源输入选项(ES) 产品电源输入选项(RU) 产品电源输入选项
(EN) 直流适配器输出规格(DE) 直流适配器输出规格(FR) 直流适配器输出规格(IT) 直流适配器输出规格(ES) 直流适配器输出规格(RU) 直流适配器输出规格
(EN) 外壳的 IP 等级(DE) 外壳的 IP 等级(FR) 外壳的 IP 等级(IT) 外壳的 IP 等级(ES) 外壳的 IP 等级(RU) 外壳的 IP 等级
(EN) 工作温度(DE) 工作温度(FR) 工作温度(IT) 工作温度(ES) 工作温度(RU) 工作温度

电压，V
电流，A

DC 插孔（12 - 28 V DC）以太网 PoE 输入（18 - 28 V DC）
24
1.2
IP20
-40°..+50°C
