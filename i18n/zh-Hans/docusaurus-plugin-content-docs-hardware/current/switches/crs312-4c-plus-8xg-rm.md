---
title: "CRS312-4C+8XG-RM"
slug: /crs312-4c-plus-8xg-rm
source: https://manual.mikrotik.com/hardware/crs312-4c-plus-8xg-rm
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T22:26:40.876Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![CRS312-4C+8XG-RM](/img/10bf7e61d4f4f7e5.jpg)

## [CRS312-4C+8XG-RM](https://mikrotik.com/product/crs312_4c_8xg_rm)

CRS312-4C+8XG 是一款 8 端口千兆以太网交换机，配有四个 10G 以太网 / SFP+ 组合端口。它包含受管交换机的全部基本功能以及更多功能。完整规格和产品手册请参阅 [CRS312-4C+8XG-RM 产品页面](https://mikrotik.com/product/crs312_4c_8xg_rm)。

## 安全警告 {#safety-warnings}

- 在处理任何设备之前，应了解电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家和地区的法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本设备设计用于机架安装。开始安装前请仔细阅读安装说明。使用错误的硬件或未遵循正确的操作步骤，可能导致人员处于危险境地并损坏系统。
- 本产品设计用于室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商认可的电源和配件，这些可在本产品的原包装中找到。
- 将系统连接到电源之前，请阅读安装说明。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的方法是拔下电源插座上的电源插头。
- 客户有责任遵守当地国家和地区的法规，包括在合法频率信道内运行、输出功率、线缆要求以及动态频率选择（DFS）要求。所有 MikroTik 设备必须由专业人员安装。

## 快速入门 {#quickstart}

- 将 PC 连接到任意以太网端口；
- 将设备连接到电源；
- 将网卡的 IP 设置配置为 192.168.88.2/24；
- 可使用网页浏览器中的 WebFig 或“WinBox”配置工具 https://mt.lv/winbox。**提供多种配置方式以确保可访问性；**
- 在网页浏览器中打开 `http://192.168.88.1` 开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡查找设备，然后使用 MAC 地址进行连接。用户名为“**admin**”，无密码（部分型号的用户名和无线密码请查看标签）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 安装 {#mounting}

本设备设计用于室内使用，可使用随附的机架挂耳安装在机架式机箱中，也可放置在桌面上。如果希望将设备放置在平面上，请在路由器底部贴上橡胶脚垫；如果指定用于机架式机箱，请使用十字螺丝刀将机架挂耳安装到设备两侧：

- 将机架耳安装到设备两侧，拧紧四颗螺钉将其固定到位，如图所示。
- 将设备放入机架式机箱，对齐安装孔，使设备能够顺利装入。
- 拧紧螺钉将其固定到位。
![用四颗螺钉固定在设备侧面的机架耳](/img/27bf22aa32ecbced.webp)

本设备的 IP 防护等级为 IPX0。该设备不具备防水污染保护，请确保将设备放置在干燥且通风的环境中。建议为设备使用屏蔽 Cat5/6 线缆。*本设备的安装和配置应由专业人员完成。*

## 配置 {#configuration}

RouterOS 和 SwOS 的完整文档位于 [https://mt.lv/help](https://mt.lv/help)。可以使用网页浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 配置设备。**提供多种配置方式以确保可访问性。**

在网页浏览器中打开 `http://192.168.88.1` 开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡查找设备。然后使用 MAC 地址进行连接。用户名为“**admin**”，没有密码（对于某些型号，请查看贴纸上的用户密码和无线密码）。

设备配有 RJ45 串口，默认设置为 115200 bit/s、8 个数据位、1 个停止位、无奇偶校验。出于恢复目的，可以从网络重新安装设备，请参阅 [Reset button](./hardware/crs312-4c-plus-8xg-rm/#reset-button)。

Marvell Prestera 交换芯片功能在 [Marvell Prestera switch chip features](./docs/bridging-and-switching/marvell-prestera-switch-chip-features/) 手册中进行了描述。

该设备支持引导 RouterOS（用于完整路由和交换功能）或 SwOS（仅用于交换操作）。默认情况下，设备引导进入 RouterOS，但可以按以下方式切换到另一操作系统：

- 从 SwOS 切换：进入 **System** 菜单，点击页面底部的“**Boot RouterOS**”按钮。
- 从 RouterOS 切换：打开 **System → RouterBOARD → Settings**，选择 **Boot OS**。

也可以使用串口控制台菜单选择操作系统并配置其他引导选项。

## 供电 {#powering}

设备可通过两个交流输入中的任意一个供电，输入电压范围为 AC ⏦ 100-240 V。双电源设计可提供冗余，配有 IEC 电源接口。
最大负载下的功耗可达 60 W。

## 规格 {#specifications}

| **Product Code** | CRS312‑4C+8XG‑RM |
| --- | --- |
| **CPU** | QCA9531, 650 MHz |
| **CPU Architecture** | MIPSBE |
| **CPU Core Count** | 1 |
| **Switch Chip Model** | 98DX8212 |
| **RAM** | 64 MB |
| **Storage** | 16 MB Flash |
| **10/100 Ethernet (RJ45)** | 1 |
| **1G/2.5G/5G/10G Ethernet (RJ45)** | 8 |
| **10G Combo (RJ45/SFP+) Ports** | 4 |
| **USB Type‑A Port** | 1 |
| **Serial Console (RJ45)** | 1 |
| **Operating System** | RouterOS v7 / SwOS (License 5) |
| **Operating Temperature** | ‑30 °C to +70 °C |
| **Case Dimensions** | 443 × 183 × 44 mm |

## Combo 接口 {#combo-interface}

四个 Combo 接口各有两个物理连接器，同一时间只能使用其中一个。这些端口在 RouterOS 中会自动显示为 combo 1-4。可在 RouterOS 软件的 ethernet 菜单中选择要使用的物理端口。若保留默认值“auto”，且 F 和 T 均插入线缆，则优先使用 SFP。例如，若在 1T 端口插入以太网线缆、在 1F 端口插入 SFP 模块，则需在 RouterOS 中选择使用哪一个。在 RouterOS GUI 中双击相应的 combo 接口，即可查看当前使用的是哪个插槽。

## Reset 按钮 {#reset-button}

- 要重置配置，请断开设备电源，按住 Reset 按钮，待 USER（USR）LED 开始闪烁时松开。
- 要加载备份引导程序，请在通电前按住 Reset 按钮，3 秒后松开。
- 要启动 Netinstall 过程（以 BOOTP 模式引导设备以重新安装 RouterOS），请按住 Reset 按钮，为设备通电，等待 USER（USR）LED 闪烁后变为常亮；当 USR LED 熄灭时，松开 Reset 按钮。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装包含随设备附带的以下配件：

- K-57 机架安装机箱的固定套件。
- AC ⏦ EU/US 电源线，D03+QT3 H05VV-F 3x0.75 mm2 1.83 m RoHS。
- 1U 机架安装支架组件，白色，2 个。
请访问 wiki 页面查看 MikroTik SFP 模块兼容性表：MikroTik 有线接口兼容性。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。
