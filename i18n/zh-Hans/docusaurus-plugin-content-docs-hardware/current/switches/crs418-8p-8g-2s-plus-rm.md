---
title: "CRS418-8P-8G-2S+RM"
slug: /crs418-8p-8g-2s-plus-rm
source: https://manual.mikrotik.com/hardware/crs418-8p-8g-2s-plus-rm
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T22:55:06.597Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![CRS418-8P-8G-2S+RM](/img/a54103a4a956c035.jpg)

您需要一台功能更强的交换机。因此，我们打造了一台功能齐全的交换机！16x (+1) 个千兆以太网端口（其中 8x 支持 PoE-out），双 10G 上行链路，以及强大的四核 2.2 GHz ARM CPU。其性能足以替代大多数中小型办公室路由器，速度约为 CRS320 或 CRS328 的 3 倍……而且价格更实惠！完整规格和宣传册请参阅 [CRS418-8P-8G-2S+RM 产品页面](https://mikrotik.com/product/crs418_8p_8g_2s_rm)。

## 安全警告 {#safety-warnings}

在操作任何设备之前，请了解与电气电路相关的危险，并熟悉防止事故的标准做法。
本产品的最终处置应依照所有国家法律和法规进行。
设备的安装必须符合当地和国家的电气规范。
本设备设计用于机架式安装。开始安装前，请仔细阅读安装说明。未使用正确的硬件或未遵循正确的操作步骤，可能导致人员处于危险境地并对系统造成损坏。
本产品设计用于室内安装。请将本产品远离水、火、潮湿或高温环境。
仅使用制造商批准且可在本产品原包装中找到的电源和附件。
插座应安装在设备附近，并应易于触及。
将系统连接到电源之前，请阅读安装说明。
无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
设备发生故障时，请断开其电源。最快的方法是将电源插头从插座中拔出。
用户有责任遵守当地国家法规。所有 MikroTik 设备必须由专业人员安装。
本产品为 A 类产品。在住宅环境中，本产品可能造成无线电干扰，此时用户可能需要采取适当的措施

## 快速入门 {#quickstart}

- 将 PC 连接到任意以太网端口；
- 将设备连接到电源；
- 将网卡的 IP 设置配置为 192.168.88.2/24；
- 在网页浏览器中使用 WebFig，或使用“WinBox”配置工具 https://mt.lv/winbox。**提供多种配置方式以确保可访问性；**
- 在网页浏览器中打开 http://192.168.88.1 开始设置。如果该 IP 地址不可用，请使用 WinBox 并选择“Neighbors”选项卡查找设备。然后使用 MAC 地址连接。用户名为“admin”，没有密码（或者，对于某些型号，请查看标签上的用户和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 安装 {#mounting}

本设备设计用于室内，可使用随附的机架安装支架安装在机柜中，也可直接放置在桌面上。如果打算将设备放置在平面上，请在路由器底部安装橡胶脚垫；如果指定用于机柜安装，请使用十字螺丝刀在设备两侧安装机架挂耳：

- 将机架挂耳和后部支撑耳安装到设备两侧，拧紧四颗螺丝将其固定到位，如图所示。
![机架挂耳用两颗螺丝固定在设备前部](/img/837a6d2bb5f312fe.webp)
- 将设备放入机柜并对准孔位，使其安装到位。
- 拧紧螺丝将其固定。
本设备不具备防水防污保护，请确保将设备放置在干燥、通风的环境中。
建议为设备使用 Cat6 网线。
本设备的安装和配置应由具备资质的人员完成。

## 供电 {#powering}

设备配备两个 250 W 电源，支持 100-240 V ⏦（~ 50/60 Hz，最大 4.5 A）。
不安装附件时最大功耗为 28 W，在最大负载下可达 215 W。

## 配置 {#configuration}

RouterOS 的完整文档见：https://mt.lv/help。可使用 Web 浏览器中的 WebFig 或“WinBox”配置工具 https://mt.lv/winbox 配置设备。**提供多种配置方法以确保可访问性。**
**要开始设置，请在 Web 浏览器中打开 http://192.168.88.1。如果 IP 地址不可用，请使用 WinBox 并选择“Neighbors”选项卡以查找设备。继续使用 MAC 地址连接。用户名为“admin”，没有密码（或者，对于某些型号，请查看标签上的用户密码和无线密码）。
设备配备 RJ45 串口，默认设置为 115200 bit/s、8 个数据位、1 个停止位、无奇偶校验。为进行恢复，可以从网络重新安装设备，请参阅 Reset 按钮。

Marvell Prestera 交换芯片功能用户手册

## Buttons

**Reset 按钮**：

- 在启动过程中按住此按钮，直到 USER LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置。
- 按住 Reset 按钮并给设备通电（等待 "USER" LED 闪烁后变为常亮 "On"，当 "USER" LED 变为 "Off" 时松开 Reset 按钮）——设备将以 BOOTP 模式启动，以使用 Netinstall 重新安装 RouterOS。**MGMT/BOOT 以太网端口用于 Netinstall 过程。**有关使用 Netinstall 恢复实用程序的信息，请参阅 RouterOS 文档。
无论使用上述哪种选项，如果在给设备通电之前按下按钮，系统都将加载备份 RouterBOOT 引导程序。在 LED 开始闪烁之前松开按钮，则仅加载备份 RouterBOOT 而不进行重置。这对于 RouterBOOT 调试和恢复很有用。

## 扩展槽和端口 {#extension-slots-and-ports}

- 产品编码：**CRS418-8P-8G-2S+RM**。
- CPU：四核 IPQ-8072 2.2 GHz。
- CPU：ARM 64 位架构。
- RAM 容量：1 GB。
- RAM 类型：DDR3L。
- 存储：128 MB，NAND。
- 1G 以太网端口数量：17。
- 10G SFP+ 以太网端口数量：2。
- 支持 PoE-out 的 1G 以太网端口数量：8。
- PoE-out 端口：Ether9-Ether16，802.3af/at，总输出功率 150 W。
- 1 个 RJ45 控制台端口（设置为 115200bits/s、8 个数据位、1 个停止位，无奇偶校验）。
- USB：1 个 USB 3.0 A 型。
- 交换芯片型号：98DX226S。
- 尺寸：443 x 156 x 44 mm。
- 操作系统 RouterOS：v7，许可证级别 5。
- 工作温度：-20°C 至 +70°C。
- IP：20。
请访问帮助页面，查看 MikroTik SFP 模块兼容性及配置表：MikroTik 有线接口兼容性

## LED indicators

- 路由器通电时，PWR LED 点亮。
- 设备上电进入不同模式时，USER LED 指示设备状态，例如重置配置或启动设备以使用 Netinstall 工具。
- FAULT LED 指示任一冷却风扇出现问题。
- 顶部一排三角形 LED 指示 PoE 输出状态。绿色 LED 表示相应端口使用低电压，红色 LED 表示高电压。单个绿色 LED 闪烁：启动低电压设备时出现问题。单个红色 LED 闪烁：高电压设备出现问题。
- SFP+ 端口绿色 LED 指示各个 SFP+ 端口活动。

## 配件 {#accessories}

包装包含随设备附带的以下配件：

![CRS418-8P-8G-2S+RM accessories: two IEC cords, K-54 kit and rack ears](/img/d201868947880e27.webp)

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。
