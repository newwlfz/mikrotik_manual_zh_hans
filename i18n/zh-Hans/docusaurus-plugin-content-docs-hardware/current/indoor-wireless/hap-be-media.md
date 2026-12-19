---
title: "hAP be³ Media"
slug: /hap-be-media
source: https://manual.mikrotik.com/hardware/hap-be-media
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T16:05:19.696Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "hAP be³ Media"
---

本指南可下载为 <a href="/assets/files/hap-be-media-6d555745f34c10733e4db2ef087edf24.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![hAP be³ Media](/img/8d968a1e825ffb76.webp)

## [hAP be³ Media](https://mikrotik.com/product/hap_be3_media) (MA53UG+HbeH)

hAP be³ Media 是一款集 Wi-Fi 7 路由器、接入点和媒体中心于一体的设备。它配备三频 2x2 MIMO 射频模块（2.4、5 和 6 GHz）、五个 2.5 Gigabit 以太网端口、四核 ARM CPU、2 GB RAM 和 512 MB NAND 存储、支持 Thread 的 Bluetooth 5.4 射频模块、三个 USB 端口以及一个 microSD 卡槽。完整规格和产品手册请参阅 [hAP be³ Media 产品页面](https://mikrotik.com/product/hap_be3_media)。

### 支持 6 GHz 频段的 Wi-Fi 7 {#wi-fi-7-with-a-6-ghz-band}

三个射频模块运行 802.11be 标准，并在 AP 模式下支持多链路操作（MLO）。6 GHz 射频模块拥有最宽的干净频谱，从而将 2.4 和 5 GHz 频段留给传统客户端以及距离接入点最远的设备。天线增益在 2.4 GHz 下为 4 dBi，在 5 GHz 下为 7.5 dBi，在 6 GHz 下为 8 dBi。

### 存储和 USB {#storage-and-usb}

设备配备三个 USB 端口（一个 USB-C 和两个 USB type-A）和一个 microSD 卡槽，可提供本地存储空间，用于存放备份和媒体文件，或运行需要持久化数据的 Container 工作负载。512 MB 的 NAND 用于存放 RouterOS 及其软件包。

### Container 和 Thread {#containers-and-thread}

四核 ARM64 CPU 和 2 GB 内存足以支撑 Container 运行，WinBox 中还包含一个设置页面，用于启用所选 Container 应用。内置的 Thread 无线模块支持 Matter 及其他智能家居自动化，同时将数据保留在本地。

## 供电 {#powering}

- DC 输入数量：2（DC 插孔，PoE-IN）。
- PoE-in 输入电压：24-57 V。
- DC 插孔输入电压：24-57 V。
- 电源适配器标称电压 24 V。
- 电源适配器标称电流 1.5 A。
- 最大功耗（不含附件）20 W。
- 最大功耗 29 W。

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

## 配置 {#configuration}

The device comes preconfigured as a router. The WAN port (Ethernet1) is protected by a firewall and runs a DHCP client, while all other Ethernet ports and the wireless interface are part of the LAN bridge.

To set up the device, connect the ISP cable to Ethernet1 and plug the unit into a power source. Access the device through any Ethernet port except Ethernet1, or join the default Wi-Fi network named "MikroTik-...". The Wi-Fi password is printed on the sticker on the device.

You can connect with the mobile app, WebFig in a web browser or the **WinBox** tool from https://mt.lv/winbox. Configure the device with the default IP address `192.168.88.1`. If that address is unreachable, open **WinBox**, select the "**Neighbors**" tab and find the device.

For a step-by-step guide to the default configuration and setting up your own Wi-Fi network, see [First steps with the hAP be³ Media](./docs/wireless/wifi/first-steps-hap-be3-media/).

For recovery, the firmware can be reinstalled over the network using the Reset button.

## Extension slots and ports

- 5 2.5 Gigabit Ethernet ports, supporting automatic cross/straight cable correction (Auto MDI/X), so you can use either straight or cross-over cables for connecting to other network devices.
- Three USB ports: one USB-C and two USB type-A.
- One microSD card slot.

## Buttons and jumpers

The reset button has three functions:

- Hold this button during boot time until the green LED light starts flashing, release the button to reset RouterOS configuration.
- Keep holding the reset button until the LED turns solid, then release it to enable CAP mode. The device will then start searching for a CAPsMAN server.
- To reinstall RouterOS using the [Netinstall](./docs/getting-started/installation-and-upgrade/netinstall/) utility, enter the device into BOOTP mode. Two booter options are available: the **Regular Booter** and the **Backup Booter**. It is recommended to verify both options in case one does not work.
  - **Regular Booter:** To enter etherboot mode, press the **Reset** button after powering on the device and waiting 1–2 seconds.
  - **Backup Booter:** Power off the device. Press and hold the **Reset** button, then power on the device. Wait for the **LED** sequence (blinking → steady → off), then release the button. The device will boot into **BOOTP** mode, ready for RouterOS reinstallation with **Netinstall**. Depending on the model, this may be indicated by the **USR, USER, System**, or **ACT** LED, or by the SFP port LED.

Regardless of the above option used, the system will load the backup RouterBOOT loader if the button is pressed before power is applied to the device. Useful for RouterBOOT debugging and recovery.

## Specifications

| Parameter | Value |
| --- | --- |
| Product code | MA53UG+HbeH |
| Architecture | ARM 64bit |
| CPU | IPQ-5322 |
| CPU core count | 4 |
| CPU threads count | 4 |
| CPU nominal frequency | Up to 1.5 GHz (auto) |
| Switch chip model | QCA8386 |
| RAM | 2 GB |
| Storage | 512 MB NAND |
| 2.5G Ethernet | 5 |
| USB ports | 3 × USB 3.0 Type-A (max 1.5 A) |
| Wireless 2.4 GHz | 688 Mbit/s, 2 chains, 802.11b/g/n/ax/be, 4 dBi, IPQ-5322, Wi-Fi 7 |
| Wireless 5 GHz | 2882 Mbit/s, 2 chains, 802.11a/n/ac/ax/be, 7.5 dBi, QCM-8083, Wi-Fi 7 |
| Wireless 6 GHz | 5764 Mbit/s, 2 chains, 802.11ax/be, 8 dBi, QXM-8086, Wi-Fi 7 |
| Wi-Fi speed | BE9300 |
| Bluetooth | 5.4 |
| Operating system | RouterOS, license 6 |
| Operating temperature | -30 °C to +50 °C |
| Cooling type | Passive |
| DC inputs | 2 (DC jack, PoE-in) |
| DC jack input voltage | 24–57 V |
| PoE in | 802.3af/at |
| PoE in voltage | 24–57 V |
| Max power consumption | 29 W |
| Max power consumption without attachments | 20 W |
| Certification | CE, FCC, IC, EAC, RoHS |
| IP rating | IP20 |
| CPU temperature monitor | Yes |

For more information about this product, specifications and pictures please visit our web page: https://mikrotik.com/product/hap_be3_media

## Operating system support

The device supports RouterOS v7 and above. The specific factory-installed version is listed in **`/system resource`**. Other operating systems have not been tested.

## Safety notice

To avoid pollution of the environment, please separate the device from household waste and dispose of it in a safe manner, such as in designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.
