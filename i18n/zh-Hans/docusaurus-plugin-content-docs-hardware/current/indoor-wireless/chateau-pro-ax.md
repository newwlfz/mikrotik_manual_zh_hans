---
title: "Chateau PRO ax"
slug: /chateau-pro-ax
source: https://manual.mikrotik.com/hardware/chateau-pro-ax
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T16:05:19.696Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/chateau-pro-ax-a85b3e17a47b6008ee6f114f986d4102.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![Chateau PRO ax](/img/138d6597d14f1806.jpg)

## [Chateau PRO ax](https://mikrotik.com/product/chateau_pro_ax) (H53UiG-5HaxQ2HaxQ)

面向高级用户的 Wi-Fi 6 家用接入点：它配备性能异常强大的无线系统，以及与之匹配的 CPU。完整的规格和手册请参阅 [Chateau PRO ax 产品页面](https://mikrotik.com/product/chateau_pro_ax)。

## 安全警告 {#safety-warnings}

- 在处理任何设备之前，请了解电气电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家和地区的法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品仅供室内安装使用。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商认可的电源和附件，这些可在本产品的原包装中找到。
- 在将系统连接到电源之前，请先阅读安装说明。
- 我们无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，操作风险自行承担！
- 插座应安装在设备附近，并应便于插拔。
- 如果设备发生故障，请断开其电源。最快的方法是从电源插座上拔下电源插头。
- 客户有责任遵守当地国家的法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。
- 为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如在指定区域处置。请熟悉将设备正确运送至所在地区指定收集点的流程。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

- 确保互联网服务提供商（ISP）允许硬件变更并自动分配 IP 地址；
- 将 ISP 网线连接到 Ethernet1 端口；
- 将设备连接到电源；
- 通过除 Ethernet1 之外的任意端口或无线网络“MikroTik-...”连接到设备（请查看标签上的无线密码）；
- 使用移动应用程序建立连接。或者，在网页浏览器中使用 WebFig，或使用配置工具“WinBox”，下载地址为 https://mt.lv/winbox。**提供多种配置方法以确保可访问性；**
- 在所选工具中使用默认 IP 地址 192.168.88.1 开始配置。如果该 IP 地址不可用，请使用 WinBox 并选择“Neighbors”选项卡查找设备；
- 使用 MAC 地址进行连接。用户名为“admin”，无密码（某些型号请查看标签上的用户名和无线密码）；
- 选择“Check for updates”按钮，将 RouterOS 更新到最新版本；
- 如需手动更新设备，请访问 mikrotik.com，选择对应型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 在“QuickSet”菜单中设置以下内容：选择国家/地区，以应用国家/地区法规设置；
- 在左侧字段中设置无线网络密码；
- 在最下方字段中设置路由器密码。

## 使用移动应用程序连接 {#connecting-with-a-mobile-app}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 扫描 QR 码并选择所需操作系统。
- 安装并打开应用程序。
- 选择 **Connect**，通过无线网络与设备建立连接。查看贴纸上的无线密码。
- 用户名为“**admin**”，无密码（对于某些型号，请查看贴纸上的用户名和无线密码）。
- 选择 Quick Setup，应用程序将在几个简单步骤中引导你完成所有基本配置设置。
- 可使用高级菜单来完整配置所有必要的设置。

## 扩展槽和端口 {#extension-slots-and-ports}

- 5 个独立的 10/100/1000 千兆以太网端口，支持自动纠正交叉线/直通线（Auto MDI/X），因此可以使用直通线或交叉线连接其他网络设备。
- 1 个 USB 3.0 type-A 端口。

## 安装 {#mounting}

该设备设计用于室内，可放置在桌面上使用。

使用 CAT5 屏蔽网线。安装和使用本设备时，散热器与身体之间至少保持 20 cm 的距离。

## 供电 {#powering}

- DC 输入数量 1。
- DC 插孔输入电压 18-57 V。
- 电源适配器标称电压 48 V。
- 电源适配器标称电流 1.35 A。
- 不含附加设备时的最大功耗为 18 W。
- 最大功耗 55 W。
- 联网待机（HiNA）≤ 8 W。

## 配置 {#configuration}

经常检查更新，以获取 RouterOS 软件的最新更新。

除本文档所述内容外，RouterOS 还包含许多配置选项。有关概览，请参阅 [RouterOS 文档](https://mt.lv/help)。如果无法使用 IP 连接，请使用 **WinBox** 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址。默认情况下，来自 Internet 端口的所有访问均被阻止。

如需恢复，请从网络引导设备，请参阅 [Reset button](./hardware/chateau-pro-ax/#reset-button)。

## 模式按钮 {#mode-button}

模式按钮位于设备背面右侧。
模式按钮的默认配置为 dark mode，即关闭所有 LED。可在 RouterOS 中配置该按钮，使其运行任意用户指定的脚本。

## 同步按钮 {#sync-button}

同步按钮位于设备顶部。WPS Sync 按钮若已在无线接口上配置，可用于连接新客户端。

![WPS button symbol](/img/c76f6511aa4e14f0.webp)

按住 WPS 按钮 1 – 5 秒，为无线接口启用 WPS。

## 前面板 LED 状态 {#front-led-status}

![Front LED symbols: wireless, Ethernet, system and signal strength indicators numbered 1 to 4](/img/9ba5b3e5c27a0830.webp)

- 无线网络活动。
- 以太网端口活动。
- 系统 LED。
- 信号强度。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 在启动期间按住此按钮，直到绿色 LED 开始闪烁，然后松开按钮以重置 RouterOS 配置。
- 继续按住复位按钮，直到 LED 变为常亮，然后松开以启用 CAP 模式。设备随后将开始搜索 CAPsMAN 服务器。
- 要使用 [Netinstall](./docs/tags/netinstall/) 工具重新安装 RouterOS，请将设备进入 BOOTP 模式。有两个 booter 选项可用：**Regular Booter** 和 **Backup Booter**。建议两个选项都尝试，以防其中一个不起作用。
  - **Regular Booter：**要进入 etherboot 模式，请在设备上电后等待 1–2 秒，然后按下 **Reset** 按钮。
  - **Backup Booter：**关闭设备电源。按住 **Reset** 按钮，然后给设备上电。等待 **LED** 序列（闪烁 → 常亮 → 熄灭），然后松开按钮。设备将启动进入 **BOOTP** 模式，准备好使用 **Netinstall** 重新安装 RouterOS。根据型号不同，这可能通过 **USR**、**USER**、**System** 或 **ACT** LED 指示，或通过 SFP 端口 LED 指示。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

- ADAPT1_ EU/US 开关电源，48 V，1.35 A。

## 规格 {#specifications}

| Parameter | Value |
| --- | --- |
| **Product code** | H53UiG-5HaxQ2HaxQ |
| **Architecture** | ARM 64bit |
| **CPU** | IPQ-8072A, 4 cores, 2208 MHz |
| **Switch chip model** | IPQ-8072 |
| **Operating system** | RouterOS, license 6 |
| **RAM** | 1 GB |
| **Storage** | 128 MB NAND |
| **MTBF** | Approximately 200'000 hours at 25 °C |
| **Wi-Fi speed** | AX3600 |
| **Wireless 2.4 GHz** | 802.11b/g/n/ax, 4x4, 5 dBi, Wi-Fi 6, 1148 Mbit/s |
| **Wireless 5 GHz** | 802.11a/n/ac/ax, 4x4, 6 dBi, Wi-Fi 6, 2400 Mbit/s |
| **Ethernet** | 5 × 1G |
| **USB** | 1, USB 3.0 type A |
| **DC inputs** | 1 (DC jack) |
| **DC jack input voltage** | 18-57 V |
| **PoE-out ports** | Ether5 |
| **PoE-out** | Passive PoE up to 57 V |
| **PoE-out max current** | 0.600 A |
| **PoE-out total power** | 22.8 |
| **Max USB current** | 1.5 A |
| **Max power consumption** | 55 W (Networked standby (HiNA) ≤ 8 W) |
| **Max power consumption without attachments** | 18 W |
| **Cooling type** | Passive |
| **Operating temperature** | -40 °C to +70 °C |
| **IP rating** | IP20 |
| **Mode button** | Yes |
| **CPU temperature monitor** | Yes |
| **PCB temperature monitor** | Yes |
| **Voltage monitor** | Yes |
| **Certification** | CE, FCC, IC, EAC, ROHS |

有关本产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/chateau_pro_ax

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。
