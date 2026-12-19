---
title: "CCR1016-12S-1S+"
slug: /ccr1016-12s-1s-plus
source: https://manual.mikrotik.com/hardware/ccr1016-12s-1s-plus
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T14:36:35.545Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/ccr1016-12s-1s-plus-7f486b315dad255ab381823498c71164.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![CCR1016-12S-1S+](/img/25a9fbf9585b84ab.webp)

## [CCR1016-12S-1S+](https://mikrotik.com/product/CCR1016-12S-1Splus)

高性能 12 端口 SFP Cloud Core Router，配备 1 个 10G SFP+ 笼口。完整规格和宣传手册请参阅 [CCR1016-12S-1S+ 产品页面](https://mikrotik.com/product/CCR1016-12S-1Splus)。

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，请了解与电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家和地区的法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本设备用于机架安装。开始安装之前，请仔细阅读安装说明。使用错误的硬件或不遵循正确的操作流程，可能导致人员处于危险之中并损坏系统。
- 本产品仅供室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商认可的电源和附件，这些电源和附件可在本产品的原始包装中找到。
- 将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 如果设备发生故障，请断开其电源。最快的方法是拔下电源插座上的电源插头。
- 客户有责任遵守当地国家/地区的法规。所有 MikroTik 设备必须由专业人员安装。

## 快速入门 {#quickstart}

- 将 PC 连接到标有 **MGMT/BOOT** 的端口或第一个以太网端口；
- 将设备连接到电源；
- 将网卡的 IP 设置配置为 `192.168.88.2/24`；
- 应使用网页浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 进行配置。**提供多种配置方式以确保可访问性；**
- 在网页浏览器中打开 `192.168.88.1` 以开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡以查找设备。然后使用 MAC 地址进行连接。用户名为“**admin**”，无密码（或者，对于某些型号，请查看贴纸上的用户密码和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性以及安全更新；
- 设置路由器密码。

## 供电 {#powering}

该设备支持由两个冗余电源供电，每个电源均接受 100-240 V AC 电源输入。可使用其中任意一个，也可同时使用两个。功耗最高为 44 W。

## 扩展槽和端口 {#extension-slots-and-ports}

- 12 个 SFP 插槽
- 1 个 SFP+ 插槽
- micro USB type AB
- RS232 串口
端口 12 支持 Etherboot / Netinstall。随附 1 个 RJ45 SFP 转以太网模块，用于管理连接。

## 安装 {#mounting}

本设备设计用于室内，可使用随附的机架安装件安装至机架式机箱，也可放置在桌面上。若指定用途为机架式机箱，请使用十字螺丝刀将机架挂耳安装到设备两侧：

![Rackmount ear attached to the side of the device with four screws](/img/27bf22aa32ecbced.webp)

- 如图所示，将机架挂耳安装到设备两侧，并拧紧四颗螺钉将其固定到位。
- 将设备放入机架式机箱，对准孔位，使设备顺利安装。
- 拧紧螺钉将其固定到位。
*设备无防水保护。请安装在干燥通风的环境中。* *使用屏蔽 Cat5/6 网线。* *本设备的安装和配置应由具备资质的人员完成。*

## 按钮和跳线 {#buttons-and-jumpers}

**复位按钮**：

- 在启动期间按住此按钮，直到 USER LED 灯开始闪烁，然后松开按钮即可重置 RouterOS 配置。
- 按住 Reset 按钮并给设备上电（等待“USER”LED 闪烁后变为稳定“On”，当“USER”LED 变为“Off”时松开 Reset 按钮）——设备将以 BOOTP 模式启动，使用 [Netinstall](./docs/getting-started/installation-and-upgrade/netinstall/) 重新安装 RouterOS。**Netinstall 过程使用 MGMT/BOOT 以太网端口。** 有关使用 Netinstall 恢复工具的详情，请参阅 RouterOS 文档。

无论使用上述哪种方式，如果在给设备上电之前按下按钮，系统都会加载备份 RouterBOOT 引导程序。若只想加载备份 RouterBOOT 而不进行重置，请在 LED 开始闪烁之前松开按钮。这可用于 RouterBOOT 调试和恢复。

## 规格 {#specifications}

| Parameter | Value |
| --- | --- |
| **Product code** | CCR1016-12S-1S+ |
| **Architecture** | TILE |
| **CPU** | TLR4-01680, 16 cores, 1.2 GHz |
| **Operating system** | RouterOS, license 6 |
| **RAM** | 2 GB |
| **Storage** | 128 MB, NAND |
| **MTBF** | Approximately 200,000 hours at 25 °C |
| **SFP ports** | 12 |
| **SFP+ ports** | 1 |
| **Serial console port** | RJ45 |
| **Memory card** | microSD |
| **Number of AC inputs** | 2 |
| **AC input range** | 100-240 V |
| **Max power consumption** | 47.5 W |
| **Max power consumption without attachments** | 34 W |
| **Cooling type** | 2 fans |
| **Dimensions** | 443 × 197 × 44 mm |
| **Operating temperature** | -20 °C to +60 °C |

有关本产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/CCR1016-12S-1Splus

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。具体的出厂预装版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 安全须知 {#safety-notice}

![Electric shock hazard warning symbol](/img/7ef0e65b341a324c.webp)

触电危险。本设备仅可由经过培训的人员进行维护。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限制要求。这些限制旨在为住宅环境安装提供合理保护，防止有害干扰。

本设备会产生、使用并可能辐射射频能量，如果未按照说明进行安装和使用，可能会对无线电通信造成有害干扰。但是，并不能保证在特定安装中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和打开设备来判断），建议用户尝试通过以下一项或多项措施来纠正干扰：

- 调整接收天线的方向或位置。
- 增大设备与接收器之间的距离。
- 将设备连接到与接收器所连接电路不同的插座上。
- 咨询经销商或有经验的无线电/电视技术人员以寻求帮助。
FCC 警告：任何未经合规负责方明确批准的更改或修改，都可能导致用户无权操作本设备。
本设备符合 FCC 规则第 15 部分的要求。其运行须满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受所收到的任何干扰，包括可能导致意外运行的干扰。
注意：本设备已在周边设备使用屏蔽电缆的条件下进行测试。必须使用屏蔽电缆连接本设备，以确保符合要求。

## Innovation, Science and Economic Development Canada

本设备符合加拿大工业部免许可 RSS 标准。其运行须满足以下两个条件：(1) 本设备不得造成干扰；(2) 本设备必须接受任何干扰，包括可能导致设备意外运行的干扰。
Le présent appareil est conforme aux CNR d'Industrie Canada applicables aux appareils radio exempts de licence. L'exploitation est autorisée aux deux conditions suivantes: (1) l'appareil ne doit pas produire de brouillage, et (2) l'utilisateur de l'appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d'en compromettre le fonctionnement.

该 B 类数字设备符合加拿大 ICES-003 标准。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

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

- 本设备可能不会产生有害干扰，并且。
- 本设备必须接受任何干扰，包括可能因非预期操作而产生的干扰。
制造商：MikroTikls SIA，Unijas iela 2, Riga, LV-1039, Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## CE Declaration of Conformity

制造商：MikroTikls SIA，Unijas iela 2，Riga，Latvia，LV1039。

欧盟符合性声明全文可通过以下网址获取：https://mikrotik.com/products
