---
title: "CRS320-8P-8B-4S+RM"
slug: /crs320-8p-8b-4s-plus-rm
source: https://manual.mikrotik.com/hardware/crs320-8p-8b-4s-plus-rm
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T22:26:40.876Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![CRS320-8P-8B-4S+RM](/img/a9bb18c725c83d36.jpg)

## [CRS320-8P-8B-4S+RM](https://mikrotik.com/product/crs320_8p_8b_4s_rm)

首款 MikroTik 大功率 PoE++ 交换机——可轻松、经济地为符合行业标准的 802.3af/at/bt 设备供电。告别繁杂的电源线——使用 PoE++ 打造更整洁的空间！完整规格和宣传册请参阅 [CRS320-8P-8B-4S+RM 产品页面](https://mikrotik.com/product/crs320_8p_8b_4s_rm)。

## 安全警告 {#safety-warnings}

- 在处理任何设备之前，请了解与电路相关的危险，并熟悉预防事故的标准做法。
- 本产品的最终处置应遵守所有国家和地区的法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本设备设计用于机架安装。开始安装前，请仔细阅读安装说明。未使用正确的硬件或未遵循正确的操作步骤，可能导致人员面临危险以及系统损坏。
- 本产品设计用于室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商批准且可在本产品原包装中找到的电源和附件。
- 插座应安装在设备附近，并且应易于插拔。
- 将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，并自行承担操作风险！
- 设备发生故障时，请断开其电源。最快的断开方式是将电源插头从电源插座中拔出。
- 遵循当地国家法规是客户的责任。所有 MikroTik 设备必须由专业人员安装。
- 本产品为 A 类产品。在住宅环境中，本产品可能造成无线电干扰，此时用户可能需要采取适当的措施。

## 快速入门 {#quickstart}

- 将 PC 连接到任意以太网端口；
- 将设备连接到电源；
- 将网卡的 IP 设置配置为 192.168.88.2/24；
- 在网页浏览器中使用 WebFig，或使用“WinBox”配置工具 https://mt.lv/winbox。**提供多种配置方式以确保可访问性；**
- 在网页浏览器中打开 `http://192.168.88.1` 开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡查找设备，然后使用 MAC 地址进行连接。用户名为“**admin**”，没有密码（某些型号的用户名和无线密码请查看设备标签）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 安装 {#mounting}

本设备设计用于室内使用，可使用随附的机架挂耳安装在机架式机箱中，也可放置在桌面上。如果希望将设备放置在平面上，请在路由器底部贴上橡胶脚垫；如果指定用于机架式机箱，请使用十字螺丝刀将机架挂耳安装到设备两侧：

- 将机架耳安装到设备两侧，拧紧四颗螺丝将其固定到位，如图所示。
![用两颗螺丝固定在设备前部的机架耳](/img/837a6d2bb5f312fe.webp)
- 将设备放入机架机箱，对准安装孔，使设备顺利就位。
- 拧紧螺丝将其固定到位。
设备不具备防水保护，请确保将设备放置在干燥且通风的环境中。
建议为设备使用 Cat6 网线。
本设备的安装和配置应由具备资质的人员完成。

## 供电 {#powering}

该设备配备 1 个热插拔 IEC 型 AC 电源，功率 636 W，支持 100-240 V AC（约 50/60 Hz，最大 11 A）。

第二个 PSU 插槽用于安装相同的热插拔 IEC 型 AC 电源，功率 636 W，支持 100-240 V AC（约 50/60 Hz，最大 11 A）。

不带附件时的最大功耗为 36 W。在最大负载下使用两个电源时，功耗可达 1150 W。

## 配置 {#configuration}

完整的 RouterOS 和 SwOS 文档位于 [https://mt.lv/help](https://mt.lv/help)。除主以太网端口上的 IP 地址外，该设备未进行预配置。由于默认情况下所有端口都已交换在一起，因此可以从任意端口连接。需要按照上方链接的文档手册应用其他配置。

初始连接必须通过以太网线缆完成，可使用网络浏览器中的 **WebFig** 或 **WinBox** 工具。使用 **WinBox** 从任意端口连接到默认 IP 地址 `192.168.88.1`，用户名为“**admin**”，密码为空（对于某些型号，请查看贴纸上的用户和无线密码）。

如果 IP 连接不可用，也可以使用 **WinBox** 工具通过设备的 MAC 地址进行连接。这仅在设备已启动 RouterOS 时适用。

出于恢复目的，可以从网络引导设备，请参阅 [Reset button](./hardware/crs320-8p-8b-4s-plus-rm/#reset-button)。

该设备配备 RJ45 串口，默认设置为 115200 bit/s、8 个数据位、1 个停止位、无奇偶校验。可使用标准 RJ45 转 COM 线缆；引脚定义请参阅 [RouterOS 文档](https://mt.lv/help)。Marvell Prestera 交换芯片功能请参阅 [Marvell Prestera 交换芯片功能](./docs/bridging-and-switching/marvell-prestera-switch-chip-features/) 手册。

## 电源输出 {#power-output}

该设备可通过其以太网端口为外部设备提供 PoE 供电。所有端口均提供约 54V 电压。

**以太网端口 1 至 8** 可为 802.3 af/at 设备供电。默认情况下，PoE 模式设置为 auto，可确保不会损坏设备。它会自动检测支持 PoE 的设备并提供供电。一旦检测到 PoE 设备，就会为其供电，PoE LED 随之点亮。
**以太网端口 9 至 16** 可为 802.3 af/at/bt 设备供电，支持“Type 3”（Class 5-6）和“Type 4”（Class 7-8）。
每个 802.3 af/at 端口均可在高电压下提供最高 30W 功率。
每个 802.3 bt 端口可提供最高 90W 功率。

仅支持完全符合 802.3 at/af/bt 标准的 PD 设备：mAP-lite、RB1100AHx4、CRS510-8XS-2XQ、CRS504-4XQ-OUT、CRS504-4XQ-IN

如果接地路径由电源或接地线产生，则 NetMetal ax 等非隔离设备可能导致接地环路问题。
如需使用此类设备，应使用 RBGPOE-CON-HP 以提供电气隔离

## 使用场景方案 {#use-case-schemes}

### 推荐连接方案中使用的术语说明 {#description-of-terminology-used-in-the-recommended-connection-schemes}

与之前的 802.3 af/at 供电设备不同，这是我们的首款完整实现 802.3 af/at/bt 标准的 PoE 交换机。它仅支持完全符合 802.3 af/at/bt 标准的受电设备，例如 CRS510-8XS-2XQ-IN、CRS504-4XQ-IN、CRS504-4XQ-OUT、FTC11XG、mAP lite、RB1100AHx4 以及未来的型号。

**PSE** - 供电设备。
**PD** - 受电设备。
**PSU** - 电源单元。
**AF/AT** - IEEE 802.3af 和 802.3at 是 Power over Ethernet（PoE）标准，允许以太网线缆在传输数据的同时传输电力，为 IP 摄像机、无线接入点和 VoIP 电话等设备供电。
**8P** - 八个 IEEE 802.3 af/at 端口。
**8B** - 八个 IEEE 802.3 bt 端口。

#### 使用场景 1 {#use-case-1}

可将 **802.3 af/at/bt** 设备（例如 CRS504-4XQ-OUT、CRS510-8XS-2XQ-IN 或 CRS504-4XQ-IN）连接到某个 **8B** 端口，但不得再将其连接到接地的 **PSU**。

![Use case 1: CRS320-8P-8B-4S+RM 8B ports power CRS504 and CRS510 devices, link to a grounded PSU crossed out](/img/7ba88acb3f5466e1.webp)

#### 使用场景 2 {#use-case-2}

要为 Passive PoE 设备供电，应使用 RBGPOE-CON-HP。为冗余考虑，可使用接地或浮地的 **PSU**。

![Use case 2: CRS320-8P-8B-4S+RM feeding a NetMetal ax through RBGPOE-CON-HP, with a grounded or floating PSU](/img/4fe5847c663f97ad.webp)

#### 用例 3 - 非隔离 PoE 的 802.3 af/at 受电设备的特殊情况 {#use-case-3---special-cases-for-8023-afat-powered-device-with-non-isolated-poe}

- 应避免任何接地连接。
- 如果必须接地，则非隔离 PoE 的受电设备应使用 RBGPOE-CON-HP。
- 接地的 PSU 不能同时用于受电设备。
- SFP 插槽、USB 和 RS232 端口不应接地。

![Case 3 diagram: CRS320-8P-8B-4S+RM with non-isolated PDs, grounded PSU and RBGPOE-CON-HP](/img/26252a58bcdf000a.webp)

## Reset 按钮 {#reset-button}

`reset` 按钮具有以下功能：

- 在启动期间按住此按钮，直到 USR LED 开始闪烁，然后松开按钮以重置 RouterOS 配置。
- 按住 Reset 按钮并给设备通电（等待直到 “USR” LED 开始闪烁，随后稳定为 “On”，当 “USR” LED 变为 “Off” 时松开 Reset 按钮）——设备将以 bootp 模式启动，使用 Netinstall 重新安装 RouterOS。**MGMT/BOOT 以太网端口用于 Netinstall 过程。** 有关使用 Netinstall 恢复工具的详情，请参阅 RouterOS 文档。

无论使用上述哪种方式，如果在设备通电前按下按钮，系统将加载备份 RouterBOOT 加载程序。若只需加载备份 RouterBOOT 而不重置，请在 LED 开始闪烁前松开按钮。该功能适用于 RouterBOOT 调试和恢复。

## 扩展槽和端口 {#extension-slots-and-ports}

- 16 个千兆以太网端口（支持 Auto MDI/X，可使用直通线或交叉线连接其他网络设备）。
- 4 个 10G SFP 端口。
- MGMT/BOOT 标记端口。
- RJ45 串口。

## LED indicators

- PWR LED 在路由器通电时点亮。
- USER LED 指示设备以不同模式启动时的状态，例如重置配置或为 Netinstall 工具启动设备。
- PoE FAULT LED 指示超出 PoE 总输出上限。
- FAN FAULT LED 指示任一冷却风扇存在问题。
- 三角形 LED（顶行）指示 PoE-Out 状态：**红色 LED：** 指示相应端口使用 PoE 802.3af/at。
- **闪烁的单个红色 LED：** 指示启动低压或高压（802.3af/at）设备时出现问题。
- **紫色 LED：** 指示相应端口使用 PoE 802.3bt。
- **闪烁的单个紫色 LED：** 指示启动高压（802.3bt）设备时出现问题。
- 方形橙色和绿色以太网端口 LED 指示各个以太网端口活动。
- 三角形 SFP+ 端口绿色 LED 指示各个 SFP+ 端口活动。

## 规格 {#specifications}

| Parameters | Description |
| --- | --- |
| **Product Code** | CRS320-8P-8B-4S+RM |
| **Architecture** | ARM 32-bit |
| **CPU** | 98DX226S, 2 core, 800 MHz |
| **Switch chip model** | 98DX226S |
| **RAM** | 256 MB |
| **Storage** | 32 MB, Flash |
| **10/100/1000 Ethernet ports** | 17 (16 with PoE-out) |
| **SFP+ ports** | 4 |
| **PoE-out** | 802.3af/at/bt |
| **PoE-out ports** | Ether1-Ether8 (802.3af/at), Ether9-Ether16 (802.3bt) |
| **Maximum output per port** | Up to 90 W (802.3bt) |
| **AC input** | 100-240 V, 50/60 Hz |
| **Number of PSU slots** | 2 |
| **Max power consumption** | 600 W (1150 W with a second PSU) |
| **Max power consumption without attachments** | 36 W |
| **Cooling** | 3 fans |
| **Operating temperature** | -10 °C to +50 °C |
| **Operating System** | RouterOS v7 / SwOS (dual boot) |
| **MTBF** | Approximately 200,000 hours at 25 °C |
| **Certification** | CE, EAC, ROHS |
| **IP rating** | IP20 |

有关本产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/crs320_8p_8b_4s_rm

## 配件 {#accessories}

包装包含随设备附带的以下配件：

![CRS320-8P-8B-4S+RM accessories: IEC cord and rackmount ears](/img/185d3677850674bc.webp)

支持的 SFP 模块请参阅 [MikroTik 有线接口兼容性](./docs/wired-connections/mikrotik-wired-interface-compatibility/) 表。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本和 SwOS。出厂预装的具体 RouterOS 版本列于 `/system resource` 中。其他操作系统尚未经过测试。
