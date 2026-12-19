---
title: "ATLGM&RG520F-EU"
slug: /atlgm-and-rg520f-eu
source: https://manual.mikrotik.com/hardware/atlgm-and-rg520f-eu
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T19:58:53.778Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![ATLGM&RG520F-EU](/img/d270e1ee055a4eed.jpg)

## [ATL 5G R16](https://mikrotik.com/product/atl_5g_r16) (ATLGM&RG520F-EU)

首款室外 5G 设备，内置 eSIM 支持，配备强大的定向天线和先进的 Release 16 调制解调器，非常适合农村、城市和 IoT 部署。配备 Gigabit Ethernet、PoE-in 和开箱即用的 MikroTik Connectivity，是随时随地获得快速灵活互联网连接的智能、坚固之选。IP66 认证。请参阅 [ATL 5G R16 产品页面](https://mikrotik.com/product/atl_5g_r16)，了解完整规格和宣传册。

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，请了解电路相关危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵守所有国家法律法规。
- 在任意墙面安装接入点的所有安装方法均须获得当地主管机构的批准。
- 设备安装必须符合当地和国家电气规范。
- 本产品设计用于在户外杆上安装。开始安装前，请仔细阅读安装说明。未使用正确的硬件和配置或未遵循正确步骤，可能导致人员处于危险境地并损坏系统。
- 仅使用制造商认可的电源和配件，它们可在本产品的原包装中找到。
- 将系统连接到电源之前，请阅读安装说明。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备故障时，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家法规，包括在合法频率信道和输出功率范围内运行，并满足布线要求。所有 MikroTik 无线电设备必须由专业人员安装。
- 这是 A 类设备。在家庭环境中，本产品可能产生无线电干扰，此时用户可能需要采取适当措施。
- 为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定废弃物处置场所。请熟悉将设备妥善运输至所在地区指定处置场所的程序。

**射频辐射暴露：** 本 MikroTik 设备符合欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 30 厘米。

## 快速入门 {#quickstart}

- 打开以太网端口盖板；
- 将 Micro SIM 卡插入卡槽，芯片朝上；如需使用 eSIM，请参阅 eSIM 章节；
- 使用以太网线将设备连接到随附的 PoE 供电器，连接至数据+供电端；
- 将 PoE 供电器的数据端连接到计算机；
- 将电源适配器连接到 PoE 供电器；
- 使用 Web 浏览器通过 WebFig 或 WinBox 工具（https://mt.lv/winbox）配置设备。**提供多种配置方法以确保可访问性；**
- 打开 http://192.168.188.1 访问 WebFig；对于 WinBox，请下载该工具，转到 Neighbors 选项卡，并选择 MAC 地址。用户名为“admin”，无密码（某些型号请查看贴纸上的用户名和无线密码）；
- 选择“Check for updates”按钮，将 RouterOS 更新到最新版本。必须插入有效的 SIM 卡或设置 eSIM，并且需要有效的互联网连接。
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保最佳性能、稳定性和安全更新；
- 设置路由器密码。

![ATLGM&RG520F-EU connection to a PoE injector, power outlet and computer](/img/1acbe30d4d490952.webp)

## 供电 {#powering}

- 直流输入数量：1（PoE-IN）。
- PoE 输入：802.3 af/at。
- PoE 输入电压：12-56 V。
- 电源适配器额定电流：0.8 A。
- 不含配件的最大功耗：10 W。
- 最大功耗：10 W。

## 安装 {#mounting}

- 将随附的金属安装环滑入天线盘背面的两个槽中。
- 将设备安装到立柱上，使以太网端口朝下。
- 使用 PH2 螺丝刀拧紧安装环。
- 使用扎带将以太网线缆固定在立柱上，距离设备小于 1 米，以免线缆从端口被拉出。`To use a patched Ethernet cable, the rubber seal must first be cut. Alternatively, insert the cable through the rubber seal before attaching the RJ45 connector.
Do not use a cable without the rubber seal, as this will compromise the IP66 rating.`
- 检查安装角度和位置。
 在室外安装时，确保所有线缆开口朝下。使用 PoE 注入器和正确接地，本设备在端口盖下方配有专门设计的接地连接器。建议使用屏蔽 Cat5/6 线缆。本设备的 IP 防护等级为 IP66。

## 配置 {#configuration}

可通过网页浏览器使用 WebFig 进行配置，也可使用 WinBox 工具 https://mt.lv/winbox；提供多种方法以确保可访问性。

- 要访问 WebFig，请在浏览器中打开 http://192.168.188.1。
- 对于 WinBox，请下载该工具，转到 Neighbors 选项卡，然后选择 MAC 地址。默认用户名为 “admin”，**请在设备标签上查找密码**。
应经常检查更新，以确保 RouterOS 软件保持最新，从而获得最佳性能和稳定性。在 WinBox 或 WebFig 中选择 “Check for updates” 按钮以更新到最新版本。

必须插入有效的 SIM 卡或设置 eSIM，并保持互联网连接处于活动状态，更新才能生效。

RouterOS 提供了本文档所述内容之外的广泛配置选项。建议访问 https://mt.lv/help 了解这些功能。

如需恢复，可启动设备以重新安装，请参阅 节。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

![ATLGM&EG18-EA accessories: 24 V 0.8 A power adapter, Gigabit PoE injector, hose clamp](/img/f302bf1cf0939e79.webp)

## 扩展槽和端口 {#extension-slots-and-ports}

- 产品代码：**ATLGM&RG520F-EU**。
- CPU 双核：88F3720 800 MHz
- CPU 架构：ARM 64bit
- RAM 容量：512 MB
- RAM 类型：DDR3L
- 存储：32 MB，Flash
- 1G 以太网端口数量：1
- LTE 类别：20（下行 2.0 Gbps，上行 200 Mbps）
- LTE 调制解调器：RG520F-EU
- TAC：86945405
- 5G SA 类别：下行 4.2 Gbps，上行 900 Mbps。
- 5G NSA 类别：下行 5.0 Gbps，上行 650 Mbps。
- 3G 类别：R8（下行 42.2Mbps，上行 5.76Mbps）。
- MIMO DL：4x4。
- 5G SA FDD 频段：1 (2100 MHz) / 3 (1800 MHz) / 5 (850 MHz) / 7 (2600 MHz) / 8 (900 MHz) / 20 (800 MHz) / 28 (700 MHz)。
- 5G SA TDD 频段：38 (2600 MHz) / 40 (2300 MHz) / 41 (2500 MHz) / 75 (1500 MHz) / 76 (1500 MHz) / 77 (3700 MHz) / 78 (3500 MHz)。
- 5G NSA FDD 频段：1 (2100 MHz) / 3 (1800 MHz) / 5 (850 MHz) / 7 (2600 MHz) / 8 (900 MHz) / 20 (800 MHz) / 28 (700 MHz)。
- 5G NSA TDD 频段：40 (2300 MHz) / 41 (2500 MHz) / 77 (3700 MHz) / 78 (3500 MHz) / 76 (1500 MHz) / 38 (2600 MHz) / 75 (1500 MHz)。
- LTE FDD 频段：20 (800MHz) / 28 (700MHz) / 3 (1800MHz) / 5 (850MHz) / 7 (2600MHz) / 8 (900 MHz) / 1 (2100MHz) / 32 (1500 MHz)。
- LTE TDD 频段：40 (2300MHz) / 38 (2600MHz) / 41 (2500MHz) / 42 (3500MHz)。
- 3G 频段：1 (2100MHz) / 5 (850MHz) / 8 (900MHz)。
- 尺寸：311 x 311 x 179 mm。
- 操作系统：RouterOS 版本 7，许可证级别 3
- 工作温度：-40°C 至 +70°C

## SIM 卡槽使用 {#sim-slot-usage}

![Three SIM cards: small card in an adapter, micro SIM with a check mark, large card with a cross](/img/a0db691ac4861274.webp)

SIM 卡槽专为 Micro SIM 卡设计。
Nano SIM 卡厚度不同，不建议配合转接器使用。

## eSIM settings

默认情况下，设备配置为使用 SIM 卡槽。要使用板载 eSIM，请使用以下命令切换卡槽：**`/interface/lte/settings/set sim-slot=esim`**

单个 eSIM 芯片可以存储多个 eSIM 配置文件，最大配置文件数量取决于所使用的 eSIM 芯片。

详情请参阅 [LTE eSIM](./docs/mobile-networking/lte-5g/#lte-esim) 页面。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 在启动期间按住此按钮，直到绿色 LED 开始闪烁，然后松开按钮以重置 RouterOS 配置（总计 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开即可开启 CAP 模式。设备随后将查找 CAPsMAN 服务器（总计 10 秒）。
- 使用 Netinstall 重新安装 RouterOS。要使用 Netinstall 工具重新安装 RouterOS，请使设备进入 BOOTP 模式。有两种可用的引导程序：常规引导程序和备份引导程序。常规引导程序：接通设备电源，等待 1-2 秒，然后按住 Reset 按钮。等待“USR” LED 闪烁后变为常亮（“On”）。当“USR” LED 变为“Off”时，松开 Reset 按钮，设备将进入 BOOTP 模式。
- 备份引导程序：关闭设备电源，按住 Reset 按钮，然后接通电源。等待“USR” LED 闪烁后变为常亮（“On”）。当“USR” LED 变为“Off”时，松开 Reset 按钮，设备将使用备份引导程序进入 BOOTP 模式。
无论使用上述哪种选项，如果在为设备通电前按住按钮，系统将加载备份 RouterBOOT 引导加载程序。可用于 RouterBOOT 调试和恢复。

NetinstallWhen 执行 Netinstall 时，请确保 ROS 文件和 Netinstall 软件均使用最新的 v7 版本。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

有关重要安全说明和法规认证，请参阅 https://mikrotik.com/products 上提供的 Safety and Regulatory Information 文档。
导航到：Support & Downloads → Safety and Regulatory Information
