---
title: "cAP LTE12 ax"
slug: /cap-lte12-ax
source: https://manual.mikrotik.com/hardware/cap-lte12-ax
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T19:58:53.778Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![cAP LTE12 ax](/img/af6e9153d09f5342.jpg)

## [cAP LTE12 ax](https://mikrotik.com/product/cap_lte12_ax) (cAPGi-5HaxD2HaxD&EG12-EA)

一款功能强大的吸顶式接入点，为您的快闪业务提供真正的 Wi-Fi 6 移动性，现配备 CAT12 LTE 调制解调器！完整规格和宣传册请参阅 [cAP LTE12 ax 产品页面](https://mikrotik.com/product/cap_lte12_ax)。

## 安全警告 {#safety-warnings}

- 操作任何设备前，请了解电路相关危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家法律法规。
- 设备的安装必须符合当地和国家电气规范。
- 本产品设计用于室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商认可且可在本产品原包装中找到的电源和附件。
- 将系统连接到电源前，请阅读安装说明。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 设备故障时，请断开其电源。最快的方法是从电源插座拔下电源插头。
- 客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 30 厘米。

## 快速入门 {#quickstart}

按照以下快速步骤设置设备：

- 将 micro SIM 卡插入卡槽；
- IMEI 号码可在外壳和包装标签上找到；
- 使用以太网线将设备连接到随附的 PoE 注入器的 *"data+power"* 端；
- 通过任一以太网端口或无线网络 "MikroTik-..." 连接到设备（请务必查看贴纸上的无线密码）；
- 使用移动应用程序建立连接。或者，在网页浏览器中使用 WebFig，或使用位于 https://mt.lv/winbox 的 "WinBox" 配置工具。在所选工具中使用默认 IP 地址 192.168.88.1 开始配置。如果该 IP 地址不可用，请使用 WinBox 并选择 "Neighbors" 选项卡以查找设备；
- 继续使用 MAC 地址连接。用户名为 "admin"，没有密码（或者，对于某些型号，请查看贴纸上的用户密码和无线密码）；
- 选择 "Check for updates" 按钮，并将 RouterOS 更新到最新版本。必须插入有效的 SIM 卡并具有活动的互联网连接；
- 要手动更新设备，请访问 mikrotik.com，选择你的型号，并在 "Downloads" 部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的 "Files" 菜单，并重启设备；
- 将 RouterOS 软件升级到最新版本，可确保最佳性能、稳定性和安全更新；
- 在 "QuickSet" 菜单中设置以下内容：选择所在国家/地区，以应用该国家/地区的法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## 供电 {#powering}

- DC 输入数量：2（DC jack、PoE-IN）；
- 支持的输入电压：18-57 V（DC jack），18-57（PoE-In）
- PoE-in 802.3af/at：Ether1；
- PoE-Out 无源 PoE，最高 57 V（输入 &lt;30 V 时必须使用 DC jack，输入 >30 V 时可使用 PoE-In 和 DC jack）
- PoE-Out 端口：Ether2，每端口最大输出电流（输入 &lt; 30 V）：0.6 A，每端口最大输出电流（输入 > 30 V）：0.4 A。电流超过 0.3 A 时，使用 DC jack 为设备供电。
- 最大功耗（不含附件）13 W
- 最大功耗 34 W

## 安装 {#mounting}

可以将设备安装到墙壁或天花板上，使用设备背面的随附安装支架：

- 使用随附的螺丝将安装支架固定到墙壁或天花板上；
- 如有必要，使用钻头和随附的膨胀管；
- 将所需线缆连接到设备；
- 通过滑动将设备安装到安装支架上。
![cAP LTE12 ax 背面，箭头显示安装支架的滑动方向](/img/26dbe3bbb765ae0b.webp)

*本设备的安装和配置应由具备资质的人员完成。*
警告！本设备的安装和操作应确保设备与人体之间至少保持 30 cm 的距离。在住宅环境中操作本设备可能会导致无线电干扰。

## 配置 {#configuration}

默认情况下，设备配置为无线接入点，LTE 接口作为 WAN，Ether1、Ether2 接口与无线接口桥接在一起。网桥接口上配置了 DHCP Server。
登录后，应在 QuickSet 菜单中选择“Check for updates”按钮，因为将 RouterOS 软件更新到最新版本可确保最佳性能和稳定性。对于无线型号，请确保已选择设备使用所在国家/地区，以符合当地法规。必须插入有效的 SIM 卡并具有可用的 Internet 连接。
除了本文档中所述内容外，RouterOS 还包含许多配置选项。建议从此处开始熟悉各项功能：https://mt.lv/help 如果 IP 连接不可用，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧通过设备的 MAC 地址进行连接（默认情况下，来自 Internet 端口的所有访问均被阻止）。
出于恢复目的，可以从网络启动设备，请参阅相关章节。

## 扩展槽和端口 {#extension-slots-and-ports}

- 产品代码：cAPGi-5HaxD2HaxD&EG12-EA
- CPU：四核 IPQ-6010 1.8 GHz
- RAM 容量：1 GB
- RAM 类型：DDR3L
- 存储：128 MB，NAND
- 1G 以太网端口数量：2
- 交换芯片型号：IPQ-6010
- 无线接口型号：QCN-5022（2.4 GHz）、QCN-5052（5 GHz）
- 无线 2.4 GHz 802.11b/g/n/ax 双链，5 GHz 802.11a/n/ac/ax 双链
- 天线增益：5.5 dBi
- 3G 类别：R8（下行 42.2Mbps，上行 11.2Mbps）
- 3G 频段：1（2100MHz）/ 3（1800MHz）/ 5（850MHz）/ 8（900MHz）
- LTE 类别：12（下行 600Mbps，上行 150Mbps）
- LTE 调制解调器：EG12-EA
- LTE FDD 频段：1（2100MHz）/ 3（1800MHz）/ 5（850MHz）/ 7（2600MHz）/ 8（900 MHz）/ 20（800MHz）/ 28（700MHz）
- LTE TDD 频段：38（2600MHz）/ 40（2300MHz）/ 41（2500MHz）
- TAC：86056104
- SIM 卡槽数量：1 个调制解调器（Micro SIM）
- 操作系统：RouterOS v7，许可证级别 4
- 尺寸：228 x 48 mm
- IP：20
- 工作温度：-40°C 至 +70°C（已测试）

## 按钮和跳线 {#buttons-and-jumpers}

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 在启动期间按住此按钮，直到 LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置（总计 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开即可开启 CAP 模式。设备现在将查找 CAPsMAN 服务器（总计 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（总计 15 秒）。
无论使用上述哪种选项，如果在给设备通电之前按下按钮，系统将加载备份 RouterBOOT 加载器。适用于 RouterBOOT 调试和恢复。

## 模式按钮 {#mode-button}

![Mode button on the cAP ax](/img/bd56fb1f06904d9a.webp)

模式按钮的操作可通过 RouterOS 软件配置，用于执行任意用户提供的 RouterOS 脚本。也可以禁用该按钮。默认情况下，这些按钮会启用“暗色模式”，即关闭 LED 灯。模式按钮可在 RouterOS 菜单 `/system routerboard mode-button` 中配置。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 扫描二维码并选择所需操作系统。
- 安装并打开应用程序。
- 默认情况下，IP 地址和用户名将已预先填入。
- 选择 Connect，通过无线网络与设备建立连接。
- 选择 Quick Setup，应用程序将通过几个简单步骤引导您完成所有基本配置设置。
- 高级菜单可用于完整配置所有必要的设置。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

![cAP LTE12 ax accessories: 48 V 0.95 A power adapter, Gigabit PoE injector, K-81 fastening set, cAP ax ceiling bracket](/img/5e8f40bb7700ca6e.webp)

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送往指定的废物处置场所。请熟悉所在地区将设备妥善运输至指定处置场所的相关流程。
