---
title: "LAMP 5G R16"
slug: /lamp-5g-r16
source: https://manual.mikrotik.com/hardware/lamp-5g-r16
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T20:57:25.311Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![LAMP 5G R16 outdoor unit on a pole mounting bracket](/img/861b3d16ec018683.webp)

## [LAMP 5G R16](https://mikrotik.com/product/lamp_5g_r16) (LAMPGM&RG520F-EU)

一款坚固耐用的室外 5G 设备，采用全向天线和内置 eSIM 支持，可自动连接至信号最佳的基站——无需对准天线，也无需更换实体 SIM 卡。IP67、船用级耐用性、GNSS、PoE-in。完整规格和宣传册请参阅 [LAMP 5G R16 产品页面](https://mikrotik.com/product/lamp_5g_r16)。

## 安全警告 {#safety-warnings}

- 在对任何 MikroTik 设备进行操作之前，请了解与电路相关的危险，并熟悉预防事故的标准做法。安装人员应熟悉网络结构、术语和概念。
- 仅使用制造商批准且可在本产品原包装中找到的电源和配件。
- 本设备应由经过培训的合格人员按照这些安装说明进行安装。安装人员有责任确保设备安装符合当地和国家的电气规范。
- 请勿尝试拆卸、维修或改装设备。如需维修，请联系 MikroTik 技术支持。
- 本产品旨在安装在户外的杆上。开始安装前，请仔细阅读安装说明。使用不正确的硬件和配置，或未遵循正确的操作流程，可能会对人员造成危险并损坏系统。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 插座应安装在设备附近，并应便于触及。
- 设备发生故障时，请断开其电源。最快的做法是将电源适配器从电源插座上拔下。
- 本产品为 A 类产品。在家庭环境中，本产品可能会产生无线电干扰，此时用户可能需要采取适当的措施。
- 为避免污染环境，请将设备与生活垃圾分开，并以安全的方式处置，例如将其放在指定区域。熟悉将设备正确运送至所在地区指定收集点的程序

## 快速入门 {#quickstart}

- 打开以太网端口盖；
- 按设备上的指示将 SIM 卡插入卡槽；
- 使用以太网线将设备连接到随附 PoE 供电器的 data+power 端；
- 将 PoE 供电器的 data 端连接到计算机；
- 将电源适配器连接到 PoE 供电器；
- 通过网页浏览器，使用 WebFig 或 WinBox 工具并在 https://mt.lv/WinBox 处配置设备；提供多种配置方式以确保可访问性；
- 打开 http://192.168.188.1 可访问 WebFig；对于 WinBox，请下载该工具，进入 Neighbors 选项卡，然后选择 MAC 地址。用户名为 “admin”，密码为空（某些型号请查看贴纸上的用户密码和无线密码）；
- 选择 “Check for updates” 按钮并将 RouterOS 更新到最新版本。必须插入有效的 SIM 卡且互联网连接处于活动状态；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在 “Downloads” 部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的 “Files” 菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 供电 {#powering}

- DC 输入数量：1（PoE-IN）。
- PoE 输入：802.3 af/at。
- PoE 输入电压：12-56 V。
- 电源适配器额定电流：0.5 A。
- 不带配件时的最大功耗：10 W。
- 最大功耗：10 W。

## 安装 {#mounting}

![LAMP 5G R16 bottom with cable gland steps 1 and 2, Micro SIM slot and grounding screw](/img/f97edacf013f52ed.png)

### 杆式安装 {#pole-mounting}

- 使用随附的螺钉将安装支架固定到设备上。

![LAMP 5G R16 with the mounting bracket attached using screws](/img/034bfc999d870964.png)

- 使用 U 型螺栓以及随附的垫圈和螺母将支架固定到杆上。

![LAMP 5G R16 on a pole 25-60 mm, bracket held with U-bolt, washers and nuts](/img/f170f1179619f879.png)

- 将设备安装到杆上，使以太网端口朝下。
- 使用 PH2 螺丝刀拧紧环。
- 支持的杆直径为 Ø 25–60 mm。

### 壁挂安装 {#wall-mounting}

- 使用随附的螺丝将安装支架固定到设备上。

![LAMP 5G R16 with the mounting bracket attached using screws](/img/034bfc999d870964.png)

- 为膨胀管钻 Ø 6 mm 的孔。

![LAMP 5G R16 bracket fixed to the wall with screws](/img/f910583dba897c50.png)

- 插入膨胀管，并使用随附的螺丝将安装支架固定到墙上。

![LAMP 5G R16 mounted vertically on a pole with the Ethernet cable at the bottom](/img/86704f48d278dcd5.png)

:::warning
按图示垂直安装产品。
:::

- 使用扎带将以太网线缆固定在立杆上，距离设备不超过 1 米，以避免线缆从端口中拉出。若要使用带接头的以太网线缆，必须首先切开橡胶密封圈。或者，在连接 RJ45 接头之前先将线缆穿过橡胶密封圈。
- 请勿使用不带橡胶密封圈的线缆，否则会破坏 IP67 防护等级。
- 检查安装角度和位置。
- 户外安装时，确保所有线缆开口朝下。使用 PoE 注入器和正确的接地；该设备在端口盖下方配有专门设计的接地连接器。建议使用屏蔽 Cat5/6 线缆。该设备的防护等级为 IP67。

## 配置 {#configuration}

可通过 Web 浏览器使用 WebFig 进行配置，也可使用 WinBox 工具 https://mt.lv/winbox，提供多种方式以确保可访问性。

- 要访问 WebFig，请在浏览器中打开 http://192.168.188.1。
- 使用 WinBox 时，请下载该工具，进入 Neighbors 选项卡，然后选择 MAC 地址。默认用户名为“admin”，**请在设备贴纸上查找密码**。
- 请经常检查更新，以确保 RouterOS 软件保持最新，从而获得最佳性能和稳定性。在 WinBox 或 WebFig 中选择“Check for updates”按钮以更新到最新版本。

必须插入有效的 SIM 卡或设置 eSIM，并保持互联网连接处于活动状态，更新才能生效。

RouterOS 提供了本文档所述内容之外的广泛配置选项。建议访问 https://mt.lv/help 了解这些功能。

如需恢复，可启动设备以重新安装，请参阅 节。

## eSIM settings

默认情况下，设备配置为使用 SIM 卡槽。要使用板载 eSIM，请使用以下命令切换卡槽：**`/interface/lte/settings/set sim-slot=esim`**

单个 eSIM 芯片可以存储多个 eSIM 配置文件，最大配置文件数量取决于所使用的 eSIM 芯片。

详情请参阅 [LTE eSIM](./docs/mobile-networking/lte-5g/#lte-esim) 页面。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 在启动期间按住此按钮，直到绿色 LED 开始闪烁，松开按钮即可重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开即可开启 CAP 模式。设备将开始查找 CAPsMAN 服务器（共 10 秒）。
- 使用 Netinstall 重新安装 RouterOS。要使用 Netinstall 实用程序重新安装 RouterOS，请将设备进入 BOOTP 模式。可用的引导程序有两种：常规引导程序和备用引导程序。常规引导程序——打开设备电源，等待 1-2 秒，然后按住 Reset 按钮。等待“USR”LED 闪烁，随后变为常亮“On”。当“USR”LED 变为“Off”时，松开 Reset 按钮——设备将进入 BOOTP 模式。
- 备用引导程序——关闭设备电源，按住 Reset 按钮，然后打开电源。等待“USR”LED 闪烁，随后变为常亮“On”。当“USR”LED 变为“Off”时，松开 Reset 按钮——设备将使用备用引导程序进入 BOOTP 模式。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

Netinstall：执行 Netinstall 时，请确保 ROS 文件和 Netinstall 软件均使用最新的 v7 版本。

## 接地 {#grounding}

设备带有接地连接（标记为 ⏚），应将其连接到设备所在塔架或建筑物的接地装置。这样做可大幅降低静电放电和雷击造成损坏的风险。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

- 24 V 0.5 A 电源适配器
- LAMP 支架
- 千兆 PoE 注入器

## 扩展槽和端口 {#extension-slots-and-ports}

- 产品代码：**LAMPGM&RG520F-EU**。
- CPU 双核：88F3720 800 MHz
- CPU 架构：ARM 64bit
- RAM 容量：512 MB
- RAM 类型：DDR3L
- 存储：32 MB，Flash
- 1G 以太网端口数量：1
- LTE 类别：20（2.0 Gbps 下行，200 Mbps 上行）
- LTE 调制解调器：RG520F-EU
- TAC：86945405
- 5G SA 类别：4.2 Gbps 下行，900 Mbps 上行。
- 5G NSA 类别：5.0 Gbps 下行，650 Mbps 上行。
- 3G 类别：R8（42.2Mbps 下行，5.76Mbps 上行）。
- MIMO 下行：4x4。
- 5G SA FDD 频段：1（2100 MHz）/ 3（1800 MHz）/ 5（850 MHz）/ 7（2600 MHz）/ 8（900 MHz）/ 20（800 MHz）/ 28（700 MHz）。
- 5G SA TDD 频段：38（2600 MHz）/ 40（2300 MHz）/ 41（2500 MHz）/ 75（1500 MHz）/ 76（1500 MHz）/ 77（3700 MHz）/ 78（3500 MHz）。
- 5G NSA FDD 频段：1（2100 MHz）/ 3（1800 MHz）/ 5（850 MHz）/ 7（2600 MHz）/ 8（900 MHz）/ 20（800 MHz）/ 28（700 MHz）。
- 5G NSA TDD 频段：38（2600 MHz）/ 40（2300 MHz）/ 41（2500 MHz）/ 75（1500 MHz）/ 76（1500 MHz）/ 77（3700 MHz）/ 78（3500 MHz）。
- LTE FDD 频段：1（2100 MHz）/ 3（1800 MHz）/ 5（850 MHz）/ 7（2600 MHz）/ 8（900 MHz）/ 20（800 MHz）/ 28（700 MHz）/ 32（1500 MHz）。
- LTE TDD 频段：38（2600 MHz）/ 40（2300 MHz）/ 41（2500 MHz）/ 42（3500 MHz）/ 43（3700 MHz）。
- 3G 频段：1（2100 MHz）/ 5（850 MHz）/ 8（900 MHz）。
- 尺寸：311 x 311 x 179 mm。
- 操作系统：RouterOS 版本 7，许可证级别 3
- 工作温度：-40°C 至 +70°C

## SIM 卡槽使用 {#sim-slot-usage}

SIM 卡槽专为 Micro SIM 卡设计。
Nano SIM 卡厚度不同，不建议配合转接器使用。

## 规格 {#specifications}

| Parameters | Description |
| --- | --- |
| Product Code | LAMPGM&RG520F-EU |
| **Architecture** | ARM 64bit |
| **CPU** | 88F3720 |
| **CPU Core Count** | 2 |
| **CPU Nominal Frequency** | 800 MHz |
| **CPU Threads Count** | 2 |
| **RouterOS License** | Level 3 |
| **Operating System** | RouterOS v7 |
| **RAM** | 512 MB |
| **Storage** | 32 MB FLASH |
| **MTBF** | Approximately 200'000 hours at 25°C |
| **Operating Temperature** | -40°C to +70°C |
| **Max Power Consumption** | 10 W |
| **Max Power Consumption without attachments** | 10 W |
| **Power** | PoE-IN, 12–56 V |
| **PoE in** | 802.3af/at |
| **Cooling** | Passive |
| **Ethernet** | 1 × 10/100/1000 Mbps |
| **Number of 1G Ethernet ports with Reverse PoE (PoE-in)** | 1 |
| **SIM** | 1 Modem (Micro SIM) |
| **eSIM** | Yes |
| **M.2 Slots** | 1 |
| **Mobile: 3G** | Category R8 (DL: 42.2 Mbps; UL: 5.76 Mbps) |
| **3G Bands** | 1 (2100 MHz), 5 (850 MHz), 8 (900 MHz) |
| **Mobile: LTE** | Category 20 (DL: 2.0 Gbps; UL: 200 Mbps) |
| **MIMO** | DL 4×4, UL 2×2 |
| **LTE FDD Bands** | 1 (2100 MHz), 3 (1800 MHz), 5 (850 MHz), 7 (2600 MHz), 8 (900 MHz), 20 (800 MHz), 28 (700 MHz), 32 (1500 MHz) |
| **LTE TDD Bands** | 38 (2600 MHz), 40 (2300 MHz), 41 (2500 MHz), 42 (3500 MHz), 43 (3700 MHz) |
| **5G NSA FDD Bands** | 1 (2100 MHz), 3 (1800 MHz), 5 (850 MHz), 7 (2600 MHz), 8 (900 MHz), 20 (800 MHz), 28 (700 MHz) |
| **5G NSA TDD Bands** | 38 (2600 MHz), 40 (2300 MHz), 41 (2500 MHz), 75 (1500 MHz), 76 (1500 MHz), 77 (3700 MHz), 78 (3500 MHz) |
| **5G SA FDD Bands** | 1 (2100 MHz), 3 (1800 MHz), 5 (850 MHz), 7 (2600 MHz), 8 (900 MHz), 20 (800 MHz), 28 (700 MHz) |
| **5G SA TDD Bands** | 38 (2600 MHz), 40 (2300 MHz), 41 (2500 MHz), 75 (1500 MHz), 76 (1500 MHz), 77 (3700 MHz), 78 (3500 MHz) |
| **TAC** | 86945405 |
| **IP Rating** | IP67 |
| **Certifications** | CE, EAC, ROHS |

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

有关重要安全说明和法规认证，请参阅 https://mikrotik.com/products 上提供的 Safety and Regulatory Information 文档。
导航到：Support & Downloads → Safety and Regulatory Information
