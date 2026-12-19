---
title: "CRS354-48P-4S+2Q+RM"
slug: /crs354-48p-4s-plus-2q-plus-rm
source: https://manual.mikrotik.com/hardware/crs354-48p-4s-plus-2q-plus-rm
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T22:55:06.597Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![CRS354-48P-4S+2Q+RM](/img/e66c7c05186d738d.jpg)

CRS354 是一款网络交换机，配备 48 个支持 PoE 输出的千兆端口，可为设备供电，另有 4 个 10G SFP+ 端口和 2 个 40G QSFP+ 端口。该设备可直接用作交换机。完整规格和手册请参阅 [CRS354-48P-4S+2Q+RM 产品页面](https://mikrotik.com/product/crs354_48p_4s_2q_rm)。

## 安全警告 {#safety-warnings}

在对任何设备进行操作之前，请先了解电气电路相关的危险，并熟悉防止事故的标准做法。
本产品的最终处置应按照所有国家法律法规执行。
设备的安装必须符合当地和国家的电气规范。
本设备用于安装在机架中。开始安装之前，请仔细阅读安装说明。未使用正确的硬件或未遵循正确的步骤，可能导致人员处于危险境地并造成系统损坏。
本产品用于室内安装。请使本产品远离水、火、潮湿或高温环境。
仅使用制造商认可的电源和附件，可在本产品的原包装中找到。
连接系统电源之前，请先阅读安装说明。
无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，风险自负！
设备发生故障时，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 设备必须由专业人员安装。

## 快速入门 {#quickstart}

该设备上的所有接口均已切换。

- 将 PC 连接到任意以太网端口；
- 将设备连接到电源；
- 将网卡的 IP 设置配置为 192.168.88.2/24；
- 在网页浏览器中使用 WebFig，或使用“WinBox”配置工具 https://mt.lv/winbox。**提供多种配置方式以确保可访问性；**
- 在网页浏览器中打开 http://192.168.88.1 开始设置。如果该 IP 地址不可用，请使用 WinBox 并选择“Neighbors”选项卡查找设备。然后使用 MAC 地址连接。用户名为“admin”，没有密码（或者，对于某些型号，请查看标签上的用户和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 安装 {#mounting}

该设备设计用于室内，可使用随附的机架安装件安装在机柜中，也可以放置在桌面上。如果指定用途为机柜安装，请使用十字螺丝刀将机架耳安装到设备两侧以及设备背面的两侧：

- 将支架安装到右前侧。
- 安装右后侧支架。
- 将支架安装到左前侧。
- 安装左后侧支架。
- 将长支架安装到机架上，并通过孔位安装设备，使其便于使用。
- 如有需要，安装线缆管理支架。
![CCR2216 机架安装六个步骤：前耳、后部理线支架以及设备安装到机架中](/img/97fa6fa4cd1f427d.webp)

请确保将设备放置在干燥、通风的环境中。防护等级为 IP20。
建议设备使用 Cat6 网线。
本设备的安装和配置应由合格人员完成。

## 供电 {#powering}

设备支持 100 – 240 V AC ⏦ 输入供电。
额定电压 53 V。
额定电流 13.5 A。
该设备在最大负载下的功耗最高为 85 W。连接附件时可达 800 W。

## 电源输出 {#power-output}

该设备支持从 Ethernet 1 - 48 端口输出 PoE 802.3af/at，可为支持通过以太网供电的 MikroTik 设备供电。
每端口输出（53V 输出）570 mA
每端口输出（26V 输出）1000 mA
总输出功率 700 W
总输出：26 V 时 27 A，或 53 V 时 13.2 A。

## 配置 {#configuration}

RouterOS 和 SwOS 的完整文档位于：https://mt.lv/help 可以使用 WebFig 在网页浏览器中配置设备，或使用 “WinBox” 配置工具 https://mt.lv/winbox。**提供多种配置方式，以确保均可访问。**
**开始设置时，在网页浏览器中打开 http://192.168.88.1 即可进入设置。如果该 IP 地址不可用，请使用 WinBox 并选择 “Neighbors” 选项卡查找设备。然后使用 MAC 地址进行连接。用户名为 “admin”，没有密码（部分型号的用户密码和无线密码请查看标签上的标注）。
设备配备 RJ45 串行端口，默认设置为 115200 bit/s、8 个数据位、1 个停止位、无奇偶校验。为便于恢复，可以通过网络重新安装设备，请参阅 Reset button。

Marvell Prestera 交换芯片功能用户手册

该设备支持启动 RouterOS（用于完整的路由和交换功能）或 SwOS（仅用于交换操作）。设备默认启动进入 RouterOS，但可以按如下方式切换到另一操作系统：

- 从 SwOS：进入 System 菜单，然后单击页面底部的 Boot RouterOS 按钮。
- 从 RouterOS：打开 System → RouterBOARD → Settings 并选择 Boot OS。
也可以使用串口控制台菜单选择操作系统并配置其他启动选项。

## Reset 按钮 {#reset-button}

RouterBOOT 复位按钮具有以下功能。按住按钮并接通电源，然后：

- 在启动过程中按住此按钮，直到 USR LED 指示灯开始闪烁，然后松开按钮以重置 RouterOS 配置。
- 按住 Reset 按钮并为设备上电（等待“USR” LED 先闪烁，然后稳定为“On”，当“USR” LED 变为“Off”时松开 Reset 按钮）——设备将进入 bootp 模式启动，以便使用 Netinstall 重新安装 RouterOS。**MGMT 以太网端口用于 Netinstall 过程。** 有关使用 Netinstall 恢复工具的详细信息，请参阅 RouterOS 文档。
无论使用上述哪个选项，如果在为设备通电之前按下按钮，系统将加载备用 RouterBOOT 引导程序。要在不重置的情况下仅加载备用 RouterBOOT，请在 LED 开始闪烁之前松开按钮。这对于 RouterBOOT 调试和恢复很有用。

## 扩展槽和端口 {#extension-slots-and-ports}

| **Product Code** | CRS354-48P-4S+2Q+RM |
| --- | --- |
| **CPU** | QCA9531, 650 MHz |
| **CPU Architecture** | MIPSBE |
| **CPU Core Count** | 1 |
| **Switch Chip Model** | 98DX3257 |
| **RAM** | 128 MB |
| **Storage** | 32 MB Flash |
| **1G Ethernet (RJ45)** | 48 |
| **10G SFP+ Ports** | 4 |
| **40G QSFP+ Ports** | 2 |
| **Serial Console (RJ45)** | 1 |
| **Operating System** | RouterOS v7 (license level 5) / SwitchOS (Dual boot) |
| **Operating Temperature** | -20 °C to +60 °C |
| **Case Dimensions** | 443 × 382 × 44 mm |
| **PoE-Out Support** | 802.3af/at, Passive PoE on all 48 Ethernet ports |

请访问帮助页面，查看 MikroTik SFP 模块兼容性与配置表：MikroTik 有线接口兼容性

## 配件 {#accessories}

包装中包含设备随附的以下配件：

![CRS354-48P-4S+2Q+RM accessories: IEC cord, cable management brackets, rackmount ears and support ears, K-48 fastening set](/img/1b280d2928a433ba.webp)

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。
