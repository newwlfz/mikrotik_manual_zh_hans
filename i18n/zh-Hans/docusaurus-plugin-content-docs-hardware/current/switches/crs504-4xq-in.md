---
title: "CRS504-4XQ-IN"
slug: /crs504-4xq-in
source: https://manual.mikrotik.com/hardware/crs504-4xq-in
captured_at: '2026-12-24T07:49:32.659Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

![CRS504-4XQ-IN](/img/7bf47cf0c9838e0b.jpg)

通往 100 Gigabit 网络世界最经济实惠、紧凑且节能的选择。该交换机是升级现有 10 或 25 Gigabit 网络的下一步。多种供电方式，双热插拔电源。完整规格和宣传册请参阅 [CRS504-4XQ-IN 产品页面](https://mikrotik.com/product/crs504_4xq_in)。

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

设备可通过两路交流输入供电，电压范围为 AC ⏦ 100-240 V。配备 IEC 电源接口的双电源用于冗余供电。直流插孔输入电压 36-57 V DC。2 针接线端子输入电压 36-57 V DC。PoE 输入 43-57 V DC。
最大负载下的功耗可达 41 W。

## 扩展槽和端口 {#extension-slots-and-ports}

- 产品代码 CRS504-4XQ-IN
- CPU QCA9531 650 MHz
- CPU 架构 MIPSBE
- CPU 核心数 1
- RAM 容量 64 MB
- 存储 16 MB，Flash
- 100Mbit 以太网端口数 1
- 100G QSFP28 端口数 4
- 交换芯片型号 98DX4310
- 尺寸 320 x 185 x 44 mm
- 操作系统 RouterOS v7，许可证级别 5
- 工作温度 -40°C 至 +70°C
- 100G QSFP28 支持速率：1x 100G；2x 50G；1x 50G；1x 40G；4x 25G；4x 10G；4x 1G。不支持：2x 40G

## Reset 按钮 {#reset-button}

- 要重置配置，请断开设备电源，按住 Reset 按钮，并在 USER（USR）LED 开始闪烁时松开。
- 要加载备份引导程序，请在接通电源前按住 Reset 按钮，然后在三秒后松开。
- 要启动 Netinstall 流程（以 BOOTP 模式引导设备以重新安装 RouterOS），请按住 Reset 按钮，接通设备电源，等待 USER（USR）LED 闪烁后变为稳定状态。当 USR LED 熄灭时，松开 Reset 按钮。
无论使用上述哪种选项，如果在设备接通电源前按住按钮，系统都会加载备份 RouterBOOT 引导程序。这对于 RouterBOOT 调试和恢复非常有用。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

![CRS504-4XQ-IN accessories: rack ears, K10 screw kit and two IEC cords](/img/718a693b261ca992.webp)

请访问帮助页面，了解 MikroTik SFP 模块兼容性与配置表：MikroTik wired interface compatibility

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。
