---
title: "CRS112-8P-4S-IN"
slug: /crs112-8p-4s-in
source: https://manual.mikrotik.com/hardware/crs112-8p-4s-in
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T22:26:40.876Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![CRS112-8P-4S-IN](/img/78b019d8a11164d7.jpg)

## [CRS112-8P-4S-IN](https://mikrotik.com/product/crs112_8p_4s_in)

CRS112 是一台网络交换机，具有八个千兆以太网端口和四个 SFP 端口。它已完成配置，所有端口均已加入同一个交换组。建议设置密码以保护设备安全。该设备兼容 1.25G SFP 模块。CRS112-8P 可通过 PoE 为其他设备供电。完整规格和产品手册请参阅 [CRS112-8P-4S-IN 产品页面](https://mikrotik.com/product/crs112_8p_4s_in)。

## 安全警告 {#safety-warnings}

- 在处理任何设备之前，应了解电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家和地区的法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本设备设计用于机架安装。开始安装前请仔细阅读安装说明。使用错误的硬件或未遵循正确的操作步骤，可能导致人员处于危险境地并损坏系统。
- 本产品设计用于室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商认可的电源和配件，这些可在本产品的原包装中找到。
- 将系统连接到电源之前，请阅读安装说明。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的方法是拔下电源插座上的电源插头。
- 客户有责任遵守当地国家和地区的法规，包括在合法频率信道内运行、输出功率、线缆要求以及动态频率选择（DFS）要求。所有 MikroTik 设备必须由专业人员安装。

## 快速入门 {#quickstart}

默认配置下，Switch 模式的所有接口均处于交换状态；LAN 配置。所有端口均已桥接，并在网桥上设置 IP 192.168.88.1/24。

- 将设备放置在平坦表面上；
- 将 PC 连接到任意以太网端口；
- 将设备连接到电源；
- 将网卡的 IP 设置配置为 192.168.88.2/24；
- 应使用 Web 浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 进行配置。**提供多种配置方法以确保可访问性；**
- 在 Web 浏览器中打开 `http://192.168.88.1` 开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡查找设备。然后使用 MAC 地址进行连接。用户名为“**admin**”，没有密码（或者，对于某些型号，请查看贴纸上的用户密码和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 供电 {#powering}

设备具有两个直流输入电源插孔（外径 5.5 mm、内径 2 mm，母座，中心针为正极）。其中一个直流输入支持 48-57 V DC，另一个支持 18-28 V DC。随机仅附带一个 28 V PSU。可以同时使用其中一个或两个输入，这也会影响 PoE 输出功能（见下文）。该设备自身在最大负载下的功耗最高为 12 W。

## PoE output

该设备可通过其以太网端口为外部设备提供 PoE 供电。输出电压将根据所连接的适配器类型以及所连接设备所需的电压自动选择。设备可为 802.3af/at 设备供电，但必须单独购买 48 V PSU。默认情况下，PoE 模式设置为 auto，该模式不会损坏非 PoE 设备，并会自动检测支持 PoE 且具有所需电压的设备。检测到 PoE 设备后，设备将为其供电并点亮 PoE LED。使用随附的 28 V PSU 时，该模式下每个以太网端口的最大输出电流为 1 A，所有端口的总最大值为 2.8 A。在 802.3af/at 高功率模式下，每个端口的最大输出为 450 mA，总最大值为 1.4 A。

## 配置 {#configuration}

设备已配置为交换机，192.168.88.1 作为网桥接口的管理 IP。除本文档所述内容外，RouterOS 还包含许多配置选项。建议从这里开始熟悉各种可能的功能：https://mt.lv/help 如果无法建立 IP 连接，可以使用 WinBox 工具（https://mt.lv/winbox）通过设备的 MAC 地址进行连接。
设备配有一个 RJ45 串口，默认设置为 115200 bit/s、8 个数据位、1 个停止位、无校验。可使用标准 RJ45 转 COM 线缆，引脚定义见文档（参见上方链接）。
为便于恢复，可以从网络引导设备，详见下一节。

## Reset 按钮 {#reset-button}

复位按钮具有以下功能：

- 在启动过程中按住此按钮，直到 LED 指示灯开始闪烁，然后松开按钮即可重置 RouterOS 配置。
- 继续按住按钮 5 秒以上，或直到用户 LED 熄灭，然后松开按钮，使 RouterBOARD 查找 Netinstall 服务器。Netinstall 过程使用第一个以太网端口。有关使用 Netinstall 恢复工具的说明，请参阅 RouterOS 文档。

无论使用上述哪种选项，如果在设备通电之前按下按钮，系统都会加载备份 RouterBOOT 引导程序。这适用于 RouterBOOT 调试和恢复。

## LED indicators

- 当路由器通过 DC 插孔供电时，Power LED 点亮。
- 用户 LED 可通过 RouterOS 配置。
- 方形端口 LED 指示各个以太网端口和 SFP 端口的状态。
- 三角形 LED 指示 PoE 输出状态。绿色 LED 表示相应端口使用低电压，红色 LED 表示高电压。单个绿色 LED 闪烁：低电压设备启动出现问题。单个红色 LED 闪烁：高电压设备出现问题。所有 PoE LED 闪烁：插入其中一个端口的 PSU 电压不正确。

## 安装 {#mounting}

该设备设计用于室内，需放置在平坦表面上，所有需要的线缆均连接至设备正面。如果所需的安装位置为机架式机箱，请将机架安装支架固定到设备两侧，并用螺钉牢固拧紧。

![Note](/img/89a51fc3d8a42270.webp)

 接地螺钉位于设备机壳背面，请相应连接以实现有效接地。
壁挂安装时，请确保线缆进线方向朝下。
该设备的 IPX 防护等级为 IPX0。建议使用 Cat6 屏蔽线缆。

## 接地 {#grounding}

设备机箱背面带有接地蝶形螺母。可将接地线连接到该蝶形螺母，再接到服务器机房通常配备的接地母排，后者再连接至大地接地。

## 规格 {#specifications}

| **Parameter** | **Value** |
| --- | --- |
| **Product Code** | CRS112-8P-4S-IN |
| **Architecture** | MIPSBE |
| **CPU** | QCA8511 |
| **CPU Core Count** | 1 |
| **CPU Frequency** | 400 MHz |
| **Switch Chip Model** | QCA8511 |
| **RAM** | 128 MB |
| **Storage** | 16 MB FLASH |
| **RouterOS License** | Level 5 |
| **Operating System** | RouterOS |
| **10/100/1000 Ethernet Ports** | 8 |
| **1G Ethernet Ports with PoE-out** | 8 |
| **SFP Ports** | 4 |
| **Serial Console Port** | RJ45 |
| **DC Inputs** | 2 (DC jack) |
| **DC Voltage** | 18–28 V / 48–57 V |
| **Max Power Consumption** | 160 W |
| **Max Power (no attachments)** | 10 W |
| **Cooling** | Passive |
| **PoE-Out** | 802.3af/at (Ether1–Ether8) |
| **PoE-Out Current (low voltage)** | 1 A per port |
| **PoE-Out Current (high voltage)** | 450 mA per port |
| **Max Total PoE-Out** | 2.8 A (18–28 V) / 1.4 A (48–57 V) |
| **Monitoring** | PCB temperature monitor |
| **Certifications** | CE, EAC, ROHS |
| **Dimensions** | 200 × 142 × 44 mm |
| **Operating Temperature** | -20°C to +60°C |
| **Ingress Protection** | IP20 |

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

![CRS112-8P-4S-IN accessories: IEC cord, 28V 3.4A power adapter, ears and K-48 fastening set](/img/f6a7b94821766f63.webp)

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。
