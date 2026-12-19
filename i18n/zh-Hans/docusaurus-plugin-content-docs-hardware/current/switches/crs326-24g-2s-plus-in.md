---
title: "CRS326-24G-2S+IN"
slug: /crs326-24g-2s-plus-in
source: https://manual.mikrotik.com/hardware/crs326-24g-2s-plus-in
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T22:26:40.876Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![CRS326-24G-2S+IN](/img/031cab841274d763.jpg)

## [CRS326-24G-2S+IN](https://mikrotik.com/product/crs326_24g_2s_in)

24 个千兆端口、2 个 SFP+ 笼和桌面式机箱——为家庭带来服务器机房的性能！完整规格和产品手册请参阅 [CRS326-24G-2S+IN 产品页面](https://mikrotik.com/product/crs326_24g_2s_in)。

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
- 在网页浏览器中使用 WebFig，或使用“WinBox”配置工具 https://mt.lv/winbox。**提供多种配置方式以确保可访问性；**
- 在网页浏览器中打开 `http://192.168.88.1` 开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡查找设备，然后使用 MAC 地址进行连接。用户名为“**admin**”，无密码（部分型号的用户名和无线密码请查看贴纸）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 安装 {#mounting}

本设备设计用于室内，可放置在桌面上。

本设备不具备防水保护，请确保将设备放置在干燥且通风的环境中。
建议为设备使用 Cat6 网线。
本设备的安装和配置应由具备资质的人员完成。

## 供电 {#powering}

设备可通过以下方式供电：

- 以太网端口支持无源 PoE 10-30 V DC ⎓ 供电。
- 直接输入电源插孔（外径 5.5 mm、内径 2 mm，母头，中心插针为正极）支持 10-30 V DC⎓。
最大负载下的功耗可达 24 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将以太网线从设备连接到 PoE 适配器的 PoE+DATA 端口；
- 将以太网线从本地网络 (LAN) 连接到 PoE 适配器；
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 配置 {#configuration}

RouterOS 和 SwOS 的完整文档见 [https://mt.lv/help](https://mt.lv/help)。可在网页浏览器中使用 **WebFig** 或使用 **WinBox** 配置工具 https://mt.lv/winbox 配置设备。**多种配置方式可供选择，以确保正常访问。**

在网页浏览器中打开 `http://192.168.88.1` 开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡查找设备。然后使用 MAC 地址进行连接。用户名为“**admin**”，没有密码（部分型号的用户名和无线密码见设备标签）。

设备配备一个 RJ45 串行端口，默认设置为 115200 bit/s、8 个数据位、1 个停止位、无奇偶校验。为便于恢复，可以通过网络重新安装设备，详情请参阅[复位按钮](./hardware/crs326-24g-2s-plus-in/#reset-button)。

Marvell Prestera 交换芯片功能的说明请参阅 [Marvell Prestera 交换芯片功能](./docs/bridging-and-switching/marvell-prestera-switch-chip-features/)手册。

设备支持启动 RouterOS（提供完整路由和交换功能）或 SwOS（仅用于交换操作）。默认情况下，设备启动进入 RouterOS，但可以按以下方式切换到另一个操作系统：

- 在 SwOS 中：进入 **System** 菜单，点击页面底部的“**Boot RouterOS**”按钮。
- 在 RouterOS 中：打开 **System → RouterBOARD → Settings**，选择 **Boot OS**。

也可以使用串口控制台菜单选择操作系统并配置其他启动选项。

## 规格 {#specifications}

| **Product Code** | CRS326‑24G‑2S+IN |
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
| **Operating System** | RouterOS (license level 5) / SwOS (Dual boot) |
| **Operating Temperature** | ‑40 °C to +60 °C |
| **Case Dimensions** | 285 × 144 × 44 mm |

请访问 wiki 页面查看 MikroTik SFP 模块兼容性表：MikroTik wired interface compatibility

## Reset 按钮 {#reset-button}

RouterBOOT 复位按钮具有以下功能。按住按钮并接通电源，然后：

- 当绿色 LED 开始闪烁时松开按钮，即可将 RouterOS 配置重置为默认值。
- 当 LED 变为常亮绿色时松开按钮，即可清除所有配置和默认值。
- 当 LED 熄灭后（约 20 秒）松开按钮，即可让设备搜索 Netinstall 服务器（通过网络重新安装 RouterOS 时需要）。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

![CRS326-24G-2S+IN accessories: 24V 1.2A power adapter](/img/517cd255eb752a23.webp)

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。
