---
title: "FiberBox Plus"
slug: /fiberbox-plus
source: https://manual.mikrotik.com/hardware/fiberbox-plus
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T22:55:06.597Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![FiberBox Plus](/img/9bbf101a7bc9df03.jpg)

10 Gigabit 室外网络的极致性价比之选。高杆、立杆或铁塔——连接安全无忧！netFiber 9 的高性能经济版本。完整规格和手册请参阅 [FiberBox Plus 产品页面](https://mikrotik.com/product/fiberboxplus)。

## FiberBox Plus (CRS305-1G-4S+OUT)

## 安全警告 {#safety-warnings}

操作任何设备之前，了解电路相关的危险，并熟悉防止事故的标准做法。
本产品的最终处置应遵循所有国家法律和法规。
设备安装必须符合当地和国家的电气规范。
本设备设计用于机架安装。开始安装前请仔细阅读安装说明。未使用正确的硬件或未遵循正确的操作步骤可能导致人员危险和系统损坏。
本产品设计用于室内安装。使本产品远离水、火、潮湿或高温环境。
仅使用制造商批准的电源和附件，这些可在本产品的原始包装中找到。
将系统连接到电源之前，请阅读安装说明。
无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
设备发生故障时，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
客户有责任遵守当地国家法规，包括在合法频率信道、输出功率、布线要求以及动态频率选择（DFS）要求范围内运行。所有 MikroTik 设备必须由专业人员安装。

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

250

## 供电 {#powering}

- 直流输入数量 3（PoE-in、DC 插孔、2 针接线端子）
- PoE-in 输入电压 42-57 V 802.3af/at
- DC 插孔输入电压 24-57 V
- 2 针接线端子输入电压 24-57 V
- 电源适配器标称电压 48 V
- 电源适配器标称电流 1.2 A
- 最大功耗（不含附件）7 W
- 最大功耗 17 W
- -48V 电源与 PoE-in 及 +24V（或任何其他负极接地 PSU）不兼容！强烈
建议使用随附电源

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将以太网线从设备连接到 POE 适配器的 POE 端口。
- 将以太网线从 LAN 连接到 POE 适配器的 LAN 端口，请注意数据与电力流向的箭头。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 配置 {#configuration}

RouterOS 的完整文档位于：https://mt.lv/help。可使用 WebFig 在网页浏览器中配置设备，或使用“WinBox”配置工具 https://mt.lv/winbox。**提供多种配置方式以确保可访问性。**
**要开始设置，请在网页浏览器中打开 http://192.168.88.1。如果该 IP 地址不可用，请使用 WinBox 并选择“Neighbors”选项卡查找设备。请使用 MAC 地址继续连接。用户名为“admin”，没有密码（或者对于某些型号，请查看贴纸上的用户密码和无线密码）。
设备配备一个 RJ45 串口，默认设置为 115200 bit/s、8 个数据位、1 个停止位、无奇偶校验。出于恢复目的，可以从网络重新安装设备，请参阅 Reset 按钮。

Marvell Prestera 交换芯片功能用户手册

## 扩展槽和端口 {#extension-slots-and-ports}

| **Product Code** | CRS305‑1G‑4S+OUT (FiberBox Plus) |
| --- | --- |
| **CPU** | 98DX226S, 800 MHz |
| **CPU Architecture** | ARM 32bit |
| **CPU Core Count** | 2 |
| **Switch Chip Model** | 98DX226S |
| **RAM** | 256 MB |
| **Storage** | 16 MB Flash |
| **1G Ethernet (RJ45)** | 1 |
| **10G SFP+ Ports** | 4 |
| **Serial Console (RJ45)** | 1 |
| **Operating System** | RouterOS v7 (license level 5) / SwOS (Dual boot) |
| **Operating Temperature** | ‑40 °C to +70 °C |
| **Case Dimensions** | 330 × 200 × 70 mm |
| **Ingress Protection** | IP66 |

## Reset 按钮 {#reset-button}

要使用复位按钮，先按住该按钮，然后接通设备电源，期间保持按住。

- 当绿色 LED 开始闪烁时松开按钮，以重置 RouterOS 配置。若要不加载备份引导程序，可在设备已通电后再开始按住按钮。
- 在 LED 不再闪烁后（约 20 秒）松开按钮，使设备查找 Netinstall 服务器（通过网络重新安装 RouterOS 时需要）。也可在设备出现在 Netinstall 工具的设备列表中时松开按钮。
无论使用上述哪种方式，如果在设备通电前按下按钮，系统将加载备份 RouterBOOT 引导程序。适用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

![FiberBox Plus accessories: 48 V 0.95 A power adapter, K-41 and K-72 fastening sets, Gigabit PoE injector and hose clamp](/img/24bdf7855d251582.webp)

请访问帮助页面，了解 MikroTik SFP 模块兼容性与配置表：MikroTik wired interface compatibility

## 操作系统支持 {#operating-system-support}

设备支持与 SwOS 2.9 及更高版本、RouterOS 7 或更高版本的双启动。出厂预装的 RouterOS 具体版本在 RouterOS 菜单的 `/system resource` 下显示。其他操作系统未经测试，不受官方支持。
