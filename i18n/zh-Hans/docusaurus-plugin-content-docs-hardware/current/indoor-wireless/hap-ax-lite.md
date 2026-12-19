---
title: "hAP ax lite"
slug: /hap-ax-lite
source: https://manual.mikrotik.com/hardware/hap-ax-lite
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T16:05:19.696Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/hap-ax-lite-7a5caf276917b7ad2e4bbd0146aa2d76.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![hAP ax lite](/img/570befc167b9f654.jpg)

## [hAP ax lite](https://mikrotik.com/product/hap_ax_lite) (L41G-2axD)

hAP ax 系列中最小的一款型号。它配备双频 802.11ax 无线模块、四个千兆以太网端口和一个 USB-C 电源输入。完整规格和宣传册请参阅 [hAP ax lite 产品页面](https://mikrotik.com/product/hap_ax_lite)。

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，应了解电气电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应按照所有国家法律和法规处理。
- 设备的安装必须符合当地和国家的电气规范。
- 本设备设计用于机架安装。开始安装前请仔细阅读安装说明。使用错误的硬件或未遵循正确的操作步骤，可能导致人员处于危险境地并损坏系统。
- 本产品设计用于室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商批准且可在本产品原包装中找到的电源和附件。
- 将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的方法是拔下电源插座上的电源插头。
- 用户有责任遵守当地国家法规，包括在合法频率信道内操作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

- 确保你的互联网服务提供商（ISP）允许硬件变更并自动分配 IP 地址；
- 将 ISP 线缆连接到 Ethernet1 端口；
- 将设备连接到电源；
- 通过除 Ethernet1 之外的任意端口或无线网络 “MikroTik-...” 连接到设备（请务必查看贴纸上的无线密码）；
- 使用移动应用程序建立连接。或者，在网页浏览器中使用 WebFig，或使用位于 https://mt.lv/winbox 的 “WinBox” 配置工具。**提供多种配置方式以确保可访问性；**
- 使用默认 IP 地址 192.168.88.1 在所选工具中开始配置。如果该 IP 地址不可用，请使用 WinBox 并选择 “Neighbors” 选项卡来查找设备；
- 继续使用 MAC 地址进行连接。用户名为 “admin”，且没有密码（或者，对于某些型号，请查看贴纸上的用户和无线密码）；
- 选择 “Check for updates” 按钮并将 RouterOS 更新到最新版本；
- 如需手动更新设备，请访问 mikrotik.com，选择你的型号，并在 “Downloads” 部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的 “Files” 菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 在 “QuickSet” 菜单中设置以下内容：选择你所在的国家，以应用国家法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 扫描二维码并选择所需操作系统。
- 安装并打开应用程序。
- 默认情况下，IP 地址和用户名已预先填入。
- 选择 **Connect**，通过无线网络与设备建立连接。
- 选择 Quick setup，应用程序将通过几个简单步骤引导完成所有基本配置设置。
- 可使用高级菜单完整配置所有必要设置。

## 供电 {#powering}

设备可通过以下方式供电：

- USB type C 接受 5 V DC⎓。
最大负载下的功耗可达 8 W。

## 配置 {#configuration}

登录后，在 QuickSet 菜单中单击“Check for updates”按钮。将 RouterOS 更新到最新版本可获得最佳性能和稳定性。

对于无线型号，请确保已选择设备使用所在的国家/地区，以符合当地法规。

RouterOS 除本文档所述内容外还包含许多配置选项。有关概览，请参阅 [RouterOS 文档](https://mt.lv/help)。如果没有可用的 IP 连接，请使用 **WinBox** 工具 (https://mt.lv/winbox) 从 LAN 侧连接到设备的 MAC 地址。默认情况下，来自 Internet 端口的所有访问均被阻止。

如需恢复，请从网络引导设备，参见[复位按钮](./hardware/hap-ax-lite/#reset-button)。

## 安装 {#mounting}

该设备设计用于室内，放置在平坦表面上，所有需要的线缆均连接到设备正面。
该设备的 IP 等级为 IPX0。使用 Cat6 屏蔽线缆。
警告！安装和操作本设备时，设备与人体之间应保持至少 20 cm 的距离。在住宅环境中操作本设备可能会导致无线电干扰。

## 扩展槽和端口 {#extension-slots-and-ports}

- 4 个独立的 10/100/1000 Gigabit Ethernet 端口，支持自动交叉/直通线缆校正（Auto MDI/X），因此可以使用直通线或交叉线连接其他网络设备。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 在启动时按住此按钮，直到绿色 LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置。
- 继续按住复位按钮，直到 LED 变为常亮，然后松开以启用 CAP 模式。设备随后将开始搜索 CAPsMAN 服务器。
- 要使用 [Netinstall](./docs/tags/netinstall/) 实用程序重新安装 RouterOS，请让设备进入 BOOTP 模式。有两种 booter 选项可用：**Regular Booter** 和 **Backup Booter**。建议两种选项都尝试，以防其中一种无法使用。
  - **Regular Booter：**要进入 etherboot 模式，请在设备通电并等待 1–2 秒后按 **Reset** 按钮。
  - **Backup Booter：**关闭设备电源。按住 **Reset** 按钮，然后打开设备电源。等待 **LED** 变化序列（闪烁 → 常亮 → 熄灭），然后松开按钮。设备将启动进入 **BOOTP** 模式，可使用 **Netinstall** 重新安装 RouterOS。根据型号不同，这一状态可能由 **USR、USER、System** 或 **ACT** LED 指示，也可能由 SFP 端口 LED 指示。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装包含随设备附带的以下配件：

- 5 V、2.4 A、12 W USB 电源适配器。

## 规格 {#specifications}

| Parameter | Value |
| --- | --- |
| **Product code** | L41G-2axD |
| **Architecture** | ARM 32bit |
| **CPU** | IPQ-5010, 2 cores, 800 MHz |
| **Switch chip model** | MT7531BE |
| **Operating system** | RouterOS, license 4 |
| **RAM** | 256 MB |
| **Storage** | 128 MB NAND |
| **MTBF** | Approximately 100'000 hours at 25 °C |
| **Wi-Fi speed** | AX600 |
| **Wireless 2.4 GHz** | 802.11b/g/n/ax, 2x2, 4.3 dBi, Wi-Fi 6, 574 Mbit/s |
| **Ethernet** | 4 × 1G |
| **DC inputs** | 1 (USB-C) (USB-C) |
| **USB-C input voltage** | 5 V |
| **Max power consumption** | 8 W |
| **Cooling type** | Passive |
| **Operating temperature** | -40 °C to +70 °C |
| **IP rating** | IP20 |
| **Mode button** | Yes |
| **Certification** | CE, FCC, IC, EAC, ROHS |

有关该产品的详细信息、规格和图片，请访问产品页面：https://mikrotik.com/product/hap_ax_lite

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。
