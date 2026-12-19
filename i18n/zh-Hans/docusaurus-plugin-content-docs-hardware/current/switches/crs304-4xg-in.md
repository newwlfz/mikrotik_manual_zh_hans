---
title: "CRS304-4XG-IN"
slug: /crs304-4xg-in
source: https://manual.mikrotik.com/hardware/crs304-4xg-in
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T22:26:40.876Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![CRS304-4XG-IN](/img/def6acc060d0060a.jpg)

## [CRS304-4XG-IN](https://mikrotik.com/product/crs304_4xg_in)

这是一款紧凑而强大的设备，旨在简化 10 吉比特网络部署。它配备 4 个 10G 以太网端口，开箱即可使用。完整规格和宣传资料请参阅 [CRS304-4XG-IN 产品页面](https://mikrotik.com/product/crs304_4xg_in)。

## 安全警告 {#safety-warnings}

- 在操作任何 MikroTik 设备之前，请了解电路相关的危险，并熟悉防止事故的标准做法。安装人员应熟悉网络结构、术语和概念。
- 仅使用制造商批准的电源和附件，这些电源和附件可在本产品的原始包装中找到。
- 本设备应由经过培训且具备资质的人员按照这些安装说明进行安装。安装人员负责确保设备的安装符合当地和国家的电气规范。
- 请勿尝试拆卸、维修或改装设备。如需维修，请联系 MikroTik 支持。
- 本产品设计为室内安装。请使本产品远离水、火、潮湿或高温环境。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，并自行承担操作风险！
- 电源插座应安装在设备附近，并应便于触及。
- 设备发生故障时，请断开其电源。最快的方法是拔下电源插座上的电源适配器。
- 为避免污染环境，请将设备与生活垃圾分开，并以安全的方式处置，例如在指定区域处置。请熟悉将设备妥善运送至您所在地区指定收集点的相关流程

## 快速入门 {#quickstart}

- 将 PC 连接到任意以太网端口；
- 将设备连接到电源；
- 将网卡的 IP 设置配置为 192.168.88.2/24；
- 使用网页浏览器中的 WebFig 或 “WinBox” 配置工具 https://mt.lv/winbox。**提供多种配置方式以确保可访问性；**
- 在网页浏览器中打开 `http://192.168.88.1` 开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择 “**Neighbors**” 选项卡查找设备。然后使用 MAC 地址进行连接。用户名为 “**admin**”，没有密码（或者，对于某些型号，请查看贴纸上的用户和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在 “Downloads” 部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的 “Files” 菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 安装 {#mounting}

这款室内交换机提供多种安装方式，包括侧面的 DIN 导轨安装支架以及背面的标准螺丝孔位，便于集成。DIN 导轨安装支架也可以重新安装到背面。

![CRS304-4XG-IN dimensioned side view with the DIN rail mount](/img/3ca16901a7457a74.webp)

![CRS304-4XG-IN dimensioned drawing with DIN rail and wall mounting options](/img/0a49dcd4680dbe4d.webp)

## 供电 {#powering}

该设备可通过两个 DC 电源插孔（用于冗余故障切换）、一个 2-pin 接线端子或 MGMT/BOOT 以太网 PoE-in 端口供电：

- 直接输入电源插孔 DC1、DC2（外径 5.5 mm、内径 2 mm，母头，正极针）接受 DC ⎓ 12-57 V DC。
- MGMT/BOOT 以太网 PoE-in 端口接受无源或 802.3af/at Power over Ethernet，电压范围为 DC ⎓ 36-57 V。
- 2-pin 接线端子接受 DC ⎓ 12-57 V DC。
该设备在最大负载下的功耗为 21 W，在最小负载下为 15 W。
使用 802.3af/at 为该设备供电时，建议避免接地以获得最佳兼容性。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 使用以太网线缆将设备连接到随附的 PoE 注入器，将其连接到 data+power 或 PoE-out 端口；
- 将 PoE 注入器的数据端连接到计算机；
- 将电源适配器连接到 PoE 注入器。

## 配置 {#configuration}

RouterOS 的完整文档位于 [https://mt.lv/help](https://mt.lv/help)。可以使用 Web 浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 配置设备。**提供多种配置方式以确保可访问性。**

在 Web 浏览器中打开 `http://192.168.88.1` 开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择 “**Neighbors**” 选项卡查找设备。然后使用 MAC 地址进行连接。用户名为 “**admin**”，没有密码（对于某些型号，请在贴纸上查看用户和无线密码）。

设备配备一个 RS-232 串行端口，默认设置为 115200 bit/s、8 个数据位、1 个停止位、无奇偶校验。为恢复用途，可以从网络重新安装设备，详情请参阅 [Reset 按钮](./hardware/crs304-4xg-in/#reset-button)。

Marvell Prestera 交换芯片功能在 [Marvell Prestera 交换芯片功能](./docs/bridging-and-switching/marvell-prestera-switch-chip-features/) 手册中描述。

## 扩展槽和端口 {#extension-slots-and-ports}

- 4 个 1G/2.5G/5G/10G 以太网端口。
- 1 个千兆以太网端口，建议用于管理（支持 Auto MDI/X，因此可使用直通线或交叉线连接到其他网络设备）。MGMT/BOOT 以太网端口还可用于通过 Netinstall 进行网络引导和恢复。

## Reset 按钮 {#reset-button}

- 要重置配置，请断开设备电源，按住 Reset 按钮，并在 USER（USR）LED 开始闪烁时松开。
- 要加载备份引导程序，请在通电前按住 Reset 按钮，然后在三秒后松开。
- 要启动 Netinstall 流程（以 BOOTP 模式引导设备以重新安装 RouterOS），请按住 Reset 按钮，为设备通电，并等待 USER（USR）LED 闪烁后变为常亮。当 USR LED 熄灭时，松开 Reset 按钮。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

## 规格 {#specifications}

| Parameters | Description |
| --- | --- |
| **Product Code** | CRS304-4XG-IN |
| **Architecture** | ARM 64-bit |
| **CPU** | 98DX2528, 2 core, 1200 MHz |
| **Switch chip model** | 98DX2528 |
| **RAM** | 512 MB |
| **Storage** | 32 MB, Flash |
| **Ethernet ports** | 4 × 1G/2.5G/5G/10G Ethernet |
| **Management port** | 1 × 10/100/1000 Ethernet |
| **PoE-in** | 802.3af/at, 36-57 V |
| **DC jack input voltage** | 12-57 V |
| **2-pin terminal input voltage** | 12-57 V |
| **Max power consumption** | 21 W |
| **Max power consumption without attachments** | 15 W |
| **Operating temperature** | -40 °C to +70 °C |
| **Certification** | CE, EAC, ROHS |
| **IP rating** | IP20 |

有关本产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/crs304_4xg_in

## 配件 {#accessories}

包装包含随设备附带的以下配件：

![CRS304-4XG-IN accessories: 48 V 0.95 A power adapter and fastening set with DIN rail mount](/img/d2b681a3d51228f9.webp)

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。
