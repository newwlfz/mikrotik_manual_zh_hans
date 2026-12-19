---
title: "Chateau LTE7"
slug: /chateau-lte7
source: https://manual.mikrotik.com/hardware/chateau-lte7
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T20:27:22.131Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![Chateau LTE7](/img/6377b78b1bf1ee45.jpg)

## [Chateau LTE7](https://mikrotik.com/product/chateau_lte7) (D53G-5HacD2HnD-TC&R11e-LTE7)

最通用的家用路由器，配备全新的 CAT7 调制解调器和高速四核 CPU，可满足家庭网络的所有安全和管理任务。双频双链 Wi-Fi、5 个千兆端口以及 RouterOS v7 的全部功能，价格却比上一代 LTE6 版本低得多。非常适合安全的 VPN 工作、家庭办公室，或兼顾功能与美观的小型企业网络。完整规格和手册请参阅 [Chateau LTE7 产品页面](https://mikrotik.com/product/chateau_lte7)。

## 快速入门 {#quickstart}

按照以下快速步骤设置设备：

![Chateau 5G ax rear ports connected to a power adapter and a computer](/img/cbc5361d4144eab4.webp)

- 按设备上的指示将 SIM 卡插入卡槽；

![Chateau 5G ax inserting a micro SIM card into the slot, arrow showing direction](/img/9619076cdc698366.webp)

- 将设备连接到电源；
- 通过任意一个以太网端口或无线网络“MikroTik-...”连接到设备（请务必查看贴纸上的无线密码）；
- 使用移动应用建立连接。或者，在网页浏览器中使用 WebFig，或通过 https://mt.lv/winbox 使用“WinBox”配置工具。**提供多种配置方式，确保可访问性；**
- 在所选工具中使用默认 IP 地址 192.168.88.1 开始配置。如果该 IP 地址不可用，请使用 WinBox 并选择“Neighbors”选项卡查找设备；
- 继续使用 MAC 地址进行连接。用户名为“admin”，没有密码（对于某些型号，请查看贴纸上的用户密码和无线密码）；
- 选择“Check for updates”按钮并将 RouterOS 更新到最新版本。要使更新正常工作，必须插入有效的 SIM 卡并具备可用的互联网连接；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保最佳性能、稳定性和安全更新；
- 在“QuickSet”菜单中设置以下内容：选择国家/地区，以应用国家/地区法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## 使用移动应用程序连接 {#connecting-with-a-mobile-app}

使用智能手机通过 WiFi 访问路由器。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 按设备上的指示将 SIM 卡插入卡槽，然后打开设备电源；如需使用 eSIM，请参阅 eSIM 章节；
- 扫描二维码并选择所需操作系统。
- 安装并打开应用程序。
- 选择 Connect，通过无线网络与设备建立连接（无线密码请查看标签）。
- 用户名为“**admin**”，没有密码（部分型号请查看标签上的用户密码和无线密码）。
- 选择 Quick Setup，应用程序将通过几个简单步骤引导您完成所有基本配置设置。
- 高级菜单可用于完整配置所有必要设置。

## 扩展槽和端口 {#extension-slots-and-ports}

![Chateau 5G ax rear view with numbered ports and parts, 1 to 8](/img/448fe884f3fe7820.webp)

- 用于 Micro SIM 卡的（链接）。
- Mode 按钮。
- 带天线的型号不提供外部 SMA 天线接口的盖板。
- WPS（链接）

## 规格 {#specifications}

| **Parameter** | **Value** |
| --- | --- |
| **Product Code** | D53G-5HacD2HnD-TC&R11e-LTE7 |
| **Architecture** | ARM 32bit |
| **CPU** | IPQ-4019 |
| **CPU Core Count** | 4 |
| **CPU Threads Count** | 4 |
| **CPU Frequency** | 448–896 (auto) MHz |
| **Switch Chip Model** | IPQ-4019 |
| **RAM** | 256 MB |
| **Storage** | 16 MB FLASH |
| **RouterOS License** | Level 4 |
| **Operating System** | RouterOS v7 |
| **MTBF** | Approximately 200,000 hours at 25°C |
| **Operating Temperature** | -40°C to +70°C |
| **10/100/1000 Ethernet Ports** | 5 |
| **SIM Slots** | 1 (Micro SIM) |
| **USB Ports** | 1 × USB Type-A (power reset supported, max 1 A) |
| **Wireless 2.4 GHz** | 300 Mbit/s, 2 chains, 802.11b/g/n, 2 dBi, Wi-Fi 4 |
| **Wireless 5 GHz** | 867 Mbit/s, 2 chains, 802.11a/n/ac, 4 dBi, Wi-Fi 5 |
| **3G Category** | R8 (DL 42.2 Mbps / UL 5.76 Mbps) |
| **3G Bands** | 1 (2100 MHz) / 3 (1800 MHz) / 5 (850 MHz) / 8 (900 MHz) |
| **LTE Category** | 7 (DL 300 Mbps / UL 100 Mbps), 2×2 DL / 1×1 UL |
| **LTE modem** | R11e-LTE7 |
| **TAC** | 35312597 |
| **MIMO DL** | 2x2 |
| **MIMO UL** | 1x1 |
| **LTE Bands (FDD)** | 1 (2100 MHz) / 3 (1800 MHz) / 5 (850 MHz) / 7 (2600 MHz) / 8 (900 MHz) / 20 (800 MHz) / 28 (700 MHz) |
| **LTE Bands (TDD)** | 38 (2600 MHz) / 40 (2300 MHz) / 41 (2500 MHz) |
| **DC Inputs** | 1 (DC jack) |
| **DC Voltage** | 12–28 V |
| **Max Power Consumption** | 20 W |
| **Max Power (no attachments)** | 14.1 W |
| **Cooling** | Passive |
| **Other** | Mode button |
| **Dimensions** | 240 x 156 x 44 mm |
| **Certifications** | CE, EAC, ROHS |
| **Ingress Protection** | IP20 |

## 支持的 2xCA 组合 {#supported-2xca-combinations}

| **Parameter** | **Value** |
| --- | --- |
| B1+B1/3/5/7/8/20/28/32/40/41 (100MHz) | B20+B1/3/7/32/38/40 |
| B3+B1/3/5/7/8/20/28/32/40/41 (100MHz) | B28+B1/3/5/7/32 |
| B5+B1/3/5/7/28/40/41 (100MHz) | B38+B38 |
| B7+B1/3/5/8/20/28 | B40+B40 |
| B8+B1/3/7/20/32/40/41 (100MHz) | B41+B41 (100MHz) |

## 支持的 2×CA（UL）LTE 频段（仅限带内连续） {#supported-2ca-ul-lte-bands-intra-band-contiguous-only}

| **Parameter** | **Value** |
| --- | --- |
| B1+B1 | B8+B8 |
| B3+B3 | B38+B38 |
| B5+B5 | B40+B40 |
| B7+B7 | B41+B41 |

## 无线规格 {#wireless-specifications}

| Rate (2.4 GHz) | **Tx (dBm)** | **Receive Sensitivity** |
| --- | --- | --- |
| 1MBit/s | 23 | -100 |
| 11MBit/s | 23 | -94 |
| 6MBit/s | 24 | -96 |
| 54MBit/s | 21 | -80 |
| MCS0 | 24 | -96 |
| MCS7 | 20 | -75 |
| MCS9 | 19 | -70 |
| MCS11 | 17 | -67 |

| Rate (5 GHz) | **Tx (dBm)** | **Receive Sensitivity** |
| --- | --- | --- |
| 6MBit/s | 24 | -96 |
| 54MBit/s | 21 | -80 |
| MCS0 | 24 | -96 |
| MCS7 | 20 | -75 |
| MCS9 | 19 | -70 |
| MCS11 | 17 | -67 |

## 安装 {#mounting}

该设备设计用于室内，可放置在桌面上使用。

应使用 CAT5 屏蔽网线。使用和安装此设备时，请注意最大允许暴露量（MPE）安全距离，辐射体与身体之间的距离至少为 20 cm。

## 配置 {#configuration}

可通过 WebFig、WinBox 工具 https://mt.lv/winbox 或 (link) 使用 Web 浏览器完成配置。提供多种方式以确保可访问性。

- 要访问 WebFig，请在浏览器中打开 http://192.168.88.1。
- 对于 WinBox，请下载该工具，转到 Neighbors 选项卡，然后选择 MAC 地址。默认用户名为“admin”，**密码请查看设备贴纸**。
应经常检查更新，以确保 RouterOS 软件保持最新，从而获得最佳性能和稳定性。在 WinBox 或 WebFig 中选择“Check for updates”按钮，即可更新到最新版本。

必须插入有效的 SIM 卡并保持 Internet 连接，更新才能生效。

除本文档所述内容外，RouterOS 还提供许多其他配置选项。详情请访问 https://mt.lv/help。如需恢复，可将设备启动至重新安装模式。相关说明请参阅 (link) 章节。

## 模式按钮 {#mode-button}

Mode 按钮位于设备背面右侧。默认情况下，Mode 按钮配置为控制深色模式。

要关闭所有 LED，请短按一次 Mode 按钮。要重新开启 LED，请再次按下该按钮。

该按钮也可在 RouterOS 中配置为执行用户定义的脚本。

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
根据系统 LED 颜色表示的蜂窝连接技术：
红色：GSM
黄色：3G
蓝色：LTE
绿色：5G NSA
紫色：5G SA

当 LTE 未连接到网络时，系统 LED 将闪烁红色，表示 LTE 连接存在问题。如果 LTE 接口被有意禁用（未使用），系统 LED 将常亮蓝色。

## SIM 卡槽使用 {#sim-slot-usage}

![Three SIM cards: small card in an adapter, micro SIM with a check mark, large card with a cross](/img/a0db691ac4861274.webp)

SIM 卡槽设计用于 Micro SIM 卡。
Nano SIM 卡的厚度不同，不建议配合适配器使用。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 启动时按住此按钮，直至绿色 LED 指示灯开始闪烁，然后松开按钮以重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开即可开启 CAP 模式。设备随后会查找 CAPsMAN 服务器（共 10 秒）。
- 要使用 Netinstall 工具重新安装 RouterOS，请使设备进入 BOOTP 模式。有两种可用的引导程序：常规引导程序和备用引导程序。常规引导程序：打开设备电源，等待 1-2 秒，然后按住 Reset 按钮。等待系统 LED 闪烁绿色，然后变为常亮“On”。当绿色 LED 变为“Off”时，松开 Reset 按钮，设备将进入 BOOTP 模式。
- 备用引导程序：关闭设备电源，按住 Reset 按钮，然后打开设备电源。等待系统 LED 闪烁绿色，然后变为常亮“On”。当绿色 LED 变为“Off”时，松开 Reset 按钮，设备将使用备用引导程序进入 BOOTP 模式。
无论使用上述哪个选项，如果在设备通电前按下按钮，系统将加载备用 RouterBOOT 加载程序。可用于 RouterBOOT 调试和恢复。

NetinstallWhen执行 Netinstall 时，确保 ROS 文件和 Netinstall 软件均使用最新的 v7 版本。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

- ADAPT1_ EU/US 开关电源 24V，1.2A。
- CAB3_ CAT5E UTP 扁平网线，8P8C，AWG32，1.5m。

## 拆下后盖以接触 PCB {#removing-back-cover-to-access-pcb}

如需接触 PCB，可拆下后盖。

- 拆下中心螺丝；
![Chateau 5G ax 背面，红色箭头指向螺丝和撬开后盖的边缘](/img/3c40f644b6453592.webp)
- 使用小螺丝刀在标记位置撬开后盖；
- 继续向上撬开；
![Chateau 5G ax 侧视图，红色箭头指向后盖边缘](/img/ef5c2817560d190a.webp)
- 最后取下整个后盖。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

有关重要的安全说明和法规认证，请参阅每个产品对应的 Safety and Regulatory Information 文档：转到：Documents→ Safety and Regulatory Information
