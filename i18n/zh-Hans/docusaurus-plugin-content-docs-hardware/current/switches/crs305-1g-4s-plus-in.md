---
title: "CRS305-1G-4S+IN"
slug: /crs305-1g-4s-plus-in
source: https://manual.mikrotik.com/hardware/crs305-1g-4s-plus-in
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T22:26:40.876Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![CRS305-1G-4S+IN](/img/7ff531321da06c88.jpg)

## [CRS305-1G-4S+IN](https://mikrotik.com/product/crs305_1g_4s_in)

本设备是一款由 RouterOS 驱动的 10 Gigabit SFP+ 交换机，配备两路冗余 DC 输入。设备具有四个 SFP+ 笼架（模块不包含在内），用于高性能 10GbE 连接（也支持 1.25 Gbit 模块），并提供一个用于管理的 1GbE 铜缆端口。设备开箱即可作为交换机使用。完整规格和宣传册请参阅 [CRS305-1G-4S+IN 产品页面](https://mikrotik.com/product/crs305_1g_4s_in)。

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
- 在浏览器中使用 WebFig，或使用“WinBox”配置工具 https://mt.lv/winbox。**提供多种配置方式以确保可访问性；**
- 在浏览器中打开 `http://192.168.88.1` 以开始设置。如果该 IP 地址不可用，请使用 **WinBox**，并选择“**Neighbors**”选项卡查找设备。然后使用 MAC 地址进行连接。用户名为“**admin**”，没有密码（或者，对于某些型号，请查看标签上的用户名和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择型号，然后在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 安装 {#mounting}

本设备设计用于室内，可放置在平整表面上或安装在墙壁上。安装在墙壁上时，请确保线缆馈入方向朝下。建议为我们的设备使用 Cat5/6 屏蔽线缆。距离以 mm 为单位。

![CRS305-1G-4S+IN dimensioned drawing of the bottom with mounting holes and a side view](/img/33a15afc2ea65ae1.webp)

## 供电 {#powering}

设备可通过两个 DC 电源插孔（冗余故障转移）或第一个以太网端口供电：

- 直接输入电源插孔 DC1、DC2（外径 5.5 mm、内径 2 mm，母头，正极针）接受 DC ⎓ 12-57 V DC。
- 第一个以太网端口接受无源或 802.3af/at Power over Ethernet，范围为 DC ⎓ 12-57 V。
该设备在使用光纤 SFP 模块且全部使用 RJ10 铜缆模块时的最大负载功耗为 10 W，最高可达 18 W。
使用 802.3af/at 为该设备供电时，建议不要使用接地，以获得最佳兼容性。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备上的以太网线连接到 PoE 适配器的 **PoE+DATA** **(PoE-out)** 端口。
- 将本地网络（LAN）的以太网线连接到 PoE 适配器的 **DATA** 端口。
- 将电源线连接到适配器，然后插入电源插座。

## 配置 {#configuration}

RouterOS 和 SwOS 的完整文档位于 [https://mt.lv/help](https://mt.lv/help)。可使用 Web 浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 配置设备。**提供多种配置方式以确保可访问性。**

在 Web 浏览器中打开 `http://192.168.88.1` 开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡查找设备。然后使用 MAC 地址进行连接。用户名为“**admin**”，没有密码（部分型号请查看贴纸上的用户和无线密码）。

设备配备 RS-232 串行端口，默认设置为 115200 bit/s、8 个数据位、1 个停止位、无奇偶校验。为便于恢复，可以从网络重新安装设备，详情请参阅 [Reset button](./hardware/crs305-1g-4s-plus-in/#reset-button)。

Marvell Prestera 交换芯片功能详见 [Marvell Prestera switch chip features](./docs/bridging-and-switching/marvell-prestera-switch-chip-features/) 手册。

该设备支持启动 RouterOS（用于完整路由和交换功能）或 SwOS（仅用于交换操作）。默认情况下，设备启动进入 RouterOS，但可以按以下方式切换到另一个操作系统：

- 在 SwOS 中：进入 **System** 菜单，点击页面底部的“**Boot RouterOS**”按钮。
- 在 RouterOS 中：打开 **System → RouterBOARD → Settings**，选择 **Boot OS**。

也可以使用串口控制台菜单选择操作系统并配置其他启动选项。

## 扩展槽和端口 {#extension-slots-and-ports}

- 4 个 SFP+ 笼式插槽，同时兼容 1.25 Gb SFP 和 10 Gb SFP+ 模块。
- 1 个千兆以太网端口，建议用于管理（支持 Auto MDI/X，因此可使用直通线或交叉线连接其他网络设备）。该以太网端口（ETH/BOOT）还可用于网络启动以及通过 Netinstall 进行恢复。

## Reset 按钮 {#reset-button}

- 要重置配置，请断开设备电源，按住 Reset 按钮，并在 USER (USR) LED 开始闪烁时松开。
- 要加载备份引导程序，请在接通电源前按住 Reset 按钮，然后在三秒后松开。
- 要启动 Netinstall 过程（将设备引导至 BOOTP 模式以重新安装 RouterOS），请按住 Reset 按钮，接通设备电源，等待 USER (USR) LED 闪烁后变为常亮。当 USR LED 熄灭时，松开 Reset 按钮。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

## 规格 {#specifications}

| Parameters | Description |
| --- | --- |
| **Product Code** | CRS305-1G-4S+IN |
| **Architecture** | ARM 32-bit |
| **CPU** | 98DX3236, 2 core, 800 MHz |
| **Switch chip model** | 98DX3236 |
| **RAM** | 512 MB |
| **Storage** | 16 MB, Flash |
| **10/100/1000 Ethernet ports** | 1 |
| **SFP+ ports** | 4 (up to 10 Gbit per port) |
| **PoE-in** | 802.3af/at, 12-57 V |
| **DC jack input voltage** | 12-57 V |
| **Max power consumption** | 18 W |
| **Max power consumption without attachments** | 10 W |
| **Dimensions** | 141 × 115 × 28 mm |
| **Operating temperature** | -40 °C to +70 °C |
| **Operating System** | RouterOS / SwOS (dual boot) |
| **Certification** | CE, EAC, ROHS |
| **IP rating** | IP20 |

有关该产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/crs305_1g_4s_in

## 配件 {#accessories}

包装包含随设备附带的以下配件：

![CRS305-1G-4S+IN accessories: 24V 0.8A power adapter](/img/501df1fa4bf174b9.webp)

支持的 SFP 模块请参阅 [MikroTik 有线接口兼容性](./docs/wired-connections/mikrotik-wired-interface-compatibility/) 表。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。
