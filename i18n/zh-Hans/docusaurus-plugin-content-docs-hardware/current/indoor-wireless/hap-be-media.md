---
title: "hAP be³ Media"
slug: /hap-be-media
source: https://manual.mikrotik.com/hardware/hap-be-media
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T16:33:41.165Z"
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

设备已预配置为路由器。WAN 端口（Ethernet1）受防火墙保护并运行 DHCP Client，其余所有以太网端口和无线接口都属于 LAN 网桥。

要设置设备，请将 ISP 线缆连接到 Ethernet1，并将设备接通电源。通过除 Ethernet1 以外的任意以太网端口访问设备，或加入名为“MikroTik-...”的默认 Wi-Fi 网络。Wi-Fi 密码印在设备上的贴纸中。

可以使用移动应用、Web 浏览器中的 WebFig 或来自 https://mt.lv/winbox 的 **WinBox** 工具进行连接。使用默认 IP 地址 `192.168.88.1` 配置设备。如果该地址无法访问，请打开 **WinBox**，选择“**Neighbors**”选项卡并查找设备。

有关默认配置和设置自己的 Wi-Fi 网络的分步指南，请参阅 [hAP be³ Media 入门](./docs/wireless/wifi/first-steps-hap-be3-media/)。

如需恢复，可使用 Reset 按钮通过网络重新安装固件。

## 扩展槽和端口 {#extension-slots-and-ports}

- 5 个 2.5 Gigabit 以太网端口，支持自动交叉/直通线缆纠正（Auto MDI/X），因此可使用直通线或交叉线连接其他网络设备。
- 三个 USB 端口：一个 USB-C 和两个 USB type-A。
- 一个 microSD 卡槽。

## 按钮和跳线 {#buttons-and-jumpers}

`reset` 按钮有三种功能：

- 在启动期间按住此按钮，直到绿色 LED 指示灯开始闪烁，然后松开按钮以重置 RouterOS 配置。
- 继续按住复位按钮，直到 LED 变为常亮，然后松开以启用 CAP 模式。设备随后将开始搜索 CAPsMAN 服务器。
- 如需使用 [Netinstall](./docs/getting-started/installation-and-upgrade/netinstall/) 工具重新安装 RouterOS，请将设备进入 BOOTP 模式。提供两种 booter 选项：**Regular Booter** 和 **Backup Booter**。建议验证这两个选项，以防其中一个无法工作。
  - **Regular Booter:** 要进入 etherboot 模式，请在设备通电并等待 1–2 秒后按下 **Reset** 按钮。
  - **Backup Booter:** 关闭设备电源。按住 **Reset** 按钮，然后给设备通电。等待 **LED** 序列（闪烁 → 常亮 → 熄灭），然后松开按钮。设备将启动进入 **BOOTP** 模式，准备好使用 **Netinstall** 重新安装 RouterOS。具体取决于型号，这可能会通过 **USR, USER, System** 或 **ACT** LED 指示，或通过 SFP 端口 LED 指示。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

## 规格 {#specifications}

| 参数 | 值 |
| --- | --- |
| 产品代码 | MA53UG+HbeH |
| 架构 | ARM 64bit |
| CPU | IPQ-5322 |
| CPU 核心数 | 4 |
| CPU 线程数 | 4 |
| CPU 标称频率 | 最高 1.5 GHz（自动） |
| 交换芯片型号 | QCA8386 |
| 内存 | 2 GB |
| 存储 | 512 MB NAND |
| 2.5G 以太网 | 5 |
| USB 端口 | 3 × USB 3.0 Type-A（最大 1.5 A） |
| 无线 2.4 GHz | 688 Mbit/s，2 条空间流，802.11b/g/n/ax/be，4 dBi，IPQ-5322，Wi-Fi 7 |
| 无线 5 GHz | 2882 Mbit/s，2 条空间流，802.11a/n/ac/ax/be，7.5 dBi，QCM-8083，Wi-Fi 7 |
| 无线 6 GHz | 5764 Mbit/s，2 条空间流，802.11ax/be，8 dBi，QXM-8086，Wi-Fi 7 |
| Wi-Fi 速率 | BE9300 |
| 蓝牙 | 5.4 |
| 操作系统 | RouterOS，许可证 6 |
| 工作温度 | -30 °C 至 +50 °C |
| 散热类型 | 被动 |
| DC 输入 | 2（DC 插孔、PoE-in） |
| DC 插孔输入电压 | 24–57 V |
| PoE 输入 | 802.3af/at |
| PoE 输入电压 | 24–57 V |
| 最大功耗 | 29 W |
| 不含附件时的最大功耗 | 20 W |
| 认证 | CE，FCC，IC，EAC，RoHS |
| IP 等级 | IP20 |
| CPU 温度监控 | 支持 |

有关该产品的更多信息、规格和图片，请访问网页：https://mikrotik.com/product/hap_be3_media

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本列于 **`/system resource`** 中。其他操作系统尚未经过测试。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。
