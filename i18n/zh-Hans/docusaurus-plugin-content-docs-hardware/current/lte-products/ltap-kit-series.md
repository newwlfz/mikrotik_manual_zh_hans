---
title: "LtAP kit 系列\" 中的 \"LtAP\" 是产品名，需保留原文；\"kit-series\" 中的 \"series\" 可译为\"系列\"。原题 \"LtAP kit-series\" 是产品型号名称，应逐字保留，不翻译。"
slug: /ltap-kit-series
source: https://manual.mikrotik.com/hardware/ltap-kit-series
captured_at: '2026-12-24T07:49:32.659Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
sidebar_label: "LtAP kit 系列\" 中的 \"LtAP\" 是产品名，需保留原文；\"kit-series\" 中的 \"series\" 可译为\"系列\"。原题 \"LtAP kit-series\" 是产品型号名称，应逐字保留，不翻译。"
---

:::info[本文涵盖]

- **LtAP LTE kit**
- **LtAP 4G kit**
- **LtAP LTE6 kit**
:::

LtAP kit 是一款无线接入点，配有三个用于蜂窝数据调制解调器的 SIM 卡插槽。

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，应了解电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵守所有国家法律和法规。
- 将接入点安装在任何墙面上的所有安装方式均须获得当地管辖部门的认可。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计为在室外杆上安装，但也可在室内安装。开始安装前，请仔细阅读安装说明。未使用正确的硬件和配置，或未遵循正确的操作步骤，可能导致人员危险和系统损坏。
- 仅使用制造商认可的电源和附件，这些可在本产品的原始包装中找到。
- 将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 如果设备发生故障，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。
- 为避免污染环境，请将设备与生活垃圾分开，并以安全的方式处置，例如在指定的废物处置场所处置。请熟悉将设备正确运输到您所在地区指定处置场所的程序。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

按照以下快速步骤设置设备：

- 拧下两颗螺钉并取下门盖，以访问所有端口。请参阅相关章节。
- 将 Internet 网线连接到以太网端口（如果使用 LTE 作为主连接，则此项可选）；
- 使用 miniPCIe 插槽安装调制解调器（可选）；
- 将 SIM 卡插入 SIM 2 插槽（中间）。
- 连接 GPS 天线（可选），（见）。
- 将设备安装到所需位置（见）。
- 选择供电方案（见）。
- 在计算机上进入网络连接部分，找到名为 *MikroTik-....* 的无线网络。继续连接（请务必查看标签上的无线密码）；
- 使用移动应用程序建立连接。或者，在网页浏览器中使用 WebFig，或使用位于 https://mt.lv/winbox 的“WinBox”配置工具。**有多种配置方法可用，以确保可访问性；**
- 在所选工具中使用默认 IP 地址 192.168.88.1 开始配置。如果该 IP 地址不可用，请使用 WinBox 并选择“Neighbors”选项卡来查找设备；
- 使用 MAC 地址进行连接。用户名为“admin”，密码为空（对于某些型号，请查看标签上的用户名和无线密码）；
- 通过选择“Check for updates”按钮将设备更新到最新的 RouterOS 软件；为使此功能生效，设备需要具有可用的 Internet 连接；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保最佳性能、稳定性和安全更新；
- 在“QuickSet”菜单中设置以下内容：选择您所在的国家/地区，以应用国家/地区法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## 扩展槽和端口 {#extension-slots-and-ports}

![LtAP kit with the connector panel open, showing DC jack, USB, Ethernet, serial and SIM slots](/img/30e4f8523c74a8b6.jpg)

- 内置 2 GHz 无线接入点模块，支持 AP、station、bridge、p2p 模式。板载内置 PIF 天线，并提供用于外接天线的 MMCX 连接器（可通过软件选择）。
- 两个 miniPCIe 插槽和三个 SIM 插槽。
- 内置 GPS 模块，带一个外部 SMA 连接器。
- 千兆以太网端口，支持自动交叉/直通线缆纠正（Auto MDI/X）。连接其他网络设备时，直通线或交叉线均可使用。以太网端口可通过无源 PoE 注入器接受 12-30 V DC 供电。
- 一个 DB9 RS232 串口，用于串行控制台访问。配置为 115200 bit/s、8 个数据位、1 个停止位、无校验。
- 一个 USB 2.0 端口，用于存储设备或蜂窝调制解调器。

## 安装 {#mounting}

- 可以使用提供的四颗螺钉和机身上的四个孔位将设备固定在墙上。
- 端口由一个小门保护，该门通过两颗螺钉固定。移开该门即可访问以太网端口、天线连接器、SIM 插槽等。
- 该门为所有可用端口预留了可敲落开口，因此可以引导所有必要的线缆通过，但只需敲开实际使用的开口。
- 机身上提供了多个外置天线位置，请使用合适尺寸的钻头将其打开。操作时务必小心，并测量所选天线的尺寸，确保安装后不会接触内部 PCB 板。

![LtAP LR8 LTE kit bottom lid and mounting plate with numbered screw positions](/img/dc0a3d4ff60b80cb.webp)

设备可在室内和室外使用。防护等级为 IP54。

如需在室外安装，请确保所有线缆开口朝下。安装方向由设备上指向上方的箭头标示。使用 PoE 供电器并正确接地。建议使用 Cat6 屏蔽电缆。
警告！本设备安装和运行时，设备与人体之间应保持至少 30 cm 的距离。在住宅环境中运行本设备可能造成无线电干扰。
设备外壳上有可钻孔的位置，用于外部 LTE 和 GPS 天线。使用钻头钻出适合所用天线线缆的孔。

## 配置 {#configuration}

选择 “Check for updates” 按钮，将 RouterOS 软件更新至最新版本，以确保最佳性能和稳定性。除本文档所述内容外，RouterOS 还包含许多配置选项。建议从此处开始熟悉各种功能：https://mt.lv/help 如果无法进行 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自 Internet 端口的所有访问均被阻止）。出于恢复目的，可以从网络引导设备，请参阅相关章节。

## GPS

内置 GPS 模块需要使用外置天线（SMA 接头已安装在设备门后方）。有关如何拆卸设备门，请参阅相应章节。
**注意**：GPS 使用有源天线，仅可在设备关闭时连接或断开天线！

**支持 - GPS、GLONASS、BeiDou、Galileo）。**
确保设备上已安装 GPS 软件包。使用以下命令检查：/system package print。如果未安装，请根据 RouterOS 版本从下载页面下载额外软件包，并将 GPS 软件包拖动到 Files 菜单中进行安装。启用 GPS 并开始使用：

- 启用：`/system gps set enable=yes`；
- 将天线设置为 external：`/system gps set gps-antenna-select=external`；
- 检查配置：`/system gps print`。
配置信息：[GPS 手册，基本示例](./docs/mobile-networking/gps/#basic-examples)

## 供电 {#powering}

- 直流电源插孔（外径 5.5 mm、内径 2 mm，母头，正极插头）接受 12-30 V DC ⎓，随附 24 V、1.2 A 适配器。
- 以太网端口接受无源 PoE 12-30 V DC ⎓（需补偿线缆损耗，因此建议使用高于 12 V 的电压）。
- 汽车连接器可用于通过汽车和巴士中的常规 12/24 V ⎓ 连接为设备供电。插头有四个引脚：左下（黑色）为接地，右下为电源输入（红色）。上方的两个（AUX）预留给未来使用。
无附件时，最大负载下的功耗可达 12 W。将接地线固定到舱门下方的螺钉上。

### 连接到 PoE 适配器：（不包含） {#connecting-to-a-poe-adapter-not-included}

- 将以太网线缆从设备连接到 PoE 适配器的 POE out 端口。
- 将以太网线缆从 LAN 连接到 PoE 适配器。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 正面状态 LED 行为 {#front-status-led-behavior}

- 蓝色常亮 – 设备已通电。
- 绿色常亮 – 用户自定义 LED，可在系统设置中配置。
- 绿色常亮 – GPS 模块的状态。
- 绿色常亮 – 五个绿色 LED 的组合，显示蜂窝网络的信号强度。

![LtAP LR8 LTE kit front LEDs: numbered power, user and location icons and signal strength LEDs 4](/img/1015646a55daf823.webp)

## miniPCIe slot

### SIM 卡连接 {#sim-card-connectivity}

- MiniPCIe 1（顶部插槽）支持 PCIe 和 USB 2.0 卡，但与 USB 2.0 type A 端口共用（USB 端口和 miniPCIe 插槽只能同时使用其中一个）。该插槽只能用于 SIM 插槽 #1。
- MiniPCIe 2（底部插槽）仅支持 USB（2.0 和 3.0）miniPCIe 调制解调器（不支持 PCIe）。使用 SIM 插槽 #2 和 SIM 插槽 #3，默认使用 SIM 插槽 #2。
- USB 2.0 type A 端口（仅在 miniPCIe 1 未使用时可用）。
- 要将顶部 miniPCIe 插槽用于 USB 类型的 miniPCIe 卡，请将 USB 连接切换到 miniPCIe 插槽：/system routerboard usb set type=mini-PCIe 这将禁用设备正面的 USB 2.0 端口。
- 将 SIM 卡插入顶部插槽时，SIM 卡的芯片应朝下。底部插槽：芯片朝上。
检查所用的 SIM 插槽是否正确。对于插入底部 mini-pcie 插槽的调制解调器，需要使用 SIM 插槽 2 或 SIM 插槽 3，并且需要在 RouterOS 中选择所用的 SIM 插槽。
用于选择 SIM 插槽的 CLI 命令：*/system routerboard modem set sim-slot=2*

### 调制解调器安装 {#modem-installation}

该 LtAP 版本的下部插槽中已安装调制解调器。安装额外调制解调器时，请使用上部插槽。此时，内部天线连接到下部调制解调器。
安装 miniPCIe 模块应由合格人员完成，处理电气设备时请遵循安全注意事项：

- 拆箱和操作电气组件时使用防静电腕带，以避免静电放电（ESD）损坏；
- 拆下外壳底部的 6 颗螺钉，并取下外壳上部。请注意，天线电缆连接到下部调制解调器；
- 找到 miniPCIe 插槽，并拆下出厂时固定的 2 颗螺钉；
- 将随附的厚导热垫贴到卡上，然后将卡安装到 miniPCIe 插槽中，使导热垫位于 PCB 与卡之间；
- 使用之前拆下的 2 颗螺钉将卡固定到位；
- 将天线电缆穿过 GPS 连接器附近的开口，并连接到调制解调器。建议使用硅橡胶将连接器固定到位。
- 将较薄的导热垫贴到卡的顶部；
- 使用外部天线时，可将连接器安装在外壳侧面；开孔时使用 6.5 mm 钻头，参见第 4 部分；
- 有关如何放置橡胶密封圈以实现最佳防水保护，请参见下图；
- 按相反顺序重新组装。PCB 螺钉的拧紧扭矩为 0.3 Nm，外壳盖/外壳螺钉为 0.5 Nm。

![Antenna connector with red rubber seal and white washer fitted through the case wall](/img/03bc306812c7acce.webp)

将设备重新装入机壳并用先前拆下的螺丝固定后，将移动运营商的 SIM 卡滑入 SIM 槽，芯片朝向如端口标签所示。该槽接受 miniSIM（2FF）。SIM 槽 2 和 3 适用于底部 miniPCIe 槽，并可在 RouterOS 的“/system routerboard sim”菜单中切换。

## Reset 按钮 {#reset-button}

- 在启动期间按住此按钮，直到 LED 开始闪烁，松开按钮以重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开以开启 CAP 模式。设备将开始查找 CAPsMAN 服务器（共 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（共 15 秒）。
无论采用上述哪种方式，如果在设备通电前按住按钮，系统将加载备份 RouterBOOT loader。适用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装内包含设备随附的配件：

- K-67 紧固套件。包含四颗 4x25 mm 螺钉、四个 6x30 mm 膨胀管。
- 直流 ⎓ 线缆 (H4130-04PDB000R 3 mm 2x2P Housing) 至 (StripJacket 5 cm+WireEnd Strip/Tin 1 cm) 24 AWG（黑/红/蓝/橙）0.35 m。
- 欧规/美规开关电源 24 V，1.2 A，28.8 W，86.8%，VI，直流 ⎓ 线缆：220 cm RA DC plug mod Hor CMC shorter plug。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 扫描二维码并选择首选操作系统。
- 安装并打开应用程序。
- 默认情况下，IP 地址和用户名已预先填写。
- 选择 Connect 以通过无线网络建立与设备的连接。
- 选择 Quick setup，应用程序将通过几个简单步骤引导完成所有基本配置设置。

## 注意 {#notice}

- 5.470-5.725 GHz 频段不允许用于商业用途。
- 如果 WLAN 设备的工作范围超出上述规定，则必须向最终用户设备应用来自制造商/供应商的定制固件版本，同时防止最终用户重新配置。
- 室外使用：最终用户需要获得 NTRA 的批准/许可。
- 任何设备的数据表均可在制造商官方网站上获取。
- 序列号末尾带有字母“EG”的产品，其无线频率范围限制为 2.400 – 2.4835 GHz，TX 功率限制为 20dBm（EIRP）。
- 序列号末尾带有字母“EG”的产品，其无线频率范围限制为 5.150 – 5.250 GHz，TX 功率限制为 23dBm（EIRP）。
- 序列号末尾带有字母“EG”的产品，其无线频率范围限制为 5.250 – 5.350 GHz，TX 功率限制为 20dBm（EIRP）。

确保设备具有锁定包（来自制造商的固件版本），必须将其应用到最终用户设备以防止最终用户重新配置。产品将标有国家代码“-EG”。该设备需要升级到最新版本，以确保符合当地法规！最终用户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。
