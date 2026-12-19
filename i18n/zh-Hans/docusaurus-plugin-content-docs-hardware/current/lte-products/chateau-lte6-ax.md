---
title: "Chateau LTE6 ax"
slug: /chateau-lte6-ax
source: https://manual.mikrotik.com/hardware/chateau-lte6-ax
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T20:27:22.131Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![Chateau LTE6 ax](/img/a5d7e76735358694.webp)

## [Chateau LTE6 ax](https://mikrotik.com/product/chateau_lte6_ax) (S53UG+5HaxD2HaxD-TC&FG621-EA)

Chateau 是一款家用路由器，配合蜂窝网络运营商的 SIM 卡使用。完整规格和产品手册请参阅 [Chateau LTE6 ax 产品页面](https://mikrotik.com/product/chateau_lte6_ax)。

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，请了解电气电路相关的危险，并熟悉预防事故的标准做法。
- 本产品的最终处置应遵循所有国家和地区的法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计为室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商批准的电源和附件，这些可在本产品的原包装中找到。
- 在将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家的法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

按照以下快速步骤设置设备：

![Chateau 5G ax rear ports connected to a power adapter and a computer](/img/cbc5361d4144eab4.webp)

- 将计算机连接到其中一个以太网端口；
- 可选：将外置天线连接到 SMA 连接器（包装中不提供天线，请参阅“”）；
- 将 micro SIM 卡插入设备下方的插槽；

![Chateau 5G ax inserting a micro SIM card into the slot, arrow showing direction](/img/9619076cdc698366.webp)

- 将电源适配器连接到 DC 插孔；
- 设备通电且 PC 已连接到设备后，在网页浏览器中打开 http://192.168.88.1 以开始配置；
- 用户名：a*dmin*，默认没有密码，将自动登录到 Quick Set 界面（对于某些型号，请查看贴纸上的用户密码和无线密码）；
- 在右侧选择 (*Check_for_updates*) 并将 RouterOS 软件更新到最新版本，以更新设备。必须插入有效的 SIM 卡；
- 要手动更新设备，请访问 mikrotik.com，选择型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 (**WebFig**) (**Files**) 菜单并重启设备；
- 将 RouterOS 软件更新到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 要自定义无线网络，可在“Network Name”字段中更改 SSID；
- 在 (**QuickSet**) 菜单中设置以下内容：选择国家/地区，以应用国家/地区法规设置；
- 在“WiFi Password”字段中设置无线网络密码，密码必须至少包含八个字符；
- 在右下方的“Password”字段中设置路由器密码，并在“Confirm Password”字段中再次输入，下次登录时将使用该密码；
- 选择“Apply Configuration”以保存更改。

## 使用移动应用程序连接 {#connecting-with-a-mobile-app}

使用智能手机通过 WiFi 访问路由器。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 插入 SIM 卡并打开设备电源。
- 使用智能手机扫描二维码，并选择所需的操作系统。
- 连接到无线网络。SSID 以 MikroTik 开头，并包含设备 MAC 地址的最后几位数字。
- 打开应用程序。
- 默认情况下，IP 地址和用户名已预先填入。
- 选择 Connect，通过无线网络建立与设备的连接。
- 选择 Quick setup，应用程序将通过几个简单步骤引导你完成所有基本配置设置。
- 高级菜单可用于完整配置所有必要的设置。

## 规格 {#specifications}

- 产品代码 S53UG+5HaxD2HaxD-TC&FG621-EA
- CPU 四核 IPQ-6010 1.8 GHz
- CPU 架构 ARM 64 位
- CPU 核心数 4
- RAM 容量 1 GB
- RAM 类型 DDR3L
- 存储 128 MB，NAND
- 1G 以太网端口数量 4
- 2.5G 以太网端口数量 1
- USB 1 个 USB 2.0 A 型端口
- 交换芯片型号 IPQ-6010
- 无线 2.4 GHz 802.11b/g/n/ax 双链，5 GHz 802.11a/n/ac/ax 双链
- 无线天线最大增益 2.4 GHz - 2 dBi，5 GHz - 4 dBi
- 天线波束宽度 360°
- LTE 类别 6（300Mbit/s 下行，50Mbit/s 上行）
- LTE 调制解调器 FG621-EA
- TAC 86335904
- MIMO DL 2x2
- MIMO UL 1x1
- LTE FDD 频段 1（2100MHz）/ 3（1800MHz）/ 5（850MHz）/ 7（2600MHz）/ 8（900 MHz）/ 20（800MHz）/ 28（700MHz）
- 3G 类别 R8（42.2Mbps 下行，11.2Mbps 上行）
- 3G 频段 1（2100MHz）/ 3（1800MHz）/ 5（850MHz）/ 8（900MHz）
- 尺寸 240 x 156 x 44 mm
- 操作系统 RouterOS v7，许可证级别 4
- 工作温度 -40°C 至 +70°C

## 安装 {#mounting}

该设备设计用于室内，可放置在桌面上使用。

应使用 CAT5 屏蔽网线。使用和安装此设备时，请注意最大允许暴露量（MPE）安全距离，辐射体与身体之间的距离至少为 20 cm。

## 供电 {#powering}

设备可通过适配器供电：

- 直流电源插孔直连输入（外径 5.5 mm、内径 2 mm，母头，正极插针）12-28 V DC⎓。
- 最大负载下的功耗可达 13 W，加装模块后可达 17 W。

## 配置 {#configuration}

应经常检查更新，以获取 RouterOS 软件的最新更新，从而确保最佳性能和稳定性。
除本文档所述内容外，RouterOS 还包含许多配置选项。建议从这里开始熟悉各项功能：https://mt.lv/help 如果无法建立 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接设备的 MAC 地址（默认情况下，来自 Internet 端口的所有访问均被阻止）。
为便于恢复，可将设备启动以进行重新安装，详情请参阅“”一节。

## 模式按钮 {#mode-button}

Mode 按钮位于设备背面右侧（参见“”）
Mode 按钮的默认配置为深色模式，即关闭所有 LED。可在 RouterOS 中配置该按钮，使其运行任意用户指定的脚本。

## 同步按钮 {#sync-button}

Sync 按钮位于设备顶部。WPS Sync 按钮若已在无线接口上配置，可用于连接新客户端。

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

Netinstall
执行 Netinstall 时，请确保 RouterOS 和 Netinstall 均使用最新的 v7 版本。将 RouterOS 软件更新到最新版本可确保获得最佳性能、稳定性和安全更新。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

- EU/US 开关电源 24 V ⎓，1.2 A。
- CAT5E UTP 扁平线缆，8P8C，AWG32，1.5 m，黑色

## 天线使用 {#antenna-usage}

SMA 接口用于 LTE 天线。

外置天线插槽位于设备背面。设备随附已连接的无线天线，包装中不提供 LTE 天线。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废物处置场。请熟悉将设备正确运输至所在地区指定处置场的程序。
