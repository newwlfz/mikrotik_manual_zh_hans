---
title: "CCR1072-1G-8S+"
slug: /ccr1072-1g-8s-plus
source: https://manual.mikrotik.com/hardware/ccr1072-1g-8s-plus
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T14:36:35.545Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/ccr1072-1g-8s-plus-5e1d10c5dc34b805a51c42004d4d9f6d.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![CCR1072-1G-8S+](/img/ddd559ea1f682111.webp)

## [CCR1072-1G-8S+](https://mikrotik.com/product/CCR1072-1G-8Splus)

CCR1072-1G-8S+ 是一款高性能多核路由器，配备 8 个 SFP+ 笼式接口。各端口直接连接到 Tilera 72 核 CPU，并配有 16 GB 内置 ECC RAM 提供辅助。完整规格和宣传手册请参阅 [CCR1072-1G-8S+ 产品页面](https://mikrotik.com/product/CCR1072-1G-8Splus)。

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，请了解电气电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应按照所有国家法律法规执行。
- 设备的安装必须符合当地和国家的电气规范。
- 本设备设计用于机架安装。开始安装前请仔细阅读安装说明。未使用正确的硬件或未遵循正确的操作流程，可能导致人员处于危险状况并造成系统损坏。
- 本产品设计用于室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商认可且可在本产品原包装中找到的电源和配件。
- 将系统连接到电源之前，请先阅读安装说明。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备出现故障时，请断开其电源。最快的方法是拔下电源插座上的电源插头。
- 客户有责任遵守当地国家法规。所有 MikroTik 设备必须由专业人员安装。
- 本产品为 A 类产品。在居住环境中，本产品可能造成无线电干扰，此时用户可能需要采取适当的措施。

## 快速入门 {#quickstart}

- 将 PC 连接到标有 **MGMT/BOOT** 的端口或第一个以太网端口；
- 将设备连接到电源；
- 将网卡的 IP 设置配置为 `192.168.88.2/24`；
- 配置应使用 Web 浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 完成。**提供多种配置方式以确保可访问性；**
- 在 Web 浏览器中打开 `192.168.88.1` 开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡查找设备。然后使用 MAC 地址进行连接。用户名为“**admin**”，密码为空（对于某些型号，请查看贴纸上的用户和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 安装 {#mounting}

该设备设计用于室内，可使用随附的机架安装件安装在机架式机箱中，也可放置在桌面上。如果指定用途为机架式机箱，请使用十字螺丝刀将机架安装耳连接到设备两侧：

- 将机架安装耳连接到设备两侧，并拧紧四颗螺丝将其固定到位，如右侧图片所示；
- 将设备放入机架式机箱，对准孔位，使设备顺利装入；
- 拧紧螺丝将其固定到位。

![Rackmount ear attached to the side of the device with four screws](/img/27bf22aa32ecbced.webp)

该设备不具备防水污染保护。请将其安装在干燥且通风的环境中。使用 Cat6 线缆。
*该设备的安装和配置应由具备资质的人员完成。*

## 供电 {#powering}

该设备配有两个可拆卸（支持热插拔）电源模块，交流输入 **⏦** 110-240V（2.5 A），采用标准 IEC 兼容插座，最大功耗为 125 W。

## 配置 {#configuration}

登录后，建议在 QuickSet 菜单中点击“Check for updates”按钮，因为将 RouterOS 软件更新到最新版本可确保最佳性能和稳定性。对于无线型号，请确保已选择设备使用所在的国家/地区，以符合当地法规。
除本文档所述内容外，RouterOS 还包含许多配置选项。建议从此处开始熟悉各种可能：https://mt.lv/help 如果无法建立 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自 Internet 端口的所有访问均被阻止）。
出于恢复目的，可以引导设备以进行重新安装，请参阅[复位按钮](./hardware/ccr1072-1g-8s-plus/#reset-button)。

## 扩展槽和端口 {#extension-slots-and-ports}

- 2 个 M.2 插槽，可接受 80mm Key-M x4 PCIe 2.0 模块。M.2 插槽位于设备内部的 PCB 板上。要接触这些插槽，请拧下路由器背面的上盖螺丝，然后向上抬起并朝外拉动，上盖即可滑脱。
- microSD 卡插槽。
- 用于私钥存储的 Smart Card 插槽。
- 1 个千兆以太网端口。
- 8 个 SFP+ 端口，用于 10 千兆连接。
- USB A 型插槽。
- microUSB AB 型插槽。
- 自动风扇转速控制。
CCR1072 具有连接到两个 M.2 插槽的 PCIe Gen 2.0 x4 连接。推荐使用容量最高为 1TB 的 NVMe M.2 2280mm M key SSD 磁盘。

## Reset 按钮 {#reset-button}

**Reset 按钮**：

- 在启动过程中按住此按钮，直到 USER LED 指示灯开始闪烁，然后松开按钮以重置 RouterOS 配置。
- 按住 Reset 按钮并给设备上电（等待“USER”LED 闪烁后变为稳定“On”，当“USER”LED 变为“Off”时松开 Reset 按钮）——设备将以 BOOTP 模式启动，使用 [Netinstall](./docs/getting-started/installation-and-upgrade/netinstall/) 重新安装 RouterOS。**Netinstall 过程使用 MGMT/BOOT 以太网端口。** 有关使用 Netinstall 恢复工具的说明，请参阅 RouterOS 文档。

无论使用上述哪种方式，如果在设备上电前按住按钮，系统将加载备份 RouterBOOT 引导程序。若只需加载备份 RouterBOOT 而不重置配置，请在 LED 开始闪烁前松开按钮。这适用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装包含随设备附带的以下配件：

- EU/US AC **⏦** 电源线，D03+QT3 H05VV-F 3x0.75 mm 2 1.83 m RoHS。
- 用于机架式机箱 K-10 R2 的固定套件。
- Rackmount Case x72 侧支架。
请参阅 [MikroTik SFP 模块兼容性表](./docs/wired-connections/mikrotik-wired-interface-compatibility/)。

## 规格 {#specifications}

有关该产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/CCR1072-1G-8Splus

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统未经过测试。

![Electric shock hazard warning symbol](/img/7ef0e65b341a324c.webp)

安全须知
存在触电危险。本设备只能由经过培训的人员进行维护。本设备为 A 类设备，在住宅无线电设备附近操作可能会造成无线电干扰。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

![Included parts: screw and feet kit K10, rackmount ears and two IEC cords](/img/b412fabac7661e64.webp)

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

## CE Declaration of Conformity

制造商：MikroTikls SIA，Unijas iela 2，Riga，Latvia，LV1039。

欧盟符合性声明的全文见以下网址：https://mikrotik.com/products
