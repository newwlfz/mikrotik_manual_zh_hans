---
title: "CCR1009-7G-1C-1S+PC"
slug: /ccr1009-7g-1c-1s-plus-pc
source: https://manual.mikrotik.com/hardware/ccr1009-7g-1c-1s-plus-pc
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T14:36:35.545Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/ccr1009-7g-1c-1s-plus-pc-ed98937b23077d285692bac9871f89e7.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![CCR1009-7G-1C-1S+PC](/img/e9685d2eef55d87f.webp)

## [CCR1009-7G-1C-1S+PC](https://mikrotik.com/product/CCR1009-7G-1C-1SplusPC)

Cloud Core Router —— 完全独立的以太网端口，每个端口都直接连接到 CPU。完整规格和产品手册请参阅 [CCR1009-7G-1C-1S+PC 产品页面](https://mikrotik.com/product/CCR1009-7G-1C-1SplusPC)。

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，应了解电气电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家和地区的法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本设备设计用于机架安装。开始安装前请仔细阅读安装说明。未使用正确的硬件或未遵循正确的操作步骤，可能导致人员处于危险状况并损坏系统。
- 本产品设计用于室内安装。请使本产品远离水、火、潮湿和高温环境。
- 仅使用制造商批准且可在本产品原包装中找到的电源和配件。
- 在将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的断开方式是从电源插座中拔出电源插头。
- 遵守当地国家法规是客户的责任。所有 MikroTik 设备必须由专业人员进行安装。
- 本产品为 A 类产品。在住宅环境中，本产品可能造成无线电干扰，此时用户可能需要采取适当的措施。

## 快速入门 {#quickstart}

- 将 PC 连接到标有 **MGMT/BOOT** 的端口或第一个以太网端口；
- 将设备连接到电源；
- 将网卡的 IP 设置配置为 `192.168.88.2/24`；
- 应使用网页浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 进行配置。**提供多种配置方式以确保可访问性；**
- 在网页浏览器中打开 `192.168.88.1` 以开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡来查找设备。然后使用 MAC 地址进行连接。用户名为“**admin**”，没有密码（对于某些型号，请查看贴纸上的用户密码和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 设置路由器的密码。

## Reset 按钮 {#reset-button}

**复位按钮**：

- 在启动过程中按住此按钮，直到 USER LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置。
- 按住复位按钮并给设备上电（等待“USER”LED 闪烁后变为稳定“On”，当“USER”LED 变为“Off”时松开复位按钮）— 设备将以 BOOTP 模式启动，使用 [Netinstall](./docs/getting-started/installation-and-upgrade/netinstall/) 重新安装 RouterOS。**Netinstall 过程使用 MGMT/BOOT 以太网端口。** 关于使用 Netinstall 恢复工具的详情，请参阅 RouterOS 文档。

无论采用以上哪种方式，如果在设备上电前按住按钮，系统都会加载备份 RouterBOOT 引导程序。若只需加载备份 RouterBOOT 而不进行重置，请在 LED 开始闪烁前松开按钮。该功能适用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

- EU/US 电源线，D03+QT3 H05VV-F 3x0.75 mm2 1.83 m RoHS。
- 电源适配器 24VDC **⎓** 2.5 A 60 W 80% VI 121x54x33，线缆 1.2 m，插头 2.1 mm。
- USB A 母头转 Micro B 线缆
- 适用于 CRS110 机箱的机架安装套件。
请参阅 [MikroTik SFP 模块兼容性表](./docs/wired-connections/mikrotik-wired-interface-compatibility/)。

SFP 模块在使用时可能变得非常烫，拔出时请务必小心，请参阅 SFP 模块通用使用指南：

[S+RJ10 general guidance](./docs/hardware/s-plus-rj10-general-guidance/)

## 规格 {#specifications}

有关本产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/CCR1009-7G-1C-1SplusPC

## 操作系统支持 {#operating-system-support}

设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统未经测试。

![Electric shock hazard warning symbol](/img/9451b2eb2e7bf01c.webp)

## 安全须知 {#safety-notice}

触电危险。本设备仅限经过培训的人员进行维护。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境提供合理保护，防止有害干扰。

本设备产生、使用并可辐射射频能量，如未按说明书安装和使用，可能对无线电通信造成有害干扰。在居住区使用本设备很可能造成有害干扰，在此情况下，用户需自行承担费用纠正干扰。

FCC 警告：未经合规责任方明确批准的任何更改或修改，均可能导致用户无权操作本设备。
本设备符合 FCC 规则第 15 部分。操作须满足以下两个条件：(1) 本设备不得产生有害干扰；(2) 本设备必须接受接收到的任何干扰，包括可能导致非预期操作的干扰。
注意：本设备已使用外围设备的屏蔽电缆进行测试。本设备必须使用屏蔽电缆，以确保合规。

## Innovation, Science and Economic Development Canada

本设备符合加拿大工业部免许可 RSS 标准。操作须满足以下两个条件：(1) 本设备不得产生干扰；(2) 本设备必须接受任何干扰，包括可能导致设备非预期操作的干扰。
Le présent appareil est conforme aux CNR d'Industrie Canada applicables aux appareils radio exempts de licence. L'exploitation est autorisée aux deux conditions suivantes: (1) l'appareil ne doit pas produire de brouillage, et (2) l'utilisateur de l'appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d'en compromettre le fonctionnement.

本 A 类数字设备符合加拿大 ICES-003。

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

## UKCA Marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

![EAC conformity mark](/img/984ad54320693690.webp)

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу.

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

## Norma Oficial Mexicana

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

本设备的运行须满足以下两个条件：

- 本设备或装置可能不会产生有害干扰，并且。
- 本设备必须接受任何干扰，包括可能导致其非预期运行的干扰。
制造商：MikroTikls SIA，Unijas iela 2, Riga, LV-1039, Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## CE Declaration of Conformity

制造商：MikroTikls SIA，Unijas iela 2，Riga，Latvia，LV1039。

欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products
