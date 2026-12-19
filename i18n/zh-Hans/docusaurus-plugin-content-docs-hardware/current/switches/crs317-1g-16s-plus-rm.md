---
title: "CRS317-1G-16S+RM"
slug: /crs317-1g-16s-plus-rm
source: https://manual.mikrotik.com/hardware/crs317-1g-16s-plus-rm
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T22:26:40.876Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![CRS317-1G-16S+RM](/img/84737252c152a168.jpg)

## [CRS317-1G-16S+RM](https://mikrotik.com/product/crs317_1g_16s_rm)

智能交换机，1 x 千兆 LAN，16 x SFP+ 笼，双核 800MHz CPU，1GB RAM，1U 机架式被动散热机箱，双电源。完整规格和产品手册请参阅 [CRS317-1G-16S+RM 产品页面](https://mikrotik.com/product/crs317_1g_16s_rm)。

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
- 在网页浏览器中使用 WebFig，或使用“WinBox”配置工具 https://mt.lv/winbox。**提供多种配置方法以确保可访问性；**
- 在网页浏览器中打开 `http://192.168.88.1` 开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡来查找设备，然后使用 MAC 地址连接。用户名为“**admin**”，没有密码（对于某些型号，请查看贴纸上的用户密码和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，然后在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 安装 {#mounting}

本设备设计用于室内使用，可使用随附的机架挂耳安装在机架式机箱中，也可放置在桌面上。如果希望将设备放置在平面上，请在路由器底部贴上橡胶脚垫；如果指定用于机架式机箱，请使用十字螺丝刀将机架挂耳安装到设备两侧：

- 将机架耳片安装到设备两侧，拧紧四颗螺钉将其固定到位，如图所示。
- 将设备放入机架式机箱并对准孔位，使设备顺利就位。
![用两颗螺钉将机架耳片固定在设备前部](/img/837a6d2bb5f312fe.webp)
- 拧紧螺钉，将其固定到位。

本设备的 IP 防护等级为 IP0。设备无防水保护，请确保将设备放置在干燥通风的环境中。
建议为设备使用 Cat6 线缆。
本设备的安装和配置应由具备资质的人员完成。

## 供电 {#powering}

该设备可通过两个 IEC C14 标准连接器供电，并支持 AC 110/240 V ⏦。同一时间仅有一个 PSU 处于工作状态，另一个用于冗余。
PoE 供电器不包含在内。该设备在最大负载下的功耗最高可达 44W。

该设备配有被动散热片，在正常负载下可静音运行；但在紧急情况下，如果环境温度高于正常值，两个冗余风扇会自动启动，以保持设备冷却。该设备已通过测试，可在 -20 ℃ 至 +60 ℃ 的环境温度下运行。

## 配置 {#configuration}

RouterOS 和 SwOS 的完整文档请参阅 [https://mt.lv/help](https://mt.lv/help)。可以使用网络浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 对设备进行配置。**提供多种配置方式以确保可访问性。**

在浏览器中打开 `http://192.168.88.1` 开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡以查找设备。然后使用 MAC 地址进行连接。用户名为“**admin**”，没有密码（部分型号请查看贴纸上的用户密码和无线密码）。

设备配备一个 RJ45 串口，默认设置为 115200 bit/s、8 个数据位、1 个停止位、无奇偶校验。出于恢复目的，可以从网络重新安装设备，请参阅 [Reset button](./hardware/crs317-1g-16s-plus-rm/#reset-button)。

Marvell Prestera switch chip 的功能在 [Marvell Prestera switch chip features](./docs/bridging-and-switching/marvell-prestera-switch-chip-features/) 手册中介绍。

设备支持引导 RouterOS（提供完整路由和交换功能）或 SwOS（仅用于交换操作）。默认情况下，设备引导进入 RouterOS，但可以按以下方式切换到另一个操作系统：

- 在 SwOS 中：进入 **System** 菜单，然后点击页面底部的“**Boot RouterOS**”按钮。
- 在 RouterOS 中：打开 **System → RouterBOARD → Settings**，然后选择 **Boot OS**。

也可以使用串口控制台菜单选择操作系统并配置其他引导选项。

## 规格 {#specifications}

| **Product Code** | CRS317‑1G‑16S+RM |
| --- | --- |
| **CPU** | 98DX8216, 800 MHz |
| **CPU Architecture** | ARM 32bit |
| **CPU Core Count** | 2 |
| **Switch Chip Model** | 98DX8216 |
| **RAM** | 1 GB |
| **Storage** | 16 MB Flash |
| **1G Ethernet (RJ45)** | 1 |
| **10G SFP+ Ports** | 16 |
| **Serial Console (RJ45)** | 1 |
| **Operating System** | RouterOS (license level 6) / SwOS (dual boot) |
| **Operating Temperature** | ‑20 °C to +60 °C |
| **Case Dimensions** | 443 × 224 × 44 mm |

## Reset 按钮 {#reset-button}

- 要重置配置，请断开设备电源，按住 Reset 按钮，并在 USER（USR）LED 开始闪烁时松开。
- 要加载备份引导程序，请在接通电源前按住 Reset 按钮，三秒后松开。
- 要启动 Netinstall 过程（以 BOOTP 模式引导设备以重新安装 RouterOS），请按住 Reset 按钮，接通设备电源，等待 USER（USR）LED 闪烁后变为常亮。当 USR LED 熄灭时，松开 Reset 按钮。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

## SwOS 复位与重装 {#swos-reset-and-reinstall}

CRS317-1G-16S+ 内置备份 SwOS 固件，当标准固件损坏或升级失败时可加载该固件：

- 在 CRS317-1G-16S+ 启动时按住 Reset 按钮几秒钟，将重置配置并加载备份 SwOS 固件。
- 加载备份 SwOS 固件后，可使用 Web 浏览器连接到 `192.168.88.1` 并安装新的 SwOS 固件。

## 配件 {#accessories}

包装包含随设备附带的以下配件：

![CRS317-1G-16S+RM accessories: two IEC cords and rack ears](/img/521a0300a1918465.webp)

请访问 wiki 页面查看 MikroTik SFP 模块兼容性表：MikroTik 有线接口兼容性。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。
