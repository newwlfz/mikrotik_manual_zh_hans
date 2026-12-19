---
title: "CCR2116-12G-4S+"
slug: /ccr2116-12g-4s-plus
source: https://manual.mikrotik.com/hardware/ccr2116-12g-4s-plus
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T15:06:23.892Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/ccr2116-12g-4s-plus-9337c4bd7a3dbde6f2a1f6c9281191c0.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![CCR2116-12G-4S+](/img/fd56a24a2221eb27.jpg)

## [CCR2116-12G-4S+](https://mikrotik.com/product/ccr2116_12g_4splus)

凭借这款基于 16 核 ARM CPU 的强大 CCR，在 10G 环境中无需再顾虑 CPU 限制。性能是上一代 36 核 CCR 的两倍，BGP 性能提升 6 倍。配备 M.2 PCIe 插槽。完整规格和手册请参阅 [CCR2116-12G-4S+ 产品页面](https://mikrotik.com/product/ccr2116_12g_4splus)。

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

:::danger[打开机箱前请断开电源]
在打开机箱或安装/更换任何内部组件（例如 M.2 SSD）之前，请完全关闭系统电源，并从交流电源上拔下电源线。拔下后，至少等待 10 秒，使主板上残留的电力完全消散。
:::

## 规格 {#specifications}

| 参数 | 值 |
| --- | --- |
| 产品代码 | CCR2116-12G-4S+ |
| 架构 | ARM 64bit |
| CPU | AL73400 |
| CPU 核心数 | 16 |
| CPU 标称频率 | 2000 MHz |
| CPU 线程数 | 16 |
| 交换芯片型号 | 98DX3255 |
| 尺寸 | 443 x 199 x 44 mm |
| RouterOS 授权级别 | 6 |
| 操作系统 | RouterOS v7 |
| RAM 容量 | 16 GB |
| 存储容量 | 128 MB |
| 存储类型 | NAND |
| MTBF | 25C 下约 200'000 小时 |
| 测试环境温度 | -20°C 至 60°C |
| **供电** | |
| AC 输入数量 | 2 |
| AC 输入范围 | 100-240 |
| PSU 插槽数量 | 2 |
| 频率 (Hz) | 47-63 |
| 最大功耗 | 83 W |
| 无附加组件时的最大功耗 | 60 W |
| 散热类型 | 4 个风扇 |
| **以太网** | |
| 10/100/1000 以太网端口 | 13 |
| **光纤** | |
| SFP+ 端口 | 4 |
| **外设** | |
| 串口控制台端口 | RJ45 |
| M.2 插槽数量 | 1 |
| **其他** | |
| CPU 温度监控 | 是 |
| PCB 温度监控 | 是 |
| 电压监控 | 是 |
| Mode 按钮 | 是 |
| **认证与合规** | |
| 认证 | CE, EAC, ROHS |

## 快速入门 {#quickstart}

- 将 PC 连接到标有 **ETH/BOOT** 的端口或第一个以太网端口；
- 将设备连接到电源；
- 将网卡的 IP 设置配置为 `192.168.88.2/24`；
- 配置应通过网页浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 完成。**提供多种配置方式以确保可访问性；**
- 在网页浏览器中打开 `192.168.88.1` 开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡查找设备，然后使用 MAC 地址进行连接。用户名为“**admin**”，没有密码（对于某些型号，请在贴纸上查看用户名和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，即可确保获得最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 供电 {#powering}

设备支持由两个冗余电源供电，每个电源均接受 100-240 V AC 电源输入。可以只使用其中一个，也可以同时使用两个。功耗最高为 60 W。

## 扩展槽和端口 {#extension-slots-and-ports}

- 13x 10/100/1000 以太网端口。
- 4x 10G SFP+ 端口。
- 一个 M.2 插槽，类型为 PCIe x4。
- RJ45 控制台端口。
CCR2116-12G-4S+ 通过 PCIe Gen 3.0 x4 连接至 M.2 插槽。
推荐使用 NVMe M.2 2280mm M key SSD 磁盘，容量不受限制。

## 安装 {#mounting}

该设备设计用于室内，可使用随附的机架安装件安装在机架式机柜中，也可放置在桌面上。如果指定用途为机架式机柜，请使用十字螺丝刀将机架耳安装到设备两侧：

![Rackmount ear attached to the side of the device with four screws](/img/27bf22aa32ecbced.webp)

- 如图所示，将机架挂耳安装到设备两侧，拧紧四颗螺钉将其固定到位。
- 将设备放入机架式机箱并对准孔位，使设备顺利安装到位。
- 拧紧螺钉将其固定到位。
*该设备无防水保护。请将其安装在干燥且通风的环境中。* *请使用屏蔽 Cat5/6 网线。* *本设备的安装和配置应由具备资质的人员完成。*

## 配置 {#configuration}

RouterOS 的完整文档位于：https://mt.lv/help。您可以使用网页浏览器中的 **WebFig** 或“**WinBox**”配置工具 https://mt.lv/winbox 配置设备。**提供多种配置方式以确保可访问性。**
要开始设置，请在网页浏览器中打开 `192.168.88.1` 以开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡以查找设备。然后使用 MAC 地址进行连接。用户名为“**admin**”，没有密码（或者，对于某些型号，请查看贴纸上的用户密码和无线密码）。
设备配备 RS-232 串行端口，默认设置为 115200 bit/s、8 个数据位、1 个停止位、无奇偶校验。出于恢复目的，可以从网络重新安装设备，请参阅[Reset 按钮](./hardware/ccr2116-12g-4s-plus/#buttons-and-jumpers)。

## 按钮和跳线 {#buttons-and-jumpers}

**Reset 按钮**：

- 在启动过程中按住此按钮，直到 USER LED 指示灯开始闪烁，然后松开按钮以重置 RouterOS 配置。
- 按住 Reset 按钮并为设备上电（等待 “USER” LED 闪烁后变为稳定 “On”，当 “USER” LED 变为 “Off” 时松开 Reset 按钮）——设备将以 BOOTP 模式启动，使用 [Netinstall](./docs/getting-started/installation-and-upgrade/netinstall/) 重新安装 RouterOS。**MGMT/BOOT 以太网端口用于 Netinstall 过程。** 有关使用 Netinstall 恢复实用工具的详细信息，请参阅 RouterOS 文档。

无论使用上述哪种方式，如果在设备通电前按下按钮，系统将加载备份 RouterBOOT 加载程序。若只需加载备份 RouterBOOT 而不重置，请在 LED 开始闪烁前松开按钮。该功能适用于 RouterBOOT 调试和恢复。

Mode 按钮默认不起作用，但可在菜单 /system routerboard mode-button 中将其指定为任意脚本。

## LEDs

该设备有四个 LED 指示灯。PWR1/2 指示当前使用的电源。FAULT 指示冷却风扇存在故障。USER 可在软件中配置。

## 配件 {#accessories}

- PLUG1、PLUG2_EU/US 电源线，D03+QT3 H05VV-F 3x0.75mm2 1.83m RoHS
- CASE3、CASE4_ 白色 1U 机架安装支架
- SET1_Fastening set K-57r1v1

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。
