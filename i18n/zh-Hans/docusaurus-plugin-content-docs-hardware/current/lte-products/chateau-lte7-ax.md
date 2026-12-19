---
title: "Chateau LTE7 ax"
slug: /chateau-lte7-ax
source: https://manual.mikrotik.com/hardware/chateau-lte7-ax
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T20:27:22.131Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![Chateau LTE7 ax](/img/c33b66ea1ab7cfd4.jpg)

## [Chateau LTE7 ax](https://mikrotik.com/product/chateau_lte7_ax) (S53UG+5HaxD2HaxD-TC&R11e-LTE7)

您青睐的高性能家庭和办公 LTE 路由器现已迎来重大升级。Chateau LTE7 ax 保留了同样强大的硬件、时尚的设计和 Wi-Fi 6 性能，同时配备 LTE Category 7 调制解调器，扩展了频率支持范围，并且价格显著低于上一代 LTE6 ax 版本。完整规格和宣传册请参阅 [Chateau LTE7 ax 产品页面](https://mikrotik.com/product/chateau_lte7_ax)。

## 快速入门 {#quickstart}

按照以下快速步骤设置设备：

![Chateau 5G ax rear ports connected to a power adapter and a computer](/img/cbc5361d4144eab4.webp)

- 将 Micro SIM 卡插入位于设备底部的卡槽；

![Chateau 5G ax inserting a micro SIM card into the slot, arrow showing direction](/img/9619076cdc698366.webp)

- 将设备连接到电源；
- 通过任一以太网端口或无线网络“MikroTik-...”连接到设备（请确保查看贴纸上的无线密码）；
- 使用移动应用程序建立连接。或者，在 Web 浏览器中使用 WebFig，或使用位于 https://mt.lv/winbox 的“WinBox”配置工具。**提供多种配置方法，以确保能够访问设备。**
- 使用默认 IP 地址 192.168.88.1 在所选工具中开始配置。如果该 IP 地址不可用，请使用 WinBox 并选择“Neighbors”选项卡以查找设备；
- 继续使用 MAC 地址进行连接。用户名为“admin”，密码为空（或对于某些型号，请查看贴纸上的用户密码和无线密码）；
- 选择“Check for updates”按钮，并将 RouterOS 更新至最新版本。必须插入有效的 SIM 卡且互联网连接正常；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传至 WebFig 或 WinBox 的“Files”菜单，并重启设备；
- 通过将 RouterOS 软件升级至最新版本，可确保最佳性能、稳定性和安全更新；
- 在“QuickSet”菜单中设置以下内容：选择您所在的国家/地区，以应用国家/地区法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## 使用移动应用程序连接 {#connecting-with-a-mobile-app}

使用智能手机通过 WiFi 访问路由器。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 插入 SIM 卡并开启设备电源。
- 使用智能手机扫描二维码，并选择首选 OS。
- 连接到无线网络。SSID 以 MikroTik 开头，并包含设备 MAC 地址的最后几位数字。
- 打开应用。
- 默认情况下，IP 地址和用户名已预先填入。
- 选择 Connect，通过无线网络建立与设备的连接。
- 选择 Quick setup，应用将通过几个简单步骤引导完成所有基本配置设置。
- 提供高级菜单，可用于完整配置所有必要设置。

## 规格 {#specifications}

| **参数** | **值** |
| --- | --- |
| **产品代码** | S53UG+5HaxD2HaxD-TC&R11e-LTE7 |
| **架构** | ARM 64bit |
| **CPU** | IPQ-6010 |
| **CPU 核心数** | 4 |
| **CPU 线程数** | 4 |
| **CPU 频率** | Auto |
| **交换芯片型号** | IPQ-6010 |
| **RAM** | 1 GB |
| **存储** | 128 MB NAND |
| **RouterOS 许可** | Level 4 |
| **操作系统** | RouterOS v7 |
| **MTBF** | 25°C 下约 200,000 小时 |
| **工作温度** | -40 °C 至 +70 °C |
| **10/100/1000 以太网端口** | 4 |
| **2.5G 以太网端口** | 1 |
| **SIM 卡槽** | 1（Micro SIM） |
| **USB 端口** | 1 × USB Type-A（支持电源复位，最大 1 A） |
| **无线 2.4 GHz** | 574 Mbit/s，2 条空间流，802.11b/g/n/ax，3 dBi，QCN-5022，Wi-Fi 6 |
| **无线 5 GHz** | 1200 Mbit/s，2 条空间流，802.11a/n/ac/ax，6 dBi，QCN-5052，Wi-Fi 6 |
| **3G 类别** | R8（DL 42.2 Mbps / UL 5.76 Mbps） |
| **3G 频段** | 1（2100MHz）/ 3（1800MHz）/ 5（850MHz）/ 8（900MHz） |
| **LTE 类别** | 7（DL 300 Mbps / UL 100 Mbps），2×2 MIMO DL |
| **LTE 调制解调器** | R11e-LTE7 |
| **TAC** | 35312597 |
| **MIMO DL** | 2x2 |
| **MIMO UL** | 1x1 |
| **LTE 频段（FDD）** | 1（2100MHz）/ 3（1800MHz）/ 5（850MHz）/ 7（2600MHz）/ 8（900 MHz）/ 20（800MHz）/ 28（700MHz）/ 32（1500 MHz） |
| **LTE 频段（TDD）** | 38（2600MHz）/ 40（2300MHz）/ 41（2500MHz） |
| **DC 输入** | 1（DC 插孔） |
| **DC 电压** | 12–28 V |
| **最大功耗** | 21.5 W |
| **最大功率（无附件）** | 15.5 W |
| **散热** | 被动 |
| **监控** | CPU 温度、PCB 温度、电压监控 |
| **其他** | 模式按钮 |
| **尺寸** | 240 x 156 x 44 mm |
| **认证** | CE、EAC、RoHS |
| **防护等级** | IP20 |

## 支持的 2xCA 组合 {#supported-2xca-combinations}

| **Parameter** | **Value** |
| --- | --- |
| B1+B1/3/5/7/8/20/28/32/40/41 (100MHz) | B20+B1/3/7/32/38/40 |
| B3+B1/3/5/7/8/20/28/32/40/41 (100MHz) | B28+B1/3/5/7/32 |
| B5+B1/3/5/7/28/40/41 (100MHz) | B40+B40 |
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

可通过 Web 浏览器使用 WebFig、WinBox 工具 https://mt.lv/winbox 或 (link) 进行配置。为确保可访问性，提供了多种方法。

- 要访问 WebFig，请在浏览器中打开 http://192.168.88.1。
- 对于 WinBox，请下载该工具，转到 Neighbors 选项卡，然后选择 MAC 地址。默认用户名为“admin”，**在设备贴纸上查找密码**。
应经常检查更新，以确保 RouterOS 软件保持最新，从而获得最佳性能和稳定性。在 WinBox 或 WebFig 中选择“Check for updates”按钮以更新至最新版本。

必须插入有效的 SIM 卡并具备可用的互联网连接，更新才能正常工作。

除本文档所述内容外，RouterOS 还提供许多其他配置选项。详情请访问 https://mt.lv/help。为进行恢复，设备可启动进入重新安装模式。有关说明，请参阅 (link) 部分。

## 模式按钮 {#mode-button}

Mode 按钮位于设备背面右侧（见 ""）
Mode 按钮的默认配置为深色模式 - 关闭所有 LED。可在 RouterOS 中配置该按钮以运行任何用户指定的脚本。

## 同步按钮 {#sync-button}

“Sync”按钮位于设备顶部。如果在无线接口上配置了“WPS Sync”按钮，则可用其连接新客户端。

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

SIM 卡槽专为 Micro SIM 卡设计。
Nano SIM 卡厚度不同，不建议配合转接器使用。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 启动时按住此按钮，直至绿色 LED 指示灯开始闪烁，然后松开按钮以重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开即可开启 CAP 模式。设备随后会查找 CAPsMAN 服务器（共 10 秒）。
- 要使用 Netinstall 工具重新安装 RouterOS，请使设备进入 BOOTP 模式。有两种可用的引导程序：常规引导程序和备用引导程序。常规引导程序：打开设备电源，等待 1-2 秒，然后按住 Reset 按钮。等待系统 LED 闪烁绿色，然后变为常亮“On”。当绿色 LED 变为“Off”时，松开 Reset 按钮，设备将进入 BOOTP 模式。
- 备用引导程序：关闭设备电源，按住 Reset 按钮，然后打开设备电源。等待系统 LED 闪烁绿色，然后变为常亮“On”。当绿色 LED 变为“Off”时，松开 Reset 按钮，设备将使用备用引导程序进入 BOOTP 模式。
无论使用上述哪个选项，如果在设备通电前按下按钮，系统将加载备用 RouterBOOT 加载程序。可用于 RouterBOOT 调试和恢复。

Netinstall 执行 Netinstall 时，请确保 Netinstall 和 RouterOS 均使用最新的 v7 版本。将 RouterOS 软件更新到最新版本，可确保最佳性能、稳定性和安全更新。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

- 欧盟/美国开关电源 24 V ⎓，1.2 A。
- CAT5E UTP 扁平网线，8P8C，AWG32，1.5 m，黑色。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

有关重要的安全说明和法规认证，请参阅各产品提供的 Safety and Regulatory Information 文档：转至：Documents→ Safety and Regulatory Information
