---
title: "CRS326-24G-2S+RM"
slug: /crs326-24g-2s-plus-rm
source: https://manual.mikrotik.com/hardware/crs326-24g-2s-plus-rm
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T22:26:40.876Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![CRS326-24G-2S+RM](/img/27adf03c426b9867.jpg)

## [CRS326-24G-2S+RM](https://mikrotik.com/product/CRS326-24G-2SplusRM)

配备 24 个千兆端口和 2 个 SFP+ 笼的交换机，采用 1U 机架式机箱，支持双启动（RouterOS 或 SwOS）。完整规格和宣传册请参阅 [CRS326-24G-2S+RM 产品页面](https://mikrotik.com/product/CRS326-24G-2SplusRM)。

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
- 使用网页浏览器中的 WebFig 或“WinBox”配置工具 https://mt.lv/winbox。**提供多种配置方式以确保可访问性；**
- 在网页浏览器中打开 `http://192.168.88.1` 开始设置。如果 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡查找设备。然后使用 MAC 地址进行连接。用户名为“**admin**”，没有密码（或者，对于某些型号，请查看贴纸上的用户和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 安装 {#mounting}

该设备设计用于室内，可使用随附的机架安装件安装在机架式机柜中，也可放置在桌面上。如果指定用途为机架式机柜，请使用十字螺丝刀将机架耳安装到设备两侧：

- 将机架耳安装到设备两侧，拧紧四颗螺钉将其固定到位，如图所示。

![Rackmount ear attached to the front of the device with two screws](/img/837a6d2bb5f312fe.webp)

- 将设备放入机架式机箱并对齐孔位，使设备安装顺畅。
- 拧紧螺钉将其固定到位。
该设备无防水保护，请确保将设备放置在干燥且通风的环境中。
建议为我们的设备使用 Cat6 线缆。
该设备的安装和配置应由具备资质的人员完成。

## 供电 {#powering}

设备可通过以下方式供电：

- 以太网端口接受 10-30 V DC 无源 PoE ⎓。
- 直接输入电源插孔（外径 5.5 mm、内径 2 mm，母头，正极插针）接受 10-30 V DC⎓。
当两个输入源同时供电时，设备也能正常工作。设备将使用电压较高的电源；如果该电源被移除，则会切换到另一个电源。可将其用于电源冗余。两个电源都必须处于支持的电压范围内。

最大负载下的功耗可达 24 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将以太网线从设备连接到 PoE 适配器的 PoE+DATA 端口；
- 将以太网线从本地网络 (LAN) 连接到 PoE 适配器；
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 配置 {#configuration}

RouterOS 和 SwOS 的完整文档位于 [https://mt.lv/help](https://mt.lv/help)。可以使用网页浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 配置设备。**提供多种配置方法以确保可访问性。**

在网页浏览器中打开 `http://192.168.88.1` 开始设置。如果 IP 地址不可用，请使用 **WinBox**，并选择“**Neighbors**”选项卡查找设备。然后使用 MAC 地址进行连接。用户名为“**admin**”，没有密码（对于某些型号，请查看贴纸上的用户密码和无线密码）。

设备配备 RJ45 串行端口，默认设置为 115200 bit/s、8 个数据位、1 个停止位、无奇偶校验。出于恢复目的，可以从网络重新安装设备，请参阅 [Reset button](./hardware/crs326-24g-2s-plus-rm/#reset-button)。

Marvell Prestera 交换芯片的功能在 [Marvell Prestera switch chip features](./docs/bridging-and-switching/marvell-prestera-switch-chip-features/) 手册中介绍。

该设备支持启动 RouterOS（提供完整的路由和交换功能）或 SwOS（仅交换机操作）。设备默认启动进入 RouterOS，但可以按如下方式切换到另一操作系统：

- 在 SwOS 中：进入 **System** 菜单，点击页面底部的“**Boot RouterOS**”按钮。
- 在 RouterOS 中：打开 **System → RouterBOARD → Settings**，选择 **Boot OS**。

也可以通过串口控制台菜单选择操作系统并配置其他启动选项。

## 规格 {#specifications}

| **Product Code** | CRS326-24G-2S+RM |
| --- | --- |
| **CPU** | 98DX3236, 800 MHz |
| **CPU Architecture** | ARM 32bit |
| **CPU Core Count** | 2 |
| **Switch Chip Model** | 98DX3236 |
| **RAM** | 512 MB |
| **Storage** | 16 MB Flash |
| **1G Ethernet (RJ45)** | 24 |
| **10G SFP+ Ports** | 2 |
| **Serial Console (RJ45)** | 1 |
| **Operating System** | RouterOS / SwOS (Dual boot) |
| **Operating Temperature** | -40 °C to +60 °C |
| **Case Dimensions** | 443 × 144 × 44 mm |

请访问 wiki 页面，查看 MikroTik SFP 模块兼容性表：MikroTik 有线接口兼容性

## Reset 按钮 {#reset-button}

RouterBOOT 复位按钮具有以下功能。按住按钮并接通电源，然后：

- 当绿色 LED 开始闪烁时松开按钮，即可将 RouterOS 配置重置为默认值。
- 当 LED 变为常亮绿色时松开按钮，即可清除所有配置和默认值。
- 当 LED 熄灭后（约 20 秒）松开按钮，即可让设备搜索 Netinstall 服务器（通过网络重新安装 RouterOS 时需要）。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

连接到 **Netinstall** 时，使用 Ethernet 1 端口。

![CRS326-24G-2S+RM included parts: 24V 1.2A power adapter and rack ears](/img/731f17d53e8dbc53.webp)

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。
