---
title: "Chateau LTE6"
slug: /chateau-lte6
source: https://manual.mikrotik.com/hardware/chateau-lte6
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T20:27:22.131Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![Chateau LTE6](/img/da26ad150e7e6e72.jpg)

## [Chateau LTE6](https://mikrotik.com/product/chateau_lte6) (D53G-5HacD2HnD-TC&FG621-EA)

Chateau 是一款家用路由器，用于配合蜂窝网络运营商的 SIM 卡使用。

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，请注意电路相关的危险，并熟悉预防事故的标准操作规范。
- 本产品的最终处置应遵循所有国家法律法规。
- 设备安装必须符合当地和国家的电气规范。
- 本产品仅限室内安装。请将本产品远离水、火、潮湿或高温环境。
- 仅使用制造商认可的电源和配件，可在本产品的原包装中找到。
- 将系统连接到电源之前，请阅读安装说明。
- 因设备使用不当而引发的事故或损坏，无法保证不会发生。请谨慎使用本产品，操作风险自负！
- 设备故障时，请断开电源。最快的方法是从电源插座上拔下电源插头。
- 客户有责任遵守当地国家法规，包括在合法频率信道、输出功率、布线要求以及动态频率选择（DFS）要求范围内运行。所有 MikroTik 无线电设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合欧盟针对非受控环境规定的辐射暴露限制。无论职业用户还是公众，本 MikroTik 设备在安装和操作时，与身体的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

按照以下快速步骤设置设备：

![Chateau 5G ax rear ports connected to a power adapter and a computer](/img/cbc5361d4144eab4.webp)

- 将计算机连接到其中一个以太网端口；
- 可选 - 将外置天线连接到 SMA 连接器（包装中不提供天线，有关 Micro sim 卡请参阅“(link)。
- 模式按钮。
- 外置 (link) 的盖板
- WPS (link)
- 集成无线模块，工作于 2.4 GHz，支持 802.11b/g/n 协议。
- 集成无线模块，工作于 5 GHz，支持 802.11a/n/ac 协议。

## 安装 {#mounting}

该设备设计用于室内，可放置在桌面上使用。

应使用 CAT5 屏蔽网线。使用和安装此设备时，请注意最大允许暴露量（MPE）安全距离，辐射体与身体之间的距离至少为 20 cm。

## 供电 {#powering}

设备可通过适配器供电：

- 直接输入电源插孔（外径 5.5 mm、内径 2 mm，母头，中心正极插头）12-28 V DC⎓。
最大负载下的功耗可达 15 W，连接配件时为 21 W。

## 配置 {#configuration}

应经常检查更新，以获取 RouterOS 软件的最新更新，从而确保最佳性能和稳定性。
除本文档所述内容外，RouterOS 还包含许多配置选项。建议从这里开始熟悉各项可用功能：https://mt.lv/help 如果 IP 连接不可用，可以使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，所有来自 Internet 端口的访问均被阻止）。
如需恢复，可将设备引导以进行重新安装，请参阅第 节。

## 模式按钮 {#mode-button}

Mode 按钮位于设备背面右侧（参见“”）。
Mode 按钮的默认配置为深色模式：关闭所有 LED。可在 RouterOS 中配置该按钮，以运行任意用户指定的脚本。

## 同步按钮 {#sync-button}

Sync 按钮位于设备顶部。WPS Sync 按钮如果在无线接口上已配置，可用于连接新客户端。

![WPS button symbol](/img/c76f6511aa4e14f0.webp)

按住 WPS 按钮 1 – 5 秒，为无线接口启用 WPS。

## 前面板 LED 状态 {#front-led-status}

![Front LED symbols: wireless, Ethernet, system and signal strength indicators numbered 1 to 4](/img/9ba5b3e5c27a0830.webp)

- 无线网络活动。
- 以太网端口活动。
- 系统 LED，带用于指示蜂窝调制解调器状态的备用模式。
- 信号强度。

系统 LED 备用调制解调器模式指示

启用蜂窝调制解调器接口后，系统 LED 具有备用指示：

红色闪烁 - 未插入 SIM 卡

黄色 - 已建立 3G 模式连接

蓝色 - 已建立 LTE 模式连接

blinking - 正在建立连接，调制解调器已注册到蜂窝网络，APN 尚未激活

## SIM 卡槽使用 {#system-led-alternate-modem-mode-indications}

![Three SIM cards: small card in an adapter, micro SIM with a check mark, large card with a cross](/img/a0db691ac4861274.webp)

SIM 卡槽专为 Micro SIM 卡设计。
Nano SIM 卡的厚度不同，不建议使用转接卡。

## Reset 按钮 {#sim-slot-usage}

`reset` 按钮有三种功能：

- 启动时按住此按钮，直至绿色 LED 指示灯开始闪烁，然后松开按钮以重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开即可开启 CAP 模式。设备随后会查找 CAPsMAN 服务器（共 10 秒）。
- 要使用 Netinstall 工具重新安装 RouterOS，请使设备进入 BOOTP 模式。有两种可用的引导程序：常规引导程序和备用引导程序。常规引导程序：打开设备电源，等待 1-2 秒，然后按住 Reset 按钮。等待系统 LED 闪烁绿色，然后变为常亮“On”。当绿色 LED 变为“Off”时，松开 Reset 按钮，设备将进入 BOOTP 模式。
- 备用引导程序：关闭设备电源，按住 Reset 按钮，然后打开设备电源。等待系统 LED 闪烁绿色，然后变为常亮“On”。当绿色 LED 变为“Off”时，松开 Reset 按钮，设备将使用备用引导程序进入 BOOTP 模式。
无论使用上述哪个选项，如果在设备通电前按下按钮，系统将加载备用 RouterBOOT 加载程序。可用于 RouterBOOT 调试和恢复。

NetinstallWhen执行 Netinstall 时，确保 ROS 文件和 Netinstall 软件均使用最新的 v7 版本。

## 配件 {#reset-button}

包装中包含设备随附的以下配件：

- EU/US 开关电源 24 V ⎓，1.2 A，28.8 W，86.8 %，VI，线缆：150 cm。
- CAT5E UTP 扁平线缆，8P8C，AWG32，1.5 m。

## LTE 天线使用 {#accessories}

SMA 连接器用于连接 LTE 天线。

设备背面舱门后有两个外置天线连接器。

- 向上拉开舱门。
- 将 LTE 天线拧到位于左侧的 SMA 连接器上。所用天线连接器或任何其他适配器的最大直径为 13 mm。

![Chateau LTE12 tightening an antenna onto an SMA connector](/img/b70ac6f60339b714.webp)

使用一个天线时，连接到左侧的 SMA 连接器（ANT1）。
仅在使用两个天线时，才可连接到右侧的 SMA 连接器（ANT4）。

![Chateau LTE12 with one antenna on the left connector, and with two antennas](/img/d3359d36ecb577c0.webp)

请在设备关闭时连接和断开天线！
设备上的 SMA 连接器为母头。

请使用我们的天线 https://mikrotik.com/product/mant_lte_5o

## 拆卸前盖以访问 PCB {#lte-antenna-usage}

如需访问 PCB，可拆下前盖。

- 拆下中心螺丝；
![Chateau 5G ax 背面，红色箭头标示螺丝及撬开后盖的边缘位置](/img/3c40f644b6453592.webp)
- 使用小螺丝刀在标记位置撬开盖子；
- 继续向上撬开；
![Chateau 5G ax 侧视图，红色箭头标示后盖边缘](/img/ef5c2817560d190a.webp)
- 最后将整个盖子取下。

## 操作系统支持 {#removing-front-cover-to-access-pcb}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废物处置场。请熟悉将设备正确运输至所在地区指定处置场的程序。
