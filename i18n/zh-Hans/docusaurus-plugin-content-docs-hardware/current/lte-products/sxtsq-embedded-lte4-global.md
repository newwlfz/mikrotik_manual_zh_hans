---
title: "SXTsq 嵌入式 LTE4 全球版"
slug: /sxtsq-embedded-lte4-global
source: https://manual.mikrotik.com/hardware/sxtsq-embedded-lte4-global
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T21:27:17.997Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "SXTsq 嵌入式 LTE4 全球版"
---

![SXTsq Embedded LTE4 Global](/img/8cf0beb24d86b5a7.jpg)

## [SXTsq Embedded LTE4 Global](https://mikrotik.com/product/sxtsq_emb_lte4_global) (EG25-G&SXTsq)

经济高效的户外 LTE 设备，集成 2×2 MIMO 定向天线、Cat4 LTE 调制解调器和 RouterOS v7，专为可靠的远程连接而设计。提供 EU（EC25-EU）和 Global（EG25-G）版本，支持 eSIM、PoE in（12–28 V），并采用坚固的 IP 防护等级 SXTsq 户外外壳，仅以最高 5 W 功耗提供稳定的 LTE 连接。这是具备额外美国/非 EMEA LTE 频段的全球版本。已通过 AT&T、T-Mobile 认证。完整规格和宣传册请参阅 [SXTsq Embedded LTE4 Global 产品页面](https://mikrotik.com/product/sxtsq_emb_lte4_global)。

## 安全警告 {#safety-warnings}

- 在操作任何 MikroTik 设备之前，请了解电路相关的危险，并熟悉防止事故的标准做法。安装人员应熟悉网络结构、术语和概念。
- 仅使用制造商批准且可在本产品原包装中找到的电源和配件。
- 本设备应由经过培训且合格的人员按照本安装说明进行安装。安装人员负责确保设备安装符合当地和国家的电气规范。
- 请勿尝试拆卸、维修或改装本设备。如需服务，请联系 MikroTik 技术支持。
- 本产品设计用于在户外立杆上安装。开始安装前，请仔细阅读安装说明。未使用正确的硬件和配置，或未遵循正确的流程，可能导致人员面临危险，并造成系统损坏。
- 因设备使用不当，无法保证不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 电源插座应安装在设备附近，并应易于触及。
- 设备发生故障时，应断开其电源。最快的方法是从电源插座上拔下电源适配器。
- 本产品为 A 类产品。在居住环境中，本产品可能产生无线电干扰，此时用户可能需要采取适当的措施。
- 为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如在指定区域。请熟悉将设备妥善运送至您所在地区指定收集点的相关程序。

## 快速入门 {#quickstart}

- 按照说明将 Nano SIM 卡插入插槽；
- 将设备连接到随附的电源适配器；
- 使用以太网线缆将设备连接到计算机；
- 使用网页浏览器，通过 **WebFig** 或 **WinBox** 工具（https://mt.lv/winbox）配置设备。**提供多种配置方式以确保可访问性；**
- 打开 http://192.168.188.1 访问 **WebFig**；对于 **WinBox**，下载该工具，转到 **Neighbors** 选项卡，并选择 MAC 地址。用户名为“**admin**”，无密码（某些型号请查看标签上的用户名和无线密码）；
- 如果移动网络运营商要求，输入 PIN 码；
- 选择“Check for updates”按钮并将 RouterOS 更新到最新版本。必须插入有效的 SIM 卡或配置 [eSIM](./docs/mobile-networking/lte-5g/#lte-esim)，并且需要可用的互联网连接；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保最佳性能、稳定性和安全更新；
- 设置路由器密码。

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 扫描 QR 码并选择首选操作系统。
- 安装并打开应用程序。
- 默认情况下，IP 地址和用户名已预先填入。
- 选择 Connect 以通过无线网络与设备建立连接。
- 选择 Quick setup，应用程序将通过几个简单步骤引导完成所有基本配置设置。
- 可通过高级菜单完整配置所有必要设置。

## 配置 {#configuration}

可通过网页浏览器使用 WebFig 进行配置，也可使用 WinBox 工具 https://mt.lv/winbox；提供多种方法以确保可访问性。

- 要访问 WebFig，请在浏览器中打开 http://192.168.188.1。
- 对于 WinBox，请下载该工具，转到 Neighbors 选项卡，然后选择 MAC 地址。默认用户名为 “admin”，**请在设备标签上查找密码**。
应经常检查更新，以确保 RouterOS 软件保持最新，从而获得最佳性能和稳定性。在 WinBox 或 WebFig 中选择 “Check for updates” 按钮以更新到最新版本。

必须插入有效的 SIM 卡或设置 eSIM，并保持互联网连接处于活动状态，更新才能生效。

RouterOS 提供了本文档所述内容之外的广泛配置选项。建议访问 https://mt.lv/help 了解这些功能。

如需恢复，可启动设备以重新安装，请参阅 节。

## 安装 {#mounting}

本设备的 IP 防护等级为 IP67。在户外安装时，确保所有线缆开口朝下。应使用 PoE 注入器并正确接地。使用和安装本设备时，请注意最大允许暴露（MPE）安全距离，辐射器与身体之间至少保持 20 cm。

![SXTsq Embedded LTE4 Global rear with the mounting bracket and cable gland](/img/03f503e6f8717d99.webp)

The device comes bundled with a metal mounting ring, which can be used on the mounting slot on the backside of the device.

- 使用十字螺丝刀松开金属环。
- 将金属环的一端穿入三个安装槽中最方便的一个。
- 将设备放置到待安装的杆上。
- 将安装环的松端滑回其闭合卡扣，并使用螺丝刀拧紧。
- 随附的环形安装件可安装在直径 3-7 cm 的杆上。
建议使用扎带将 Ethernet 线缆固定到杆上。固定点与设备的距离约为 30 cm。

![SXTsq Embedded LTE4 Global mounted on a pole, seen from the front, with the Ethernet cable pointing down](/img/7f35ee2b81792bc8.webp)

![SXTsq Embedded LTE4 Global mounted on a pole with a ring clamp, side view](/img/cfba0947d7d0fe38.webp)

## 规格 {#specifications}

| Parameters | Description |
| --- | --- |
| Product Code | EG25-G&SXTsq |
| **Architecture** | ARM 32bit |
| **CPU** | Cortex A7 |
| **CPU Core Count** | 1 |
| **CPU Nominal Frequency** | 800 MHz |
| **RouterOS License** | Level 3 |
| **Operating System** | RouterOS v7 |
| **RAM** | 256 MB |
| **Storage** | 256 MB NAND |
| **MTBF** | Approximately 100'000 hours at 25°C |
| **Operating Temperature** | -40°C to +70°C |
| **Max Power Consumption** | 5 W |
| **Power** | PoE-IN (Passive), 12–28 V |
| **Cooling** | Passive |
| **Ethernet** | 1 × 10/100/1000 Mbps |
| **SIM** | 1 Modem (Nano SIM) |
| **Mobile: 2G** | Class 33 |
| **2G Bands** | 2 (1900 MHz), 3 (1800 MHz), 5 (850 MHz), 8 (900 MHz) |
| **Mobile: 3G** | Category R8 (DL 42.2 Mbps / UL 5.76 Mbps) |
| **3G Bands** | 1 (2100 MHz), 2 (1900 MHz), 4 (1700 MHz), 5 (850 MHz), 6 (850 MHz), 8 (900 MHz), 19 (800 MHz) |
| **Mobile: LTE** | Category 4 (DL 150 Mbps / UL 50 Mbps) |
| **MIMO** | DL 2×2, UL 1×1 |
| **LTE FDD Bands** | 1 (2100 MHz), 2 (1900 MHz), 3 (1800 MHz), 4 (1700 MHz), 5 (850 MHz), 7 (2600 MHz), 8 (900 MHz), 12 (700 MHz), 13 (700 MHz), 18 (800 MHz), 19 (800 MHz), 20 (800 MHz), 25 (1900 MHz), 26 (850 MHz), 28 (700 MHz) |
| **LTE TDD Bands** | 38 (2600 MHz), 39 (1900 MHz), 40 (2300 MHz), 41 (2500 MHz) |
| **TAC** | 01678800 |
| **Monitoring** | CPU temperature monitor |
| **eSIM** | Yes |
| **Certifications** | CE, EAC, ROHS |
| **IP Rating** | IP67 |

## 供电 {#powering}

设备可通过 PoE 802.3af/at 接受 **12–28 V DC ⎓** 供电。随附电源和 PoE 注入器。

**连接电源：**

- 将设备上的以太网线连接到 PoE 注入器的 **PoE+DATA** 端口。
- 将 LAN 线缆连接到注入器。
- 连接电源，并将其插入电源插座。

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

NetinstallWhen执行 Netinstall 时，确保 ROS 文件和 Netinstall 软件均使用最新的 v7 版本。

## 接地 {#grounding}

设备带有接地连接（标记为 ⏚），应将其连接到设备所在塔架或建筑物的接地装置。这样做可大幅降低静电放电和雷击造成损坏的风险。

## 配件 {#accessories}

包装包含随设备附带的以下配件：

- 欧盟/美国开关电源 24V DC ⎓，0.38 A，9 W
- 带屏蔽接头的 POE 注入器/千兆 POE 注入器。
- SUS304 软管卡箍（十字槽型；夹紧直径范围 30-70 mm）。

![SXTsq accessories: 24V 0.38A power adapter, Gigabit PoE injector and hose clamp](/img/3bbd38be7147e5cf.webp)

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。
