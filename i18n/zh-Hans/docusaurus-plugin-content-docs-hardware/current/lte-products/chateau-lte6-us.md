---
title: "Chateau LTE6-US"
slug: /chateau-lte6-us
source: https://manual.mikrotik.com/hardware/chateau-lte6-us
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T20:27:22.131Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![Chateau LTE6-US](/img/da26ad150e7e6e72.jpg)

## [Chateau LTE6-US](https://mikrotik.com/product/chateau_lte6_us) (D53G-5HacD2HnD-TC&EG06-A)

经美国运营商认证（AT&T、T-Mobile）的家庭接入点，支持 LTE6，速率最高可达 300 Mbps。配备 5 个千兆以太网端口、强劲的四核 CPU 和清新雅致的设计，该设备是大多数家庭的理想之选。完整规格和宣传册请参阅 [Chateau LTE6-US 产品页面](https://mikrotik.com/product/chateau_lte6_us)。

Chateau 是一款家用路由器，需配合蜂窝网络运营商的 SIM 卡使用。

## 安全警告 {#safety-warnings}

- 在操作任何设备前，应了解电路相关危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵守所有国家法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计用于室内安装。请将本产品远离水、火、潮湿或高温环境。
- 仅使用制造商认可的电源和配件，这些可在本产品的原包装中找到。
- 将系统连接到电源前，请阅读安装说明。
- 因设备使用不当，无法保证不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

按照以下快速步骤设置设备：

![Chateau 5G ax rear ports connected to a power adapter and a computer](/img/cbc5361d4144eab4.webp)

- 将计算机连接到任一以太网端口；
- 可选：将外置天线连接到 SMA 连接器（包装中不附带天线，请参阅“(link)”）；
- 将 micro SIM 卡插入设备下方的卡槽；

![Chateau 5G ax inserting a micro SIM card into the slot, arrow showing direction](/img/9619076cdc698366.webp)

- 将电源适配器连接到 DC 插孔；
- 设备通电且 PC 已连接到设备后，在 Web 浏览器中打开 http://192.168.88.1 开始配置；
- 用户名：a*dmin*，默认无密码，将自动登录到 Quick Set 页面（某些型号请在标签上查看用户和无线密码）；
- 应单击右侧的“Check for updates”按钮，并将 RouterOS 软件更新到最新版本，以确保最佳性能和稳定性；必须插入有效的 SIM 卡；
- 要手动更新设备，请访问 https://mikrotik.com/download
- 选择适用于此设备的 ARM 软件包，并将其下载到 PC。
- 将下载的软件包上传到 WebFig 的“Files”菜单，然后重启设备。
- 将 RouterOS 软件更新到最新版本可确保获得最佳性能、稳定性和安全更新。
- 要个性化无线网络，可在“Network Name”字段中更改 SSID；
- 在屏幕左侧的“Country”字段中选择所在国家/地区，以应用国家/地区法规设置；
- 在“WiFi Password”字段中设置无线网络密码，密码至少包含 8 个字符；
- 在右下方的“Password”字段中设置路由器密码，并在“Confirm Password”字段中再次输入；下次登录时将使用该密码；
- 选择“Apply Configuration”保存更改。

## 使用移动应用程序连接 {#connecting-with-a-mobile-app}

使用智能手机通过 WiFi 访问路由器。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 插入 SIM 卡并为设备通电。
- 使用智能手机扫描二维码，选择所需操作系统。
- 连接到无线网络。SSID 以 MikroTik 开头，并包含设备 MAC 地址的最后几位数字。
- 打开应用程序。
- 默认情况下，IP 地址和用户名已预先填写。
- 选择 Connect，通过无线网络建立与设备的连接。
- 选择 Quick setup，应用程序将通过几个简单步骤引导您完成所有基本配置设置。
- 可使用高级菜单来完整配置所有必要设置。

## 规格 {#specifications}

- 产品代码 D53G-5HacD2HnD-TC&EG06-A
- CPU IPQ-4019 488-896 MHz 自动
- CPU 架构 ARM 32bit
- CPU 核心数 4
- 内存容量 256 MB
- 内存类型 DDR3L
- 存储 16 MB，Flash
- 1G 以太网端口数量 5
- USB 1 个 USB 2.0 A 型端口
- 交换芯片型号 IPQ-4019
- 无线 2.4 GHz 802.11b/g/n 双链，5 GHz 802.11a/n/ac 双链
- 无线天线最大增益 2.4 GHz（3 dBi），5 GHz（5.5 dBi）
- 天线波束宽度 360°
- LTE 类别 6（300Mbit/s 下行，50Mbit/s 上行）
- LTE 调制解调器 EG06-A
- TAC 01619900
- LTE FDD 频段 2（1900MHz）/ 4（1700MHz）/ 5（850MHz）/ 7（2600MHz）/ 12（700MHz）/ 13（700 MHz）/ 25（1900MHz）/ 26（850MHz）/ 29（700 MHz）/ 30（2300 MHz）/ 66（1700MHz）
- 3G 类别 R8（42.2Mbps 下行，5.76Mbps 上行）
- 3G 频段 2（1900MHz）/ 5（850MHz）
- 尺寸 240 x 156 x 44 mm
- 操作系统 RouterOS，许可证级别 4
- 工作温度 -40°C 至 +70°C

## 安装 {#mounting}

该设备设计用于室内，可放置在桌面上使用。

应使用 CAT5 屏蔽网线。使用和安装此设备时，请注意最大允许暴露量（MPE）安全距离，辐射体与身体之间的距离至少为 20 cm。

## 供电 {#powering}

设备可通过适配器供电：

- 直接输入电源插孔（外径 5.5 mm、内径 2 mm，母头，正极插针）12-28 V DC⎓。
- 最大负载下的功耗可达 14.3 W，带附件时为 19 W。

## 配置 {#configuration}

应经常检查更新，以获取 RouterOS 软件的最新更新，从而确保最佳性能和稳定性。
除本文档所述内容外，RouterOS 还包含许多配置选项。建议从此处开始熟悉各种可能性：https://mt.lv/help 如果无法使用 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自 Internet 端口的所有访问均被阻止）。
出于恢复目的，可以将设备启动以进行重新安装，请参阅相应章节。

## 模式按钮 {#mode-button}

Mode 按钮位于设备背面右侧（见 ""）
Mode 按钮的默认配置为深色模式：关闭所有 LED。可在 RouterOS 中配置该按钮以运行任意用户指定的脚本。

## 同步按钮 {#sync-button}

Sync 按钮位于设备顶部。如果在无线接口上配置了 WPS Sync 按钮，可用于连接新客户端。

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

NetinstallWhen执行 Netinstall 时，确保 ROS 文件和 Netinstall 软件均使用最新的 v7 版本。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

- EU/US 开关电源 24 V ⎓，1.2 A，28.8 W，86.8 %，VI，线缆：150 cm。
- CAT5E UTP 扁平线缆，8P8C，AWG32，1.5 m，白色。

## LTE 天线使用 {#lte-antenna-usage}

设备背面舱门后有两个外置天线接口。

- 向上拉起舱门将其打开。
- 将 LTE 天线拧到左侧的 SMA 接口上。所用天线接头或任何其他转接器的最大直径为 13 mm。

![Chateau LTE12 tightening an antenna onto an SMA connector](/img/b70ac6f60339b714.webp)

使用一根天线时，连接到左侧的 SMA 接口（ANT1）。
仅在使用两根天线时，才能连接到右侧的 SMA 接口（ANT4）。

![Chateau LTE12 with one antenna on the left connector, and with two antennas](/img/d3359d36ecb577c0.webp)

请在设备关闭时连接和断开天线！
设备上的 SMA 接口为母头。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废物处置场。请熟悉将设备正确运输至所在地区指定处置场的程序。

### Federal Communication Commission Interference Statement

| Model | FCC ID | Contains FCC ID |
| --- | --- | --- |
| D53G-5HacD2HnD-TC&EG06-A | TV7D53G-5ACD2ND | XMR201807EG06A |

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。

本设备会产生、使用并可能辐射射频能量，如果未按照说明进行安装和使用，可能会对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和打开设备来判断），建议用户尝试通过以下一项或多项措施来纠正干扰：

- 调整接收天线的方向或位置。
- 增大设备与接收器之间的距离。
- 将设备连接到与接收器所连接电路不同的插座上。
- 咨询经销商或有经验的无线电/电视技术人员以寻求帮助。
FCC 警告：任何未经合规责任方明确批准的更改或修改都可能导致用户失去操作本设备的权限。

本设备符合 FCC 规则第 15 部分的规定。其运行须满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致意外运行的干扰。

注意：本设备已在外围设备上使用屏蔽电缆进行测试。必须使用屏蔽电缆连接本设备，以确保合规。

| **技术规格** | | | |
| --- | --- | --- | --- |
| 产品电源输入选项 | DC 适配器输出规格，(V/A) | 外壳防护等级 | 工作温度 |
| DC 插孔 12-28 V | 24 V / 1.2 | IP20 | 0°..+70°C |
