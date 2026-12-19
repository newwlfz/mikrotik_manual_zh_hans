---
title: "CCR1036-12G-4S-series"
slug: /ccr1036-12g-4s-series
source: https://manual.mikrotik.com/hardware/ccr1036-12g-4s-series
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T14:36:35.545Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/ccr1036-12g-4s-series-45294314584f5b1c636144d26416bd5c.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![CCR1036-12G-4S front panel](/img/c32ff1f634231ccf.webp) ![Front of the CCR1036-12G-4S rackmount router with SFP and Ethernet ports](/img/482edcd169674774.webp)

:::info[本文涵盖]

- **[CCR1036-12G-4S-EM](https://mikrotik.com/product/CCR1036-12G-4S-EM)**
- **[CCR1036-12G-4S](https://mikrotik.com/product/CCR1036-12G-4S-149)**
:::

CCR1036-12G-4S 是一款工业级路由器，配备 36 核 CPU，采用 1U 机架式机箱，提供 12 个千兆以太网端口、4 个 SFP 端口、1 个串行控制台端口、1 个 USB 端口和双冗余电源。在每秒需要处理数百万个数据包的网络中部署使用。

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，应了解电气电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应按照所有国家法律法规进行处理。
- 设备的安装必须符合当地和国家的电气规范。
- 本设备适用于安装在机架中。开始安装前请仔细阅读安装说明。使用错误的硬件或未遵循正确的操作步骤，可能导致人员处于危险境地并对系统造成损坏。
- 本产品适用于室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商认可的电源和配件，这些电源和配件可在本产品的原包装中找到。
- 将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 如果设备发生故障，请断开其电源。最快的方法是拔下电源插座上的电源插头。
- 客户有责任遵守当地国家的法规。所有 MikroTik 设备必须由专业人员进行安装。
- 本产品为 A 类产品。在住宅环境中，本产品可能产生无线电干扰，在这种情况下，用户可能需要采取适当的措施。

## 快速入门 {#quickstart}

- 将 PC 连接到标有 **MGMT/BOOT** 的端口或第一个以太网端口；
- 将设备连接到电源；
- 将网卡的 IP 设置配置为 `192.168.88.2/24`；
- 使用网页浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 进行配置。**提供多种配置方式以确保可访问性；**
- 在网页浏览器中打开 `192.168.88.1` 开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡查找设备。然后使用 MAC 地址进行连接。用户名为“**admin**”，没有密码（对于某些型号，请查看贴纸上的用户和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 供电 {#powering}

该设备支持通过两个冗余电源供电，每个电源均接受 100-240 V AC 电源输入。可以单独使用其中一个，也可以同时使用两个。功耗最高为 60 W。

## 扩展槽和端口 {#extension-slots-and-ports}

- 12 个 10/100/1000 以太网端口
- 4 个 SFP 笼
- USB 2.0 type A
- 1 个 M.2 插槽，类型 PCIe x4
- RJ45 控制台端口
端口 ETH12 支持 Etherboot / Netinstall。

推荐使用 M.2 PCIe NVMe 2280mm M key SSD 硬盘，容量最高 1TB。

## 安装 {#mounting}

该设备专为室内使用而设计，可使用随附的机架安装配件安装在机架式机箱中，也可以放置在桌面上。如果指定用途是安装在机架式机箱中，请使用十字螺丝刀将机架挂耳固定到设备两侧：

![Rackmount ear attached to the side of the device with four screws](/img/27bf22aa32ecbced.webp)

- 将机架挂耳安装到设备两侧，并拧紧四颗螺钉将其固定到位，如图所示。
- 将设备放入机架式机箱，对准孔位，使设备能够顺利安装。
- 拧紧螺钉将其固定到位。
*设备不具备防水污染保护。请将其安装在干燥且通风的环境中。* *请使用屏蔽 Cat5/6 线缆。* *该设备的安装和配置应由具备资质的人员完成。*

## 按钮和跳线 {#buttons-and-jumpers}

**Reset 按钮**：

- 在启动过程中按住该按钮，直到 USER LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置。
- 按住 Reset 按钮并给设备上电（等待“USER”LED 闪烁后变为稳定“On”，当“USER”LED 为“Off”时松开 Reset 按钮）——设备将以 BOOTP 模式启动，使用 [Netinstall](./docs/getting-started/installation-and-upgrade/netinstall/) 重新安装 RouterOS。**Netinstall 过程使用 MGMT/BOOT 以太网端口。** 有关使用 Netinstall 恢复工具的说明，请参阅 RouterOS 文档。

无论使用上述哪种方式，只要在设备通电前按下按钮，系统就会加载备份 RouterBOOT 引导程序。若只需加载备份 RouterBOOT 而不重置配置，请在 LED 开始闪烁前松开按钮。这对于 RouterBOOT 调试和恢复很有用。

Mode 按钮默认不起作用，但可在菜单 /system routerboard mode-button 中将其指定为任意脚本。

## LEDs

设备有四个 LED 灯。PWR1/2 指示当前使用的电源。FAULT 指示散热风扇出现问题。USER 可在软件中配置。

## 规格 {#specifications}

| Parameter | Value |
| --- | --- |
| **Product code** | CCR1036-12G-4S / CCR1036-12G-4S-EM |
| **Architecture** | TILE |
| **CPU** | TLR4-03680, 36 cores, 1.2 GHz |
| **Operating system** | RouterOS, license 6 |
| **RAM** | 4 GB (CCR1036-12G-4S), 8 GB (CCR1036-12G-4S-EM) |
| **Storage** | 1 GB, NAND |
| **MTBF** | Approximately 200,000 hours at 25 °C |
| **10/100/1000 Ethernet ports** | 12 |
| **SFP ports** | 4 |
| **Serial console port** | RJ45 |
| **USB ports** | 1 (type A) |
| **Number of AC inputs** | 2 |
| **AC input range** | 100-240 V |
| **Max power consumption** | 60 W |
| **Cooling type** | 2 fans |
| **Dimensions** | 443 × 193 × 44 mm |
| **Operating temperature** | -20 °C to +60 °C |

有关该产品的更多信息、规格和图片，请访问网页：https://mikrotik.com/product/CCR1036-12G-4S-EM

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

![Electric shock hazard warning symbol](/img/7ef0e65b341a324c.webp)

安全提示
存在触电危险。本设备仅可由经过培训的专业人员维护。本设备为 A 类设备，在住宅无线电设备附近运行可能会造成无线电干扰。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境提供合理保护，防止有害干扰。

本设备产生、使用并可辐射射频能量，如未按说明书安装和使用，可能对无线电通信造成有害干扰。在居住区使用本设备很可能造成有害干扰，在此情况下，用户需自行承担费用纠正干扰。

FCC 警告：任何未经合规责任方明确批准的更改或修改都可能使用户丧失操作本设备的权限。
本设备符合 FCC 规则第 15 部分的规定。操作需满足以下两个条件：(1) 本设备不得产生有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致非预期操作的干扰。
注意：本设备已在外部设备接入屏蔽电缆的情况下进行测试。为确保合规，本设备必须使用屏蔽电缆。

## Innovation, Science and Economic Development Canada

本设备符合加拿大工业部免许可 RSS 标准。操作需满足以下两个条件：(1) 本设备不得产生干扰；(2) 本设备必须接受任何干扰，包括可能导致设备非预期操作的干扰。
本设备符合加拿大工业部适用于免许可无线电设备的 CNR 标准。允许在以下两个条件下使用：(1) 设备不得产生干扰；(2) 用户必须接受设备受到的任何无线电干扰，即使该干扰可能导致设备无法正常运行。

本 A 类数字设备符合加拿大 ICES-003。

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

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

- 本设备可能不会造成有害干扰，且
- 本设备必须接受任何干扰，包括可能导致其非预期运行的干扰。
制造商：MikroTikls SIA, Unijas iela 2, Riga, LV-1039, Latvia.

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## CE Declaration of Conformity

制造商：MikroTikls SIA，Unijas iela 2，Riga，Latvia，LV1039。

欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products
