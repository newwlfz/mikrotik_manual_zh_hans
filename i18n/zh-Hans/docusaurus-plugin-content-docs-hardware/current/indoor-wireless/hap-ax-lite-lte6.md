---
title: "hAP ax lite LTE6"
slug: /hap-ax-lite-lte6
source: https://manual.mikrotik.com/hardware/hap-ax-lite-lte6
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T16:05:19.696Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/hap-ax-lite-lte6-2c5cde83318044bd649590491fd3c598.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![hAP ax lite LTE6](/img/570befc167b9f654.jpg)

## [hAP ax lite LTE6](https://mikrotik.com/product/hap_ax_lite_lte6) (L41G-2axD&FG621-EA)

一款经济实惠的 Wi-Fi 6 接入点，内置 LTE 调制解调器，适用于无法使用有线上行链路的场所。该设备将双频 802.11ax 射频与 FG621-EA 调制解调器配合使用，并提供四个千兆以太网端口。完整规格和产品手册请参阅 [hAP ax lite LTE6 产品页面](https://mikrotik.com/product/hap_ax_lite_lte6)。

## 安全警告 {#safety-warnings}

- 在处理任何 MikroTik 设备之前，请了解电路相关的危险，并熟悉防止事故的标准做法。安装人员应熟悉网络结构、术语和概念。
- 仅使用制造商批准的电源和附件，可在本产品的原始包装中找到。
- 本设备应由经过培训的合格人员按照这些安装说明进行安装。安装人员负责确保设备安装符合当地和国家电气规范。请勿尝试拆卸、修理或改装设备。
- 本产品仅供室内安装。请使本产品远离水、火、潮湿或高温环境。
- 无法保证不会因不当使用设备而发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 如果设备发生故障，请断开其电源。最快的方法是从电源插座中拔出电源适配器。
- 适配器应安装在设备附近，且应易于触及。

**射频辐射暴露：** 本 MikroTik 设备符合欧盟针对非受控环境规定的辐射暴露限制。无论职业用户还是公众，本 MikroTik 设备在安装和操作时，与身体的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

- 确保你的互联网服务提供商（ISP）允许硬件变更并自动分配 IP 地址；
- 将计算机连接到其中一个以太网端口；
- 将计算机配置为通过 DHCP 自动获取 IP 地址；
- 将 micro SIM 卡插入卡槽，触点朝下；

![Three SIM cards: small card in an adapter, micro SIM with a check mark, large card with a cross](/img/a0db691ac4861274.webp)

- IMEI 号码可在机身和包装标签上找到；
- 将电源适配器连接到 DC 插孔；
- 通过任意端口或无线网络“MikroTik-...”连接到设备（请务必查看贴纸上的无线密码）；
- 使用移动应用程序建立连接。或者，在网页浏览器中使用 WebFig，或使用位于 https://mt.lv/winbox 的“WinBox”配置工具。**提供多种配置方式以确保可访问性；**
- 在所选工具中开始配置，使用默认 IP 地址 `192.168.88.1`。如果该 IP 地址不可用，请使用 WinBox 并选择“Neighbors”选项卡查找设备；
- 使用 MAC 地址继续连接。用户名为“admin”，无密码（对于某些型号，请查看贴纸上的用户密码和无线密码）；
- 选择“Check for updates”按钮，将 RouterOS 更新到最新版本。必须插入有效的 SIM 卡；
- 如需手动更新设备，请访问 mikrotik.com，选择你的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备。将 RouterOS 软件升级到最新版本可确保最佳性能、稳定性和安全更新；
- 在“QuickSet”菜单中设置以下内容：选择所在国家/地区，以应用该国家/地区的法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 扫描二维码并选择所需操作系统。
- 安装并打开应用程序。
- 默认情况下，IP 地址和用户名已预先填入。
- 选择 **Connect**，通过无线网络与设备建立连接。
- 选择 Quick Setup，应用程序将通过几个简单步骤引导完成所有基本配置设置。
- 可通过高级菜单全面配置所有必要设置。

## 供电 {#powering}

设备可通过以下方式供电：

- USB type C 接受 5 V DC⎓。
最大负载下功耗可达 12 W。

## 配置 {#configuration}

登录后，在 QuickSet 菜单中选择“Check for updates”按钮。将 RouterOS 更新到最新版本可获得最佳性能和稳定性。

对于无线型号，请确保已选择设备将要使用的国家，以符合当地法规。

除本文档所述内容外，RouterOS 还包含许多配置选项。有关概览，请参阅 [RouterOS 文档](https://mt.lv/help)。如果没有可用的 IP 连接，请使用 **WinBox** 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址。默认情况下，来自 Internet 端口的所有访问均被阻止。

如需恢复，请从网络引导设备，详情请参阅 [Buttons and jumpers](./hardware/hap-ax-lite-lte6/#buttons-and-jumpers)。

## 按钮和跳线 {#buttons-and-jumpers}

`reset` 按钮有三种功能：

- 在启动时按住此按钮，直到绿色 LED 灯开始闪烁，松开按钮即可重置 RouterOS 配置。
- 继续按住复位按钮，直到 LED 变为常亮，然后松开按钮以启用 CAP 模式。设备随后将开始搜索 CAPsMAN 服务器。
- 要使用 [Netinstall](./docs/getting-started/installation-and-upgrade/netinstall/) 实用程序重新安装 RouterOS，请使设备进入 BOOTP 模式。有两个 booter 选项可用：**Regular Booter** 和 **Backup Booter**。建议验证这两个选项，以防其中一个无法正常工作。
  - **Regular Booter：** 要进入 etherboot 模式，请在设备通电并等待 1–2 秒后按下 **Reset** 按钮。
  - **Backup Booter：** 关闭设备电源。按住 **Reset** 按钮，然后打开设备电源。等待 **LED** 序列（闪烁 → 常亮 → 熄灭），然后松开按钮。设备将启动进入 **BOOTP** 模式，准备好使用 **Netinstall** 重新安装 RouterOS。根据型号，这可能通过 **USR、USER、System** 或 **ACT** LED 指示，或通过 SFP 端口 LED 指示。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

## 规格 {#specifications}

| Parameter | Value |
| --- | --- |
| **Product code** | L41G-2axD&FG621-EA |
| **Architecture** | ARM 32bit |
| **CPU** | IPQ-5010, 2 cores, 800 MHz |
| **Switch chip model** | MT7531BE |
| **Operating system** | RouterOS, license 4 |
| **RAM** | 256 MB |
| **Storage** | 128 MB NAND |
| **MTBF** | Approximately 100'000 hours at 25 °C |
| **Wi-Fi speed** | AX600 |
| **Wireless 2.4 GHz** | 802.11b/g/n/ax, 2x2, 4.3 dBi, Wi-Fi 6, 574 Mbit/s |
| **LTE category** | LTE Cat6 (300 Mbit/s downlink, 50 Mbit/s uplink) |
| **LTE FDD bands** | 1 (2100 MHz), 3 (1800 MHz), 5 (850 MHz), 7 (2600 MHz), 8 (900 MHz), 20 (800 MHz), 28 (700 MHz) |
| **LTE TDD bands** | 38 (2600 MHz), 40 (2300 MHz), 41 (2500 MHz) |
| **3G category** | R8 (42.2 Mbit/s downlink, 11.2 Mbit/s uplink) |
| **3G bands** | 1 (2100 MHz), 3 (1800 MHz), 5 (850 MHz), 8 (900 MHz) |
| **SIM slots** | 1 (micro SIM) |
| **Ethernet** | 4 × 1G |
| **DC inputs** | 1 (USB-C) |
| **USB-C input voltage** | 5 V |
| **Max power consumption** | 12 W |
| **Max power consumption without attachments** | 12 W |
| **Cooling type** | Passive |
| **Operating temperature** | 0 °C to +60 °C |
| **IP rating** | IP20 |
| **Mode button** | Yes |
| **Certification** | CE, EAC, ROHS |

有关本产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/hap_ax_lite_lte6

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。
