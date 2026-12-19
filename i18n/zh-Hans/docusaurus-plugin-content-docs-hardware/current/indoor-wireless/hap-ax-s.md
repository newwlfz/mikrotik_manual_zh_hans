---
title: "hAP ax S"
slug: /hap-ax-s
source: https://manual.mikrotik.com/hardware/hap-ax-s
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T16:05:19.696Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/hap-ax-s-7ae7fa7f357cabc3d66eefc1cdd37d36.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![hAP ax S](/img/15dd9306a8f3327b.jpg)

## [hAP ax S](https://mikrotik.com/product/hap_ax_s) (E62iUGS-2axD5axT)

双频 Wi-Fi 6 接入点，配备三链 5 GHz 射频和 2.5 Gigabit SFP 端口。它具有五个 Gigabit 以太网端口、Ether1 上的 PoE-in 和 Ether5 上的 PoE-out、标准 DC 插孔以及一个 USB 端口。机壳可壁挂安装。完整规格和宣传册请参阅 [hAP ax S 产品页面](https://mikrotik.com/product/hap_ax_s)。

## 安全警告 {#safety-warnings}

- 在处理任何设备之前，应了解与电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应按照所有国家法律法规进行处理。
- 设备的安装必须符合当地和国家的电气规范。
- 本设备设计用于机架安装。开始安装前请仔细阅读安装说明。未使用正确的硬件或未遵循正确的操作步骤，可能导致人身危险和系统损坏。
- 本产品设计用于室内安装。使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商认可的电源和附件，这些可在本产品的原始包装中找到。
- 将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 设备发生故障时，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 用户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 供电 {#powering}

设备可通过 DC 插孔或第一个以太网端口供电：

- PoE-in：Ether1 上的无源 PoE，18-28 V。
- DC 插孔：12-28 V。
- PoE-out：Ether5 上的无源 PoE，总电流最高 0.6 A，总功率最高 16.8 W。

包装内附 24 V、1.5 A 电源适配器。无附加设备时最大功耗为 11 W，连接附加设备时为 34 W。

## 快速入门 {#quickstart}

- 确保互联网服务提供商 (ISP) 允许硬件变更并自动分配 IP 地址；
- 将 ISP 线缆连接到 Ethernet1 端口；
- 将设备连接到电源；
- 通过除 Ethernet1 以外的任意端口或无线网络“MikroTik-...”连接到设备（请务必查看贴纸上的无线密码）；
- 使用移动应用程序建立连接。或者，在网页浏览器中使用 WebFig，或使用位于 https://mt.lv/winbox 的“WinBox”配置工具。**提供多种配置方式以确保可访问性；**
- 使用默认 IP 地址 192.168.88.1 在所选的工具中开始配置。如果该 IP 地址不可用，请使用 WinBox 并选择“Neighbors”选项卡查找设备；
- 继续使用 MAC 地址进行连接。用户名为“admin”，没有密码（某些型号请查看贴纸上的用户和无线密码）；
- 选择“Check for updates”按钮，将 RouterOS 更新到最新版本；
- 要手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 在“QuickSet”菜单中设置以下内容：选择您所在的国家，以应用国家法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## 配置 {#configuration}

设备已预配置为路由器。WAN 端口（Ethernet1）受防火墙保护并运行 DHCP Client，而其他所有以太网端口和无线接口均属于 LAN 网桥。

要设置设备，请将运营商线缆连接到 Ethernet1，并将设备接通电源。通过除 Ethernet1 以外的任意以太网端口访问设备，或加入名为“MikroTik-...”的默认 Wi-Fi 网络。Wi-Fi 密码印在设备上的标签中。

可以使用移动应用、Web 浏览器中的 WebFig，或从 https://mt.lv/winbox 获取的 **WinBox** 工具进行连接。使用默认 IP 地址 `192.168.88.1` 配置设备。如果无法访问该地址，请打开 **WinBox**，选择“**Neighbors**”选项卡并查找设备。

如需恢复，请使用复位按钮通过网络重新安装固件。完整配置参考请参阅 [RouterOS 文档](https://mt.lv/help)。

## 扩展槽和端口 {#extension-slots-and-ports}

- 5 个独立的 10/100/1000 千兆以太网端口，支持自动交叉/直连网线校正（Auto MDI/X），因此可以使用直连网线或交叉网线连接其他网络设备。
- 1 个 2.5 千兆 SFP 端口。
- 1 个 USB type-A 端口。

## 按钮和跳线 {#buttons-and-jumpers}

`reset` 按钮有三种功能：

- 在启动期间按住此按钮，直到绿色 LED 指示灯开始闪烁，然后松开按钮以重置 RouterOS 配置。
- 继续按住复位按钮，直到 LED 变为常亮，然后松开以启用 CAP 模式。设备随后将开始搜索 CAPsMAN 服务器。
- 如需使用 [Netinstall](./docs/getting-started/installation-and-upgrade/netinstall/) 工具重新安装 RouterOS，请将设备进入 BOOTP 模式。提供两种 booter 选项：**Regular Booter** 和 **Backup Booter**。建议验证这两个选项，以防其中一个无法工作。
  - **Regular Booter:** 要进入 etherboot 模式，请在设备通电并等待 1–2 秒后按下 **Reset** 按钮。
  - **Backup Booter:** 关闭设备电源。按住 **Reset** 按钮，然后给设备通电。等待 **LED** 序列（闪烁 → 常亮 → 熄灭），然后松开按钮。设备将启动进入 **BOOTP** 模式，准备好使用 **Netinstall** 重新安装 RouterOS。具体取决于型号，这可能会通过 **USR, USER, System** 或 **ACT** LED 指示，或通过 SFP 端口 LED 指示。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

## 规格 {#specifications}

| Parameter | Value |
| --- | --- |
| Product code | E62iUGS-2axD5axT |
| Architecture | ARM 32bit |
| CPU | EN7562CT, Dual-Core, 950 MHz |
| CPU core count | 2 |
| CPU threads count | 2 |
| Switch chip model | EN7523 |
| Operating system | RouterOS, license 4 |
| RAM | 512 MB |
| Storage | 128 MB NAND |
| Operating temperature | -40 °C to +70 °C |
| Wireless 2.4 GHz Max Data Rate | 574 Mbit/s |
| Wireless 2.4 GHz Number of Chains | 2 |
| Wireless 2.4 GHz Standards | 802.11b/g/n/ax |
| Antenna Gain (2.4 GHz) | 5.5 dBi |
| Wireless 2.4 GHz Chip Model | MT7916 |
| Wireless 2.4 GHz Generation | Wi-Fi 6 |
| Wireless 5 GHz Max Data Rate | 2400 Mbit/s |
| Wireless 5 GHz Number of Chains | 3 |
| Wireless 5 GHz Standards | 802.11a/n/ac/ax |
| Antenna Gain (5 GHz) | 6.5 dBi |
| Wireless 5 GHz Chip Model | MT7976 |
| Wireless 5 GHz Generation | Wi-Fi 6 |
| Wi-Fi speed | AX3000 |
| Ethernet | 5 |
| PoE-out | 1 (Ether5) |
| SFP port | 1 × SFP (2.5G supported) |
| USB ports | 1 × USB Type-A |
| USB power reset | Yes |
| Max USB current | 1 A |
| DC inputs | 2 (DC jack, PoE-IN) |
| DC jack input voltage | 12–28 V |
| PoE in | Passive PoE |
| PoE in voltage | 18–28 V |
| PoE-out ports | Ether5 (Passive PoE) |
| PoE-out max current | 0.6 A |
| PoE-out total power | 16.8 W |
| Max power consumption | 34 W |
| Max power consumption without attachments | 11 W |
| IP rating | IP20 |
| Other | CPU temperature monitor |

For more information about this product, specifications and pictures please visit our web page: https://mikrotik.com/product/hap_ax_s

## Operating system support

The device supports RouterOS v7 and above. The specific factory-installed version is listed in `/system resource`. Other operating systems have not been tested.

## Safety notice

To avoid pollution of the environment, please separate the device from household waste and dispose of it in a safe manner, such as in designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.
