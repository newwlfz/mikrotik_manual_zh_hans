---
title: "L009UiGS-2HaxD-IN"
slug: /l009uigs-2haxd-in
source: https://manual.mikrotik.com/hardware/l009uigs-2haxd-in
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T16:33:41.165Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/l009uigs-2haxd-in-a04e8f2961f6f827cbafcc86089cbd66.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![L009UiGS-2HaxD-IN](/img/30c72d3372d79f11.jpg)

## [L009UiGS-2HaxD-IN](https://mikrotik.com/product/l009uigs_2haxd_in) (L009UiGS-2HaxD-IN)

L009 不仅仅是一台路由器。该产品线比 RB2011 快至 4 倍，配备支持 Container 的现代 ARM CPU、可在单个 1U 空间内安装最多四台路由器的创新外壳，以及更大的 RAM、PoE 和 2.5G SFP 支持。此版本配备 2.4 GHz ax 双链无线。完整规格和手册请参阅 [L009UiGS-2HaxD-IN 产品页面](https://mikrotik.com/product/l009uigs_2haxd_in)。

## 安全警告 {#safety-warnings}

- 在处理任何设备之前，应了解电路相关的危险，并熟悉防止事故的标准操作规范。
- 本产品的最终废弃处理应遵循所有国家法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本设备设计用于机架安装。开始安装前，请仔细阅读安装说明。使用错误的硬件或未遵循正确的操作步骤，可能导致人员处于危险境地并损坏系统。
- 本产品设计用于室内安装。请使本产品远离水、火、潮气或高温环境。
- 仅使用制造商认可的电源和附件，这些可在本产品的原包装中找到。
- 插座应安装在设备附近，并应便于插拔。
- 将系统连接到电源之前，请阅读安装说明。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的做法是将电源插头从插座上拔下。
- 客户有责任遵守当地国家法规，包括在合法频段内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 设备必须由专业人员安装。

## 快速入门 {#quickstart}

- 确保互联网服务提供商 (ISP) 允许硬件变更并自动分配 IP 地址；
- 将 ISP 网线连接到 Ethernet1 端口；
- 将设备连接到电源；
- 通过任意端口（Ethernet1 除外）或无线网络“MikroTik-...”连接到设备（务必查看贴纸上的无线密码）；
- 使用移动应用程序建立连接。或者，在网页浏览器中使用 WebFig，或使用位于 https://mt.lv/winbox 的“WinBox”配置工具。**提供多种配置方法以确保可访问性；**
- 使用默认 IP 地址 192.168.88.1 在所选工具中开始配置。如果该 IP 地址不可用，请使用 WinBox 并选择“Neighbors”标签页查找设备；
- 继续使用 MAC 地址进行连接。用户名为“admin”，没有密码（或者，对于某些型号，请查看贴纸上的用户密码和无线密码）；
- 选择“Check for updates”按钮，将 RouterOS 更新到最新版本；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 在“QuickSet”菜单中设置以下内容：选择您所在的国家/地区，以应用国家/地区法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## 供电 {#powering}

The power consumption under maximum load can reach 47 W. The device accepts power from the power jack or from the first Ethernet port:

- Direct-input power jack (5.5 mm outside and 2 mm inside, female, pin positive plug) accepts 24-56 V DC.
- The First Ethernet port accepts Power over Ethernet 802.3af/at.
- The 2-pin terminal on the side accepts 24-56 V DC.

### Connecting to a PoE Adapter

- Connect the Ethernet cable from the device to the POE port of the POE adapter.
- Connect an Ethernet cable from your LAN to the LAN port of the POE adapter. Match the arrows for data and power flow.
- Connect the power cord to the adapter, and then plug the power cord into a power outlet.

## Configuration

Once logged in, select the "Check for updates" button in the QuickSet menu. Updating RouterOS to the latest version gives the best performance and stability.

For wireless models, make sure you have selected the country where the device will be used, to conform to local regulations.

RouterOS includes many configuration options in addition to what is described in this document. See the [RouterOS documentation](https://mt.lv/help) for an overview. If an IP connection is not available, use the **WinBox** tool (https://mt.lv/winbox) to connect to the MAC address of the device from the LAN side. All access from the Internet port is blocked by default.

For recovery, boot the device from the network, see [Buttons and jumpers](./hardware/l009uigs-2haxd-in/#buttons-and-jumpers).

## Mounting

The device is designed to use indoors and it can be mounted on the wall, or it can be placed on the desktop.

![L009UiGS-2HaxD-IN router with two external antennas, red case and Ethernet ports on the front](/img/6c6197919537348e.webp)

- Find the designed mounting holes on both sides of the device, as shown in the picture;
- Use provided screws to secure the device to the wall;
- Based on the wall material you can use a drill bit and provided dowels.
The device has no protection from water contamination. Install it in a dry and ventilated environment.
Use Cat6 cable.
*The mounting and configuration of this device should be done by a qualified person.*

## Rackmount

If desired placement is rackmount, additional brackets can be purchased separately:

### RB5009/L009 rackmount kit K-79

![RB5009 and L009 rackmount kit K-79, two views](/img/d12c6eeeff2b274e.webp)

## Extension slots and ports

- 8 individual 10/100/1000 Gigabit Ethernet ports, supporting automatic cross/straight cable correction (Auto MDI/X), so you can use either straight or cross-over cables for connecting to other network devices.
- One SFP port, 2.5G supported.
- One USB 3.0 type A port.
- One RJ45 serial console port.

## Buttons and jumpers

The reset button has three functions:

- Hold this button during boot time until the green LED light starts flashing, release the button to reset RouterOS configuration.
- Keep holding the reset button until the LED turns solid, then release it to enable CAP mode. The device will then start searching for a CAPsMAN server.
- To reinstall RouterOS using the [Netinstall](./docs/tags/netinstall/) utility, enter the device into BOOTP mode. Two booter options are available: the **Regular Booter** and the **Backup Booter**. It is recommended to verify both options in case one does not work.
  - **Regular Booter:** To enter etherboot mode, press the **Reset** button after powering on the device and waiting 1–2 seconds.
  - **Backup Booter:** Power off the device. Press and hold the **Reset** button, then power on the device. Wait for the **LED** sequence (blinking → steady → off), then release the button. The device will boot into **BOOTP** mode, ready for RouterOS reinstallation with **Netinstall**. Depending on the model, this may be indicated by the **USR, USER, System**, or **ACT** LED, or by the SFP port LED.

Regardless of the above option used, the system will load the backup RouterBOOT loader if the button is pressed before power is applied to the device. Useful for RouterBOOT debugging and recovery.

## LED

- Hidden Green LED behind the Reset button is a USER LED
- Blue LED 1 is the DC1 Power LED
- Blue LED 2 is the DC2 Power LED
- Green SFP LED is an SFP port link and activity LED
- Ethernet RJ45 Green LEDs are Ethernet port link 1Gbps and activity LEDs
- Ethernet RJ45 Port 1 Orange LED is PoE-in status LED
- Ethernet RJ45 Port 2-8 Orange LEDs only - 100Mbps

## Accessories

The package includes the following accessories that come with the device:

- ADAPT1_EU/US switching power supply, 24 V, 1.5 A, 36 W.
- SET1_ K-55 fastening set
- PAD1_ 4 pcs Pad D=7; H=1.5 mm, one side adhesive 3M988T
See the [MikroTik wired interface compatibility](./docs/wired-connections/mikrotik-wired-interface-compatibility/) table for supported SFP modules.

## Specifications

| Parameter | Value |
| --- | --- |
| **Product code** | L009UiGS-2HaxD-IN |
| **Architecture** | ARM 32bit |
| **CPU** | IPQ-5018, 2 cores, 800 MHz |
| **Switch chip model** | 88E6190 |
| **Operating system** | RouterOS, license 5 |
| **RAM** | 512 MB |
| **Storage** | 128 MB NAND |
| **MTBF** | Approximately 200'000 hours at 25 °C |
| **Wi-Fi speed** | AX600 |
| **Wireless 2.4 GHz** | 802.11b/g/n/ax, 2x2, 4 dBi, Wi-Fi 6, 574 Mbit/s |
| **Ethernet** | 8 × 1G |
| **SFP ports** | 1 (2.5G supported) |
| **USB** | 1, USB 3.0 type A |
| **DC inputs** | 2 (DC jack, PoE-IN) |
| **DC jack input voltage** | 24-56 V |
| **PoE in** | 802.3af/at |
| **PoE in voltage** | 24-56 V |
| **PoE-out ports** | Ether8 |
| **PoE-out** | Passive PoE |
| **PoE-out max current** | 1.0 A |
| **Max USB current** | 1.5 A |
| **Max power consumption** | 47 W |
| **Max power consumption without attachments** | 14 W |
| **Cooling type** | Passive |
| **Operating temperature** | -40 °C to +70 °C |
| **IP rating** | IP20 |
| **Mode button** | Yes |
| **Certification** | CE, FCC, IC, EAC, ROHS |

For more information about this product, specifications and pictures please visit our web page: https://mikrotik.com/product/l009uigs_2haxd_in

## Operating system support

The device supports RouterOS v7 and above. The specific factory-installed version is listed in `/system resource`. Other operating systems have not been tested.

## Safety notice

To avoid pollution of the environment, please separate the device from household waste and dispose of it in a safe manner, such as in designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.
