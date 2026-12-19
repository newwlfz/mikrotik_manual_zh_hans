---
title: "CRS309-1G-8S+IN"
slug: /crs309-1g-8s-plus-in
source: https://manual.mikrotik.com/hardware/crs309-1g-8s-plus-in
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T22:26:40.876Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![CRS309-1G-8S+IN](/img/50559d4a3b03e7db.jpg)

## [CRS309-1G-8S+IN](https://mikrotik.com/product/crs309_1g_8s_in)

 该设备是一款网络交换机，具有 8 个 SFP+ 端口和 1 个千兆端口。设备已完成配置，所有端口均已加入同一交换组。完整规格和产品手册请参阅 [CRS309-1G-8S+IN 产品页面](https://mikrotik.com/product/crs309_1g_8s_in)。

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

- 安装设备或将其放置在平整表面上，请参阅 [安装](./hardware/crs309-1g-8s-plus-in/#mounting)。
- 选择供电方案，请参阅 [供电](./hardware/crs309-1g-8s-plus-in/#powering)。
- 将 PC 连接到任意以太网端口。
- 将设备连接到电源。
- 将网卡的 IP 设置配置为 192.168.88.2/24。
- 应使用 Web 浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 进行配置。**提供多种配置方式，以确保可访问性。**
- 在 Web 浏览器中打开 `http://192.168.88.1` 开始设置。如果无法访问该 IP 地址，请使用 **WinBox** 并选择“**Neighbors**”选项卡查找设备，然后使用 MAC 地址连接。用户名为“**admin**”，没有密码（对于某些型号，请查看贴纸上的用户密码和无线密码）。
- 如需手动更新设备，请访问 mikrotik.com，选择型号，并在“Downloads”部分找到所需的软件包。
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备。
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性以及安全更新。
- 设置路由器密码。

## 安装 {#mounting}

![Rackmount ear attached to the side of the device with four screws](/img/27bf22aa32ecbced.webp)

该设备设计用于室内，可使用随附的机架安装件安装到机架机箱中，也可放置在桌面上。如果希望放置在平整表面上，请在路由器底部装上橡胶脚垫；如果指定用途为机架机箱，请使用十字螺丝刀在设备两侧安装机架挂耳。

- 将机架耳安装到设备两侧，拧紧四颗螺钉将其固定到位，如右图所示。
- 将设备放入机架式机箱中，对准孔位，使设备安装到位。
- 拧紧螺钉以固定设备。
该设备的 IP 防护等级为 IPX0。设备不具备防水污染保护，请确保将设备放置在干燥、通风的环境中。
建议为我们的设备使用屏蔽 Cat5/6 线缆。
*本设备的安装和配置应由具备资质的人员完成。*

## 供电 {#powering}

该设备可通过直连电源插孔（5.5 mm 外径、2 mm 内径，母头，正极插针）接受 12-57 V DC ⎓ 输入。Ethernet 端口 1 支持 802.3af/at 和被动 PoE 电源输入（18-57 V DC）。
该设备在最大负载下的功耗最高为 23 W。可以同时连接两个电源输入，它们将以故障转移模式工作（电压较高的输入将作为主电源）。
使用 802.3af/at 为该设备供电时，建议不要使用接地，以获得最佳兼容性。

## 配置 {#configuration}

RouterOS 和 SwOS 的完整文档参见 [https://mt.lv/help](https://mt.lv/help)。可使用网页浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 配置设备。**提供多种配置方式以确保可访问性。**

在网页浏览器中打开 `http://192.168.88.1` 开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡查找设备。然后使用 MAC 地址进行连接。用户名为“**admin**”，默认无密码（对于某些型号，请查看贴纸上的用户和无线密码）。

设备配备 RS-232 串行端口，默认设置为 115200 bit/s、8 个数据位、1 个停止位、无奇偶校验。为便于恢复，可从网络重新安装设备，详情请参阅 [Reset button](./hardware/crs309-1g-8s-plus-in/#reset-button)。

Marvell Prestera 交换芯片功能在 [Marvell Prestera switch chip features](./docs/bridging-and-switching/marvell-prestera-switch-chip-features/) 手册中介绍。

该设备支持启动 RouterOS（提供完整路由和交换功能）或 SwOS（仅提供交换功能）。默认情况下，设备启动进入 RouterOS，但可按以下方式切换到另一个操作系统：

- 从 SwOS 切换：进入 **System** 菜单，点击页面底部的“**Boot RouterOS**”按钮。
- 从 RouterOS 切换：打开 **System → RouterBOARD → Settings**，选择 **Boot OS**。

也可以使用串口控制台菜单选择操作系统并配置其他启动选项。

## Reset 按钮 {#reset-button}

- 要重置配置，请断开设备电源，按住 Reset 按钮，并在 USER (USR) LED 开始闪烁时松开。
- 要加载备份引导加载程序，请在接通电源前按住 Reset 按钮，然后等待三秒后松开。
- 要启动 Netinstall 过程（以 BOOTP 模式引导设备以重新安装 RouterOS），按住 Reset 按钮，接通设备电源，等待 USER (USR) LED 闪烁后变为常亮。当 USR LED 熄灭时，松开 Reset 按钮。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

## LED indicators

- 当路由器通过 DC 插孔或 PoE 供电时，电源 LED 点亮。
- 用户 LED 可在 RouterOS 中配置。
- 端口 LED 指示各以太网端口和 SFP 端口的状态。

## 规格 {#specifications}

| **Product Code** | CRS309‑1G‑8S+IN |
| --- | --- |
| **CPU** | 98DX8208, 800 MHz |
| **CPU Architecture** | ARM 32bit |
| **CPU Core Count** | 2 |
| **Switch Chip Model** | 98DX8208 |
| **RAM** | 512 MB |
| **Storage** | 16 MB Flash |
| **1G Ethernet (RJ45)** | 1 |
| **10G SFP+ Ports** | 8 |
| **Operating System** | RouterOS / SwOS (Dual boot) |
| **Operating Temperature** | ‑40 °C to +70 °C |
| **Case Dimensions** | 272 × 191 × 44 mm |

## 配件 {#accessories}

包装包含随设备附带的以下配件：

![Accessories: 24V 1.2A power adapter, K48 screw kit and ears](/img/8c36c3fbb0b4f6fe.webp)

支持的 SFP 模块请参阅 [MikroTik 有线接口兼容性](./docs/wired-connections/mikrotik-wired-interface-compatibility/) 表。

## 操作系统支持 {#operating-system-support}

该设备支持 SwOS 2.9 及更高版本与 RouterOS 7 及更高版本的双启动。出厂预装的 RouterOS 具体版本可在 RouterOS 菜单 `/system resource` 中查看。其他操作系统未经测试，不受官方支持。
