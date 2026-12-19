---
title: "Chateau 5G R16"
slug: /chateau-5g-r16
source: https://manual.mikrotik.com/hardware/chateau-5g-r16
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T19:58:53.778Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![Chateau 5G R16](/img/203403343d66ae6f.webp)

## [Chateau 5G R16](https://mikrotik.com/product/chateau5gr16) (D53G-5HacD2HnD-TC&RG520F-EU)

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，请了解与电路相关的危险，并熟悉防止事故的标准做法。有关完整规格和宣传册，请参阅 [Chateau 5G R16 产品页面](https://mikrotik.com/product/chateau5gr16)。
- 本产品的最终处置应遵循所有国家和地方法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品仅限室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商批准的电源和附件，这些均可在本产品的原包装中找到。
- 在将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 如果设备发生故障，请断开其电源。最快的断开方法是从电源插座上拔下电源插头。
- 客户有责任遵守当地国家的法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择 (DFS) 要求。所有 MikroTik 无线电设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

按照以下快速步骤设置设备：

![Chateau 5G ax rear ports connected to a power adapter and a computer](/img/cbc5361d4144eab4.webp)

- 将 micro SIM 卡插入设备下方的插槽；

![Chateau 5G ax inserting a micro SIM card into the slot, arrow showing direction](/img/9619076cdc698366.webp)

- 将计算机连接到其中一个以太网端口；
- 将电源适配器连接到 DC 插孔；
- 设备通电且 PC 连接到设备后，在 Web 浏览器中打开 http://192.168.88.1 开始配置（对于某些型号，请查看贴纸上的用户名和无线密码）；
- 用户名：a*dmin*，默认没有密码，系统将自动登录到 Quick Set 界面；
- 应选择右侧的“Check for updates”按钮，并将 RouterOS 软件更新到最新版本，以确保最佳性能和稳定性；必须插入有效的 SIM 卡；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WinBox** 的 **Files** 菜单，然后重启设备。将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 要个性化设置无线网络，可在“Network Name”字段中更改 SSID；
- 在界面左侧的“Country”字段中选择您所在的国家/地区，以应用国家/地区法规设置；
- 在“WiFi Password”字段中设置无线网络密码，密码必须至少包含八个字符；
- 在右下方“Password”字段中设置路由器密码，并在“Confirm Password”字段中重复输入，该密码将用于下次登录；
- 选择“Apply Configuration”以保存更改。

## 使用移动应用程序连接 {#connecting-with-a-mobile-app}

使用智能手机通过 WiFi 访问路由器。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 插入 SIM 卡并为设备通电。
- 使用智能手机扫描二维码，然后选择所需操作系统。
- 连接到无线网络。SSID 以 MikroTik 开头，并包含设备 MAC 地址的最后几位数字。
- 打开应用程序。
- 默认情况下，IP 地址和用户名已预先填写。
- 选择 Connect 以通过无线网络建立与设备的连接。
- 选择 Quick setup，应用程序将通过几个简单步骤引导你完成所有基本配置设置。
- 可使用高级菜单完整配置所有必要的设置。

## 规格 {#specifications}

- 产品代码：D53G-5HacD2HnD-TC&RG520F-EU
- CPU：四核 IPQ-4019 716 MHz
- CPU 架构：ARM 32bit
- CPU 核心数：4
- 内存大小：256 MB
- 内存类型：DDR3L
- 存储：128 MB，NAND
- 1G 以太网端口数量：5
- USB：1 个 USB 2.0 A 型端口
- 交换芯片型号：IPQ-4019
- 无线：2.4 GHz 802.11a/b/g/n 双链路，5 GHz 802.11a/n/ac 双链路
- 无线天线最大增益：2.4 GHz - 3 dBi，5 GHz - 5,5 dBi
- 天线波束宽度：360°
- MIMO 下行：2x2
- MIMO 上行：1x1
- LTE 类别：20（2.0 Gbps 下行，200 Mbps 上行）
- LTE FDD 频段：5 (850MHz) / 20 (800MHz) / 28 (700MHz) / 3 (1800MHz) / 1 (2100MHz) / 7 (2600MHz) / 8 (900 MHz) / 32 (1500 MHz)
- LTE TDD 频段：40 (2300MHz) / 41 (2500MHz) / 42 (3500MHz) / 43 (3700MHz) / 38 (2600MHz)
- 3G 类别：R8（42.2Mbps 下行，5.76Mbps 上行）
- 3G 频段：5 (850MHz) / 8 (900MHz) / 1 (2100MHz)
- TAC：86945405
- 尺寸：240 x 156 x 44 mm
- 操作系统：RouterOS v7，许可证级别 4
- IP 20
- 工作温度：-40°C 至 +70°C

## 扩展槽和端口 {#extension-slots-and-ports}

![Chateau 5G ax rear view with numbered ports and parts, 1 to 8](/img/448fe884f3fe7820.webp)

- 复位按钮。
- DC 电源插孔 2.0 mm。
- 五个千兆端口，支持自动交叉/直通线缆校正（Auto MDI/X）。可使用直通线或交叉线连接其他网络设备。
- USB type-A。
- 用于 Micro SIM 卡的 SIM 插槽。
- 模式按钮。
- 带天线的型号不随附外置 SMA 天线接口盖。
- WPS Sync 按钮。
- 集成无线模块，工作于 2.4 GHz，802.11b/g/n 协议。天线增益 3 (dBi)。
- 集成无线模块，工作于 5 GHz，802.11a/n/ac 协议。天线增益 5.5 (dBi)。

## 安装 {#mounting}

该设备设计用于室内，可放置在桌面上使用。

应使用 Cat5 屏蔽线缆。使用和安装此设备时，请注意最大允许暴露（MPE）安全距离，辐射源与身体之间至少保持 20 cm 距离。

## 供电 {#powering}

设备可通过适配器供电：

- 直接输入电源插孔（外径 5.5 mm、内径 2 mm，母头，正极插针插头）12-28 V DC⎓。
最大负载下功耗可达 15 W，连接附加设备时可达 25 W。

## 配置 {#configuration}

建议经常检查更新，以获取 RouterOS 软件的最新更新，确保最佳性能和稳定性。
RouterOS 除了本文档所述内容外，还包含许多配置选项。建议从此处开始熟悉各种可用选项：https://mt.lv/help 如果无法使用 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，Internet 端口的所有访问均被阻止）。
为进行恢复，可以启动设备以重新安装，请参阅“按钮和跳线”一节。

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
- 系统 LED，带用于指示蜂窝调制解调器状态的备用模式。
- 信号强度。

### 系统 LED 备用调制解调器模式指示 {#system-led-alternate-modem-mode-indications}

启用蜂窝调制解调器接口后，系统 LED 具有备用指示：

红色闪烁 - 未插入 SIM 卡

黄色 - 已建立 3G 模式连接

蓝色 - 已建立 LTE 模式连接

绿色 - 已建立 5G NSA 模式连接

紫色 - 已建立 5G SA 模式连接

blinking - 正在建立连接，调制解调器已注册到蜂窝网络，APN 尚未激活

## SIM 卡槽使用 {#sim-slot-usage}

![Three SIM cards: small card in an adapter, micro SIM with a check mark, large card with a cross](/img/a0db691ac4861274.webp)

SIM 卡槽设计用于 Micro SIM 卡。
Nano SIM 卡厚度不同，不建议配合适配器使用。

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

- ADAPT1_ EU/US Switching Power Supply 24V, 1.2A.
- CAB3_ CAT5E UTP Flat Cable, 8P8C, AWG32, 1.5m.
There is no SMA connectors or antennas for this device.

## Operating system support

The device supports RouterOS v7 and above. The specific factory-installed version is listed in `/system resource`. Other operating systems have not been tested.

To avoid pollution of the environment, separate the device from household waste and dispose of it in a safe manner, such as in designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.
