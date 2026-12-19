---
title: "hAP be lite"
slug: /hap-be-lite
source: https://manual.mikrotik.com/hardware/hap-be-lite
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T16:05:19.696Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/hap-be-lite-99f79a16fe62072a6970b13f547badec.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![hAP be lite](/img/3da852f0ffb505c8.jpg)

## [hAP be lite](https://mikrotik.com/product/hap_be_lite) (A42G-HbeP)

hAP be lite 是一款通过 USB-C 供电的紧凑型 Wi-Fi 7 路由器和接入点。它配备双频 802.11be 射频（2.4 GHz 双链路、5 GHz 三链路）、Wi-Fi 7 Multi-Link Operation、三个千兆以太网端口、一个 2.5 千兆以太网端口、950 MHz 双核 ARM CPU 和 512 MB RAM。完整规格和宣传手册请参阅 [hAP be lite 产品页面](https://mikrotik.com/product/hap_be_lite)。

### 拥挤空域中的 Wi-Fi 7 {#wi-fi-7-in-crowded-airspace}

双频射频运行 802.11be 并支持 MLO，可提供 BE3600 级别的吞吐量。三链路 5 GHz 射频在大多数现代客户端工作的频段上增加了无线容量，2.5 千兆以太网端口则适合高速上行链路、NAS 或工作站。供电来自 5 V USB-C 电源，设备功耗最高为 12 W。

### RouterOS and CAPsMAN

RouterOS 在该硬件上提供 VLAN、VPN、流量整形、防火墙规则和脚本功能，CAPsMAN 可通过一个接口管理多个 MikroTik 接入点。

## 供电 {#powering}

- DC 输入数量：1（USB-C）。
- USB C 输入电压：5 V。
- 最大功耗：12 W。

## 快速入门 {#quickstart}

- 确保您的互联网服务提供商（ISP）允许硬件变更并自动分配 IP 地址；
- 将 ISP 线缆连接到 Ethernet1 端口；
- 将设备连接到电源；
- 通过除 Ethernet1 以外的任意端口或无线网络“MikroTik-...”连接到设备（务必查看标签上的无线密码）；
- 使用移动应用程序建立连接。或者，在网页浏览器中使用 WebFig，或使用 https://mt.lv/winbox 上的“WinBox”配置工具。**提供多种配置方式以确保可访问性；**
- 使用默认 IP 地址 192.168.88.1 在所选的工具中开始配置。如果该 IP 地址不可用，请使用 WinBox 并选择“Neighbors”选项卡查找设备；
- 继续使用 MAC 地址进行连接。用户名为“admin”，无密码（或对于某些型号，请查看标签上的用户密码和无线密码）；
- 选择“Check for updates”按钮，将 RouterOS 更新到最新版本；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 在“QuickSet”菜单中设置以下内容：选择您的国家，以应用国家法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## 配置 {#configuration}

设备已预配置为路由器。WAN 端口（Ethernet1）受防火墙保护并运行 DHCP Client，其余所有以太网端口和无线接口都属于 LAN 网桥。

要设置设备，请将 ISP 线缆连接到 Ethernet1，并将设备接通电源。通过除 Ethernet1 以外的任意以太网端口访问设备，或加入名为“MikroTik-...”的默认 Wi-Fi 网络。Wi-Fi 密码印在设备上的贴纸中。

可以使用移动应用、Web 浏览器中的 WebFig 或来自 https://mt.lv/winbox 的 **WinBox** 工具进行连接。使用默认 IP 地址 `192.168.88.1` 配置设备。如果该地址无法访问，请打开 **WinBox**，选择“**Neighbors**”选项卡并查找设备。

如需恢复，可使用 Reset 按钮通过网络重新安装固件。

## 扩展槽和端口 {#extension-slots-and-ports}

- 3 individual 10/100/1000 Gigabit Ethernet ports, supporting automatic cross/straight cable correction (Auto MDI/X), so you can use either straight or cross-over cables for connecting to other network devices.
- One 2.5 Gigabit Ethernet port.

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
| Product code | A42G-HbeP |
| Architecture | ARM 32bit |
| CPU | AN7563PT |
| CPU core count | 2 |
| CPU threads count | 2 |
| CPU nominal frequency | 950 MHz |
| Switch chip model | AN7563PT |
| RAM | 512 MB |
| Storage | 128 MB NAND |
| 2.5G Ethernet | 1 |
| Ethernet | 3 |
| Wireless 2.4 GHz | 688 Mbit/s, 2 chains, 802.11b/g/n/ax/be, 4.4 dBi, MT7991, Wi-Fi 7 |
| Wireless 5 GHz | 2882 Mbit/s, 3 chains, 802.11a/n/ac/ax/be, 7 dBi, MT7991, Wi-Fi 7 |
| Wi-Fi speed | BE3600 |
| Operating system | RouterOS, license 4 |
| Operating temperature | -40 °C to +50 °C |
| Cooling type | Passive |
| DC inputs | 1 (USB-C) |
| DC jack input voltage | 5 V |
| Max power consumption | 12 W |
| Certification | CE, FCC, IC, EAC, RoHS |
| IP rating | IP20 |
| CPU temperature monitor | Yes |

For more information about this product, specifications and pictures please visit our web page: https://mikrotik.com/product/hap_be_lite

## Operating system support

The device supports RouterOS v7 and above. The specific factory-installed version is listed in **`/system resource`**. Other operating systems have not been tested.

## Safety notice

To avoid pollution of the environment, please separate the device from household waste and dispose of it in a safe manner, such as in designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.
