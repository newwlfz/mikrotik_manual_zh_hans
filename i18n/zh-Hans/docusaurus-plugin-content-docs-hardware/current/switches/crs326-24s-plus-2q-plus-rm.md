---
title: "CRS326-24S+2Q+RM"
slug: /crs326-24s-plus-2q-plus-rm
source: https://manual.mikrotik.com/hardware/crs326-24s-plus-2q-plus-rm
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T22:26:40.876Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![CRS326-24S+2Q+RM front panel with 24 SFP+ ports and two QSFP+ ports](/img/9ab3febba35a1f79.webp)

## [CRS326-24S+2Q+RM](https://mikrotik.com/product/crs326_24s_2q_rm)

CRS326 是一款网络交换机，配备 24 个 10G SFP+ 端口和 2 个 QSFP+ 40G 端口。该设备可直接作为交换机使用。完整规格和手册请参阅 [CRS326-24S+2Q+RM 产品页面](https://mikrotik.com/product/crs326_24s_2q_rm)。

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

- 将 PC 连接到以太网端口；
- 将设备连接到电源；
- 将网卡的 IP 设置配置为 `192.168.88.2/24`；
- 应使用网页浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 进行配置。**提供了多种配置方式以确保可访问性；**
- 在网页浏览器中打开 `http://192.168.88.1` 开始设置。如果该 IP 地址不可用，请使用 **WinBox**，选择“**Neighbors**”选项卡查找设备，然后使用 MAC 地址进行连接。用户名为“**admin**”，没有密码（对于某些型号，请查看贴纸上的用户和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择你的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件更新到最新版本可确保最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 安装 {#mounting}

该设备专为室内使用而设计。可使用随附的机架挂耳将其安装在机柜中，也可放置在桌面上。桌面使用时，将橡胶脚垫安装到设备底部；机架安装时，使用十字螺丝刀将机架挂耳安装到两侧：

- 将机架挂耳安装到设备两侧，并拧紧四颗螺丝将其固定到位，如图所示；
- 将设备放入机架并对准孔位，使其顺利装入；
- 拧紧螺丝将其固定到位。

![Rackmount ear attached to the front of the device with two screws](/img/837a6d2bb5f312fe.webp)

该设备的 IP 防护等级为 IPX0。设备不具备防水污染保护，请确保将设备放置在干燥且通风的环境中。

该设备的安装和配置应由具备资质的人员完成。建议为设备使用 Cat5/6 网线。

## 供电 {#powering}

该设备支持从两个 100-240 V AC 输入接口接受供电。

该设备在最大负载下的功耗最高可达 42 W。连接附件时，功耗最高可达 69 W。

## 配置 {#configuration}

RouterOS 和 SwOS 的完整文档位于 [https://mt.lv/help](https://mt.lv/help)。可以使用网页浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 配置设备。**提供多种配置方式以确保可访问性。**

在网页浏览器中打开 `http://192.168.88.1` 开始设置。如果 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡查找设备。然后使用 MAC 地址连接。用户名为“**admin**”，没有密码（或者，对于某些型号，请查看贴纸上的用户和无线密码）。

设备配备一个 RJ45 串行控制台端口，默认设置为 115200 bit/s、8 个数据位、1 个停止位、无奇偶校验。出于恢复目的，可以从网络重新安装设备，请参阅 [Reset button](./hardware/crs326-24s-plus-2q-plus-rm/#reset-button)。

Marvell Prestera 交换芯片功能在 [Marvell Prestera switch chip features](./docs/bridging-and-switching/marvell-prestera-switch-chip-features/) 手册中描述。

该设备支持启动 RouterOS 或 SwOS。默认情况下，设备启动进入 RouterOS。要切换到另一个操作系统：

- 从 SwOS：进入 **System** 菜单，点击页面底部的“**Boot RouterOS**”按钮；
- 从 RouterOS：打开 **System → RouterBOARD → Settings**，选择 **Boot OS**。

也可以使用串口控制台菜单选择操作系统并配置其他启动选项。

## 规格 {#specifications}

| **Product Code** | CRS326-24S+2Q+RM |
| --- | --- |
| **CPU** | QCA9531, 650 MHz |
| **CPU Architecture** | MIPSBE |
| **CPU Core Count** | 1 |
| **Switch Chip Model** | 98DX8332 |
| **RAM** | 128 MB (64 MB on early hardware revisions) |
| **Storage** | 16 MB Flash |
| **10/100 Ethernet (RJ45)** | 1 |
| **10G SFP+ Ports** | 24 |
| **40G QSFP+ Ports** | 2 |
| **USB Type-A Port** | 1 |
| **Serial Console (RJ45)** | 1 |
| **Operating System** | RouterOS v7 (license level 5) / SwOS (dual boot) |
| **Operating Temperature** | -20 °C to +60 °C |
| **Case Dimensions** | 443 × 200 × 44 mm |

支持的 SFP 模块请参阅 [MikroTik 有线接口兼容性](./docs/wired-connections/mikrotik-wired-interface-compatibility/) 表。

## Reset 按钮 {#reset-button}

- 要重置配置，请断开设备电源，按住 Reset 按钮，并在 USER（USR）LED 开始闪烁时松开；
- 要加载备份引导程序，请在接通电源前按住 Reset 按钮，三秒后松开；
- 要启动 Netinstall 流程（以 BOOTP 模式引导设备以重新安装 RouterOS），请按住 Reset 按钮，接通设备电源，等待 USER（USR）LED 闪烁后变为常亮。当 USR LED 熄灭时，松开 Reset 按钮。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

![CRS326-24S+2Q+RM accessories: screw and feet kit K10, two IEC cords and rack ears](/img/10495ba102c10e83.webp)

## 操作系统支持 {#operating-system-support}

设备支持 RouterOS v7 及以上版本和 SwOS。出厂预装的 RouterOS 具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。
