---
title: "CRS504-4XQ-OUT"
slug: /crs504-4xq-out
source: https://manual.mikrotik.com/hardware/crs504-4xq-out
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T22:55:06.597Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![CRS504-4XQ-OUT](/img/88498ad0f5a4d896.jpg)

随时随地实现经济实惠、紧凑且高能效的 100 Gbps 网络！IP66 防护外壳、4 个 100 Gigabit 端口，以及多种供电方式。完整规格和手册请参阅 [CRS504-4XQ-OUT 产品页面](https://mikrotik.com/product/crs504_4xq_out)。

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
- 使用 Web 浏览器中的 WebFig 或“WinBox”配置工具 https://mt.lv/winbox。**提供多种配置方法以确保可访问性；**
- 在 Web 浏览器中打开 http://192.168.88.1 开始设置。如果 IP 地址不可用，请使用 WinBox 并选择“Neighbors”选项卡查找设备。然后使用 MAC 地址进行连接。用户名为“admin”，没有密码（或者，对于某些型号，请查看贴纸上的用户和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本可确保最佳性能、稳定性和安全更新；
- 设置路由器密码。
该设备应使用于光纤应用中，线缆可穿过电缆密封接头，然后连接到 QSFP 模块。它还支持带有不可分离连接器的 DAC、AOC 和 Breakout 线缆，但在某些端口上，只有在取下电缆密封接头后才能使用这些线缆。请注意，使用该设备时不安装电缆密封接头会将其 IP 防护等级从 IP66 降低到 IP54。

## 安装 {#mounting}

## 250

## 供电 {#powering}

- 直流输入数量：3（PoE-in、DC jack、2-pin terminal）
- PoE-in 输入电压：43-57 V 802.3bt
- DC jack 输入电压：36-57 V
- 2-pin terminal 输入电压：36-57 V
- 电源适配器标称电压：48 V
- 电源适配器标称电流：0.95 A
- 最大功耗（不含附件）：25 W
- 最大功耗：38 W

## 配置 {#configuration}

RouterOS 完整文档位于：https://mt.lv/help 可使用 WebFig 在 Web 浏览器中或使用“WinBox”配置工具 https://mt.lv/winbox 配置设备。**提供多种配置方法，以确保可访问性。**
**要开始设置，请在 Web 浏览器中打开 http://192.168.88.1 开始设置。如果该 IP 地址不可用，请使用 WinBox 并选择“Neighbors”选项卡查找设备。请继续使用 MAC 地址进行连接。用户名为“admin”，没有密码（或者，对于某些型号，请查看贴纸上的用户密码和无线密码）。
设备配备 RJ45 串口，默认设置为 115200 bit/s、8 个数据位、1 个停止位、无奇偶校验。如需恢复，可从网络重新安装设备，请参见 Reset 按钮。

Marvell Prestera 交换芯片功能用户手册

## 扩展槽和端口 {#extension-slots-and-ports}

- 4CRS504-4XQ-OUT
- 产品代码 CRS504-4XQ-OUT
- CPU QCA9531 650 MHz
- CPU 架构 MIPSBE
- CPU 核心数 1
- RAM 大小 128 MB
- 存储 32 MB，Flash
- 100M 以太网端口数量 1
- 100G QSFP28 端口数量 4
- 交换芯片型号 98DX4310
- IP 防护等级 IP66
- 尺寸 330 x 200 x 70 mm
- 操作系统 RouterOS v7，许可证级别 5
- 工作温度 -40°C 至 +70°C

## Reset 按钮 {#reset-button}

- 要重置配置，请断开设备电源，按住 Reset 按钮，并在 USER（USR）LED 开始闪烁时松开。
- 要加载备份引导程序，请在接通电源前按住 Reset 按钮，然后在三秒后松开。
- 要启动 Netinstall 流程（以 BOOTP 模式引导设备以重新安装 RouterOS），请按住 Reset 按钮，接通设备电源，等待 USER（USR）LED 闪烁后变为稳定状态。当 USR LED 熄灭时，松开 Reset 按钮。
无论使用上述哪种选项，如果在设备接通电源前按住按钮，系统都会加载备份 RouterBOOT 引导程序。这对于 RouterBOOT 调试和恢复非常有用。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

![CRS504-4XQ-OUT accessories: 48 V 0.95 A power adapter, Gigabit PoE injector, hose clamp, K-41 and K-72 fastening sets](/img/da4a2e2f6fc0b0d2.webp)

请访问帮助页面，查看 MikroTik SFP 模块兼容性和配置表：MikroTik 有线接口兼容性

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。
