---
title: "CCR2116-12G-4S+"
slug: /ccr2116-12g-4s-plus
source: https://manual.mikrotik.com/hardware/ccr2116-12g-4s-plus
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T14:36:35.545Z"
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

The device is designed to use indoors and it can be mounted in a rackmount enclosure using provided rack mounts, or it can be placed on the desktop. Use a Phillips screwdriver to attach rackmount ears on both sides of the device if designated use is for rackmount enclosure:

![Rackmount ear attached to the side of the device with four screws](/img/27bf22aa32ecbced.webp)

- Attach rack ears to both sides of the device and tighten four screws to secure them in place, as shown in the picture.
- Place the device in a rackmount enclosure and align with the holes so that the device fits conveniently.
- Tighten screws to secure it in place.
*The device has no protection from water contamination. Install it in a dry and ventilated environment.* *Use shielded Cat5/6 cables.* *The mounting and configuration of this device should be done by a qualified person.*

## Configuration

Full documentation for RouterOS is available at: https://mt.lv/help You can configure the device using **WebFig** in a web browser or the "**WinBox**" configuration tool https://mt.lv/winbox. **Multiple configuration methods are available to ensure accessibility.**
To start setup, open `192.168.88.1` in a web browser to start setup. If the IP address is unavailable, use **WinBox** and choose the "**Neighbors**" tab to find the device. Proceed to connect using the MAC address. The username is "**admin**", and there is no password (or, for some models, check user and wireless passwords on the sticker).
The device is equipped with an RS-232 serial port, set by default to 115200 bit/s, 8 data bits, 1 stop bit, no parity. For recovery purposes, it is possible to reinstall the device from the network, see the [Reset button](./hardware/ccr2116-12g-4s-plus/#buttons-and-jumpers).

## Buttons and jumpers

**Reset button**:

- Hold this button during boot time until the USER LED light starts flashing, release the button to reset RouterOS configuration.
- Hold the Reset button and power on your device (wait until the "USER" LED is blinking then stable "On", and when the "USER" LED is "Off" - release the Reset button) - the device is booting in BOOTP mode to reinstall RouterOS using [Netinstall](./docs/getting-started/installation-and-upgrade/netinstall/). **The MGMT/BOOT Ethernet port is used for the Netinstall process.** See RouterOS documentation about using the Netinstall recovery utility.

Regardless of the above option used, the system will load the backup RouterBOOT loader if the button is pressed before power is applied to the device. Release the button before LED begins to flash, to only load backup RouterBOOT without resetting. This is useful for RouterBOOT debugging and recovery.

The Mode button is not functional by default but can be assigned any script in the menu /system routerboard mode-button

## LEDs

The device has four LED lights. PWR1/2 indicates which power supply is being used. FAULT indicates a problem with the cooling fans. USER can be configured in software.

## Accessories

- PLUG1, PLUG2_EU/US power cord, D03+QT3 H05VV-F 3x0.75mm2 1.83m RoHS
- CASE3, CASE4_ 1U rackmount bracket white
- SET1_Fastening set K-57r1v1

## Operating system support

The device supports RouterOS v7 and above. The specific factory-installed version is listed in `/system resource`. Other operating systems have not been tested.

## Safety notice

To avoid pollution of the environment, please separate the device from household waste and dispose of it in a safe manner, such as in designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.
