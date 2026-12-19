---
title: "CCR2004-1G-12S+2XS"
slug: /ccr2004-1g-12s-plus-2xs
source: https://manual.mikrotik.com/hardware/ccr2004-1g-12s-plus-2xs
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T14:36:35.545Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/ccr2004-1g-12s-plus-2xs-36704d1a98cc36a878dee14427dc2b2c.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![CCR2004-1G-12S+2XS](/img/bead24a85a32f96a.jpg)

## [CCR2004-1G-12S+2XS](https://mikrotik.com/product/ccr2004_1g_12s_2xs)

CCR2004-1G-12S+2XS 是一款高性能多核路由器，配备 12 个 10G SFP+ 端口和 2 个 25G SFP28 端口。完整规格和产品手册请参阅 [CCR2004-1G-12S+2XS 产品页面](https://mikrotik.com/product/ccr2004_1g_12s_2xs)。

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，请了解与电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应按照所有国家和地区的法律法规执行。
- 设备的安装必须符合当地和国家的电气规范。
- 本设备适用于机架安装。开始安装前，请仔细阅读安装说明。使用错误的硬件或不遵循正确的操作步骤可能导致人员处于危险境地并损坏系统。
- 本产品适用于室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商批准的电源和附件，这些电源和附件可在本产品的原始包装中找到。
- 将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，并自行承担操作风险！
- 设备发生故障时，请断开电源。最快的方法是拔下电源插座上的电源插头。
- 客户有责任遵守当地国家/地区的规定，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 设备均必须由专业人员安装。

## 快速入门 {#quickstart}

- 将 PC 连接到标有 **MGMT/BOOT** 的端口或第一个以太网端口；
- 将设备连接到电源；
- 将网卡的 IP 设置配置为 `192.168.88.2/24`；
- 配置应通过网页浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 完成。**提供多种配置方法以确保可访问性；**
- 在网页浏览器中打开 `192.168.88.1` 开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡查找设备。然后使用 MAC 地址进行连接。用户名为“**admin**”，没有密码（某些型号可在贴纸上查看用户密码和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 设置路由器的密码。

## 供电 {#powering}

设备配备双集成电源模块 AC **⏦** 110-240V（5 A），采用标准 IEC 兼容插座，最大功耗为 32 W，加装附件时为 49 W。

## 配置 {#configuration}

Ethernet 端口 1 具有默认 IP 地址用于连接：192.168.88.1。用户名为 admin，且没有密码。设备默认未应用任何其他配置，请设置 WAN IP 地址、用户密码并更新设备。RouterOS 除本文档所述内容外还包含许多配置选项。建议从此处开始熟悉各种可能性：https://mt.lv/help 如果无法通过 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧通过设备的 MAC 地址进行连接
出于恢复目的，可以启动设备进行重新安装，详情请参阅 [Reset button](./hardware/ccr2004-1g-12s-plus-2xs/#reset-button)。

## 规格 {#specifications}

RAM 容量说明：RouterOS v6 支持 1792MB ECC；如需充分利用内存，请使用 RouterOS v7 4GB ECC。

## Reset 按钮 {#reset-button}

**Reset 按钮**：

- 在启动过程中按住此按钮，直到 USER LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置。
- 按住 Reset 按钮并为设备通电（等待“USER”LED 闪烁后变为稳定“On”，当“USER”LED 变为“Off”时松开 Reset 按钮）——设备将以 BOOTP 模式启动，使用 [Netinstall](./docs/getting-started/installation-and-upgrade/netinstall/) 重新安装 RouterOS。**Netinstall 过程使用 MGMT/BOOT 以太网端口。** 有关使用 Netinstall 恢复工具的详情，请参阅 RouterOS 文档。

无论使用上述哪种方式，只要在设备通电之前按下按钮，系统就会加载备份 RouterBOOT 引导程序。若只想加载备份 RouterBOOT 而不进行重置，请在 LED 开始闪烁之前松开按钮。这适用于 RouterBOOT 调试和恢复。

## 安装 {#mounting}

该设备设计用于室内，可使用随附的机架安装配件安装在机架式机箱中，也可放置在桌面上。如果指定用途为机架式机箱，请使用十字螺丝刀将机架耳片安装到设备两侧：

![Rackmount ear attached to the side of the device with four screws](/img/27bf22aa32ecbced.webp)

- 将机架耳片安装到设备两侧，拧紧四颗螺丝将其固定到位，如右图所示；
- 将设备放入机架式机箱，对准孔位以便设备方便地装入；
- 拧紧螺丝将其固定到位。
该设备不具备防水污染保护。请将其安装在干燥且通风的环境中。使用 Cat6 线缆。

## 随附部件 {#included-parts}

![Included parts: two IEC cords, screw and feet kit K10 and white rackmount bracket](/img/aafebedcbac062e8.webp)

## 操作系统支持 {#operating-system-support}

设备支持 RouterOS v7 及以上版本。具体的出厂预装版本列于 `/system resource` 中。其他操作系统未经测试。

![Electric shock hazard warning symbol](/img/9451b2eb2e7bf01c.webp)

## 安全须知 {#safety-notice}

触电危险。本设备仅可由经过培训的人员维修。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。

本设备会产生、使用并可能辐射射频能量，如果未按照说明进行安装和使用，可能会对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和打开设备来判断），建议用户尝试通过以下一项或多项措施来纠正干扰：

- 重新调整接收天线的方向或位置。
- 增大设备与接收器之间的距离。
- 将设备连接到与接收器所接电路不同的插座上。
- 向经销商或有经验的无线电/电视技术人员咨询。
FCC 警告：任何未经合规责任方明确批准的更改或修改，都可能导致用户失去操作本设备的权限。
本设备符合 FCC 规则第 15 部分的规定。其运行需满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受收到的任何干扰，包括可能导致意外运行的干扰。
注意：本设备已使用屏蔽线缆连接外围设备进行测试。为确保合规，必须使用屏蔽线缆连接本设备。

## Innovation, Science and Economic Development Canada

本设备符合加拿大工业部免许可 RSS 标准。其运行需满足以下两个条件：(1) 本设备不得造成干扰；(2) 本设备必须接受任何干扰，包括可能导致设备意外运行的干扰。
本设备符合加拿大工业部适用于免许可无线电设备的相关 CNR 要求。其使用须满足以下两个条件：(1) 设备不得产生干扰；(2) 用户必须接受设备所承受的任何无线电干扰，即使该干扰可能影响设备的正常运行。

本 B 类数字设备符合加拿大 ICES-003 标准。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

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

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products
