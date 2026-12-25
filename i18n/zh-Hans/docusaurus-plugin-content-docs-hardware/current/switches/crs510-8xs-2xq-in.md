---
title: "CRS510-8XS-2XQ-IN"
slug: /crs510-8xs-2xq-in
source: https://manual.mikrotik.com/hardware/crs510-8xs-2xq-in
captured_at: '2026-12-24T07:49:32.659Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

![CRS510-8XS-2XQ-IN](/img/da327122ff8856a5.jpg)

一款多功能的 100 Gigabit 交换机，兼具速度、性价比和多样化的连接选项。配备 2 个 100 Gigabit QSFP28 端口、8 个 25 Gigabit SFP28 端口和双热插拔电源。完整规格和产品手册请参阅 [CRS510-8XS-2XQ-IN 产品页面](https://mikrotik.com/product/crs510_8xs_2xq_in)。

## 安全警告 {#safety-warnings}

在操作任何设备之前，应了解电路相关的危险，并熟悉防止事故的标准做法。
本产品的最终处置应遵守所有国家和地区的法律法规。
设备的安装必须符合当地和国家的电气规范。
本设备设计用于安装在机架中。开始安装前请仔细阅读安装说明。未使用正确的硬件或未遵循正确的操作步骤，可能导致人员处于危险环境并损坏系统。
本产品设计用于室内安装。请使本产品远离水、火、潮湿或高温环境。
仅使用制造商认可的电源和附件，相关信息可在本产品的原始包装中找到。
连接系统电源之前，请先阅读安装说明。
对于因不当使用设备而造成的任何事故或损坏，我们无法提供保证。请谨慎使用本产品，风险自负！
设备发生故障时，请断开其电源。最快的方法是拔下电源插座上的电源插头。
客户有责任遵守当地国家的法规，包括在合法的频率信道内运行、输出功率、线缆要求以及动态频率选择（DFS）要求。所有 MikroTik 设备必须由专业人员安装。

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

该设备专为室内使用而设计，可使用随附的机架安装件安装在机架式机箱中，也可放置在桌面上。如果希望将设备放置在平坦表面上，请在路由器底部安装橡胶脚垫；如果指定用于机架式机箱，请使用十字螺丝刀将机架挂耳安装到设备两侧：

- 如图所示，在设备两侧安装机架耳，并拧紧四颗螺钉将其固定到位。
- 将设备放入机架式机箱，并与孔位对齐，使设备顺利安装。
- 拧紧螺钉将其固定到位。
![用四颗螺钉固定在设备侧面的机架安装耳](/img/27bf22aa32ecbced.webp)

该设备的 IP 防护等级为 IPX0。该设备不具备防水保护，请确保将设备放置在干燥通风的环境中。建议为本设备使用屏蔽 Cat5/6 线缆。本设备的安装*和配置应由具备资质的人员完成。*

## 配置 {#configuration}

RouterOS 的完整文档位于：https://mt.lv/help。可使用 WebFig 在网页浏览器中配置设备，或使用“WinBox”配置工具 https://mt.lv/winbox。**提供多种配置方式以确保可访问性。**
**要开始设置，请在网页浏览器中打开 http://192.168.88.1。如果该 IP 地址不可用，请使用 WinBox 并选择“Neighbors”选项卡查找设备。请使用 MAC 地址继续连接。用户名为“admin”，没有密码（或者对于某些型号，请查看贴纸上的用户密码和无线密码）。
设备配备一个 RJ45 串口，默认设置为 115200 bit/s、8 个数据位、1 个停止位、无奇偶校验。出于恢复目的，可以从网络重新安装设备，请参阅 Reset 按钮。

Marvell Prestera 交换芯片功能用户手册

## 供电 {#powering}

- DC 输入数量 3（PoE-in、DC jack、2-pin terminal）
- PoE-in 输入电压 43-57 V，Passive PoE 或 802.3bt Class 6
- DC jack 输入电压 36-57 V
- 2-pin terminal 输入电压 36-57 V
- AC 输入数量 2
- AC 输入范围 100-240 V
- 频率 47-63 Hz
- 无附件时最大功耗 27 W
- 最大功耗 45 W

## 扩展槽和端口 {#extension-slots-and-ports}

- 产品代码 CRS510-8XS-2XQ-IN
- CPU QCA9531 650 MHz
- CPU 架构 MIPSBE
- CPU 核心数 1
- RAM 容量 128 MB
- 存储 32 MB，Flash
- 100M 以太网端口数量 1
- 25G SFP28 端口数量 8
- 100G QSFP28 端口数量 2
- 交换芯片型号 98DX4310
- 尺寸 320 x 185 x 44 mm
- 操作系统 RouterOS v7，许可证级别 5
- 工作温度 -40°C 至 +70°C

## Reset 按钮 {#reset-button}

RouterBOOT 复位按钮具有以下功能。按住按钮并接通电源，然后：

- 当绿色 LED 开始闪烁时松开按钮，可将 RouterOS 配置重置为默认值。
- 当 LED 变为常亮绿色时松开按钮，可清除所有配置并恢复默认值。
- 当 LED 熄灭（约 20 秒）后松开按钮，设备将查找 Netinstall 服务器（通过网络重新安装 RouterOS 时需要）。
无论使用上述哪种选项，如果在设备通电前按下按钮，系统将加载备份 RouterBOOT 引导程序。适用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

![CRS510-8XS-2XQ-IN accessories: two IEC cords, rack ears for CRS510, K10 screw kit and connector plug](/img/ef3af0d9213c99f8.webp)

请访问帮助页面，了解 MikroTik SFP 模块兼容性与配置表：MikroTik wired interface compatibility

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。
