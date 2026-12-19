---
title: "Chateau LTE18 ax"
slug: /chateau-lte18-ax
source: https://manual.mikrotik.com/hardware/chateau-lte18-ax
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T20:27:22.131Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![Chateau LTE18 ax](/img/38e74cc92402c55b.jpg)

## [Chateau LTE18 ax](https://mikrotik.com/product/chateaulte18_ax) (S53UG+5HaxD2HaxD-TC&EG18-EA)

最好的家用 AP 又更进一步。Chateau LTE18 的第 6 代版本。无线速度大幅提升，CPU 性能改进，现在还配备了 2.5 Gigabit Ethernet！完整规格和宣传册请参阅 [Chateau LTE18 ax 产品页面](https://mikrotik.com/product/chateaulte18_ax)。

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，应了解电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家法律和法规。
- 设备的安装必须符合当地和国家的电气规范。
- 未使用正确的硬件或未遵循正确的操作步骤，可能对人员造成危险并损坏系统。
- 本产品设计为室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商认可的电源和附件，这些可在本产品的原包装中找到。
- 在将系统连接到电源之前，请阅读安装说明。
- 无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 如果设备发生故障，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家的法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

按照以下快速步骤设置设备：

![Chateau 5G ax rear ports connected to a power adapter and a computer](/img/cbc5361d4144eab4.webp)

- 将外部天线连接到 SMA 连接器（包装内随附天线，请参阅“天线使用”）；
- 将 micro SIM 卡插入设备下方的插槽，包装内不随附 SIM 卡；

![Chateau 5G ax inserting a micro SIM card into the slot, arrow showing direction](/img/9619076cdc698366.webp)

- 将设备连接到电源；
- 通过任一以太网端口或无线网络“MikroTik-...”连接到设备（请务必查看贴纸上的无线密码）；
- 使用移动应用程序建立连接。或者，在 Web 浏览器中使用 WebFig，或通过 https://mt.lv/winbox 使用“WinBox”配置工具。**提供多种配置方式以确保可访问性；**
- 在所选工具中使用默认 IP 地址 192.168.88.1 开始配置。如果该 IP 地址不可用，请使用 WinBox 并选择“Neighbors”选项卡查找设备；
- 通过 MAC 地址继续连接。用户名为“admin”，没有密码（或者，对于某些型号，请查看贴纸上的用户密码和无线密码）；
- 选择“Check for updates”按钮，将 RouterOS 更新到最新版本。必须插入有效的 SIM 卡或设置 eSIM，并具备可用的互联网连接，更新才能正常工作；
- 要手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将已下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保最佳性能、稳定性和安全更新；
- 在“QuickSet”菜单中设置以下内容：选择所在国家，以应用国家法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## 使用移动应用程序连接 {#connecting-with-a-mobile-app}

使用智能手机通过 WiFi 访问路由器。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 插入 SIM 卡并为设备通电。
- 使用智能手机扫描二维码，然后选择所需操作系统。
- 连接到无线网络。SSID 以 MikroTik 开头，并包含设备 MAC 地址的最后几位。
- 打开应用程序。
- 默认情况下，IP 地址和用户名已预先填入。
- 选择 Connect 以通过无线网络建立与设备的连接。
- 选择 Quick setup，应用程序将通过几个简单步骤引导您完成所有基本配置设置。
- 可使用高级菜单完整配置所有必要设置。

## 扩展槽和端口 {#extension-slots-and-ports}

![Chateau 5G ax rear view with numbered ports and parts, 1 to 8](/img/448fe884f3fe7820.webp)

- 复位按钮。
- DC 电源插孔 2.0 mm。
- 五个千兆端口，支持自动交叉/直通线缆校正（Auto MDI/X）。可使用直通线或交叉线连接其他网络设备。
- USB type-A。
- Micro SIM 卡插槽。
- 模式按钮。
- 带天线的型号不提供外置 SMA 天线接口的盖板。
- WPS Sync 按钮。
- 产品代码 S53UG+5HaxD2HaxD-TC&EG18-EA。
- CPU 四核 IPQ-6010 1.8 GHz。
- CPU 架构 ARM 64 位。
- RAM 大小 1 GB。
- RAM 类型 DDR3L。
- 存储 128 MB，NAND。
- 1G 以太网端口数量 4。
- 2.5G 以太网端口数量 1。
- Micro SIM 插槽 1。
- USB 1 个 USB 3.0 type A。
- 交换芯片型号 IPQ-6010。
- 无线接口型号 QCN-5022（2.4 GHz），QCN-5052（5 GHz）。
- 无线 2.4 GHz 802.11ax 双链，5 GHz 802.11ax 双链。
- 无线天线最大增益 2.4 GHz（3 dBi），5 GHz（6 dBi）。
- LTE 类别 18（下行 1.2Gbps，上行 150Mbps）。
- LTE 调制解调器 EG18-EA。
- TAC 86981604。
- LTE 天线增益 4 dBi。
- LTE FDD 频段 1（2100MHz）/ 3（1800MHz）/ 5（850MHz）/ 7（2600MHz）/ 8（900 MHz）/ 20（800MHz）/ 28（700MHz）。
- LTE TDD 频段 38（2600MHz）/ 40（2300MHz）/ 41（2500MHz）。
- 3G 类别 R8（下行 42.2Mbps，上行 11.2Mbps）。
- 3G 频段 1（2100MHz）/ 3（1800MHz）/ 5（850MHz）/ 8（900MHz）。
- 尺寸 240 x 156 x 44 mm。
- 操作系统 RouterOS v7，许可级别 4。
- 工作温度 -40°C 至 +65°C。

## 安装 {#mounting}

该设备设计用于室内，可放置在桌面上使用。

应使用 CAT5 屏蔽网线。使用和安装此设备时，请注意最大允许暴露量（MPE）安全距离，辐射体与身体之间的距离至少为 20 cm。

## 供电 {#powering}

- 直流输入数量 1。
- DC jack 输入电压 12-28 V。
- 电源适配器标称电压 24 V。
- 电源适配器标称电流 1.2 A。
- 不带附件时的最大功耗 16 W。
- 最大功耗 19 W。

## 配置 {#configuration}

可通过 WebFig、WinBox 工具 https://mt.lv/winbox 或移动应用，使用 Web 浏览器进行配置。提供多种方式以确保可访问性。

- 要访问 WebFig，请在浏览器中打开 http://192.168.88.1。
- 对于 WinBox，请下载该工具，转到 Neighbors 选项卡，然后选择 MAC 地址。默认用户名为“admin”，**请在设备贴纸上查找密码**。
应经常检查更新，以确保 RouterOS 软件保持最新，从而获得最佳性能和稳定性。在 WinBox 或 WebFig 中选择“Check for updates”按钮，以更新到最新版本。

必须插入有效的 SIM 卡或设置 eSIM，并保持互联网连接处于活动状态，更新才能生效。

RouterOS 提供了本文档所述内容之外的广泛配置选项。建议访问 https://mt.lv/help 了解这些功能。

为便于恢复，可以启动设备以重新安装，请参阅 (link) 章节。

## 模式按钮 {#mode-button}

模式按钮位于设备背面右侧。
模式按钮的默认配置为 dark mode，即关闭所有 LED。可在 RouterOS 中配置该按钮，使其运行任意用户指定的脚本。

## 同步按钮 {#sync-button}

同步按钮位于设备顶部。如果已在无线接口上配置 WPS Sync 按钮，则可使用该按钮连接新客户端。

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

Netinstall
执行 Netinstall 时，请确保使用最新 v7 版本的 RouterOS。将 RouterOS 软件更新至最新版本，可确保获得最佳性能、稳定性和安全更新。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

- ADAPT1_ EU/US 开关电源 24V，1.2A。
- CAB3_ CAT5E UTP 扁平网线，8P8C，AWG32，1.5m。

## 天线使用 {#antenna-usage}

SMA 连接器用于 LTE 天线。

外部天线插孔位于设备背面。设备随附已连接的无线天线，包装内不提供 LTE 天线。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。
