---
title: "L009UiGS-2HaxD-IN"
slug: /l009uigs-2haxd-in
source: https://manual.mikrotik.com/hardware/l009uigs-2haxd-in
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T17:01:47.855Z"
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

最大负载下的功耗可达 47 W。设备可通过电源插孔或第一个以太网端口供电：

- 直接输入电源插孔（外径 5.5 mm、内径 2 mm，母头，正极插针）接受 24-56 V DC。
- 第一个以太网端口支持 Power over Ethernet 802.3af/at。
- 侧面的 2 针接线端子接受 24-56 V DC。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 POE 适配器的 POE 端口。
- 将以太网线从 LAN 连接到 POE 适配器的 LAN 端口。按照箭头指示的数据和电源流向进行连接。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 配置 {#configuration}

登录后，在 QuickSet 菜单中单击“Check for updates”按钮。将 RouterOS 更新到最新版本可获得最佳性能和稳定性。

对于无线型号，请确保已选择设备使用所在的国家/地区，以符合当地法规。

RouterOS 除本文档所述内容外还包含许多配置选项。有关概览，请参阅 [RouterOS 文档](https://mt.lv/help)。如果没有可用的 IP 连接，请使用 **WinBox** 工具 (https://mt.lv/winbox) 从 LAN 侧连接到设备的 MAC 地址。默认情况下，来自 Internet 端口的所有访问均被阻止。

如需恢复，请从网络启动设备，详情请参阅 [Buttons and jumpers](./hardware/l009uigs-2haxd-in/#buttons-and-jumpers)。

## 安装 {#mounting}

该设备设计用于室内，可安装在墙上，也可放置在桌面上。

![L009UiGS-2HaxD-IN router with two external antennas, red case and Ethernet ports on the front](/img/6c6197919537348e.webp)

- 找到设备两侧预留的安装孔，如图所示；
- 使用随附的螺丝将设备固定到墙上；
- 根据墙体材质，可使用钻头和随附的膨胀螺栓。
该设备不具备防水保护。请将其安装在干燥、通风的环境中。
使用 Cat6 网线。
*本设备的安装和配置应由具备资质的人员完成。*

## Rackmount

如需采用机架安装方式，可单独购买额外的支架：

### RB5009/L009 rackmount kit K-79

![RB5009 and L009 rackmount kit K-79, two views](/img/d12c6eeeff2b274e.webp)

## 扩展槽和端口 {#extension-slots-and-ports}

- 8 个独立的 10/100/1000 千兆以太网端口，支持自动交叉/直通线缆修正（Auto MDI/X），因此可以使用直通线或交叉线连接其他网络设备。
- 1 个 SFP 端口，支持 2.5G。
- 1 个 USB 3.0 type A 端口。
- 1 个 RJ45 串行控制台端口。

## 按钮和跳线 {#buttons-and-jumpers}

`reset` 按钮有三种功能：

- 在启动期间按住此按钮，直到绿色 LED 指示灯开始闪烁，然后松开按钮以重置 RouterOS 配置。
- 继续按住复位按钮，直到 LED 变为常亮，然后松开以启用 CAP 模式。设备随后将开始搜索 CAPsMAN 服务器。
- 如需使用 [Netinstall](./docs/tags/netinstall/) 工具重新安装 RouterOS，请将设备进入 BOOTP 模式。提供两种 booter 选项：**Regular Booter** 和 **Backup Booter**。建议验证这两个选项，以防其中一个无法工作。
  - **Regular Booter:** 要进入 etherboot 模式，请在设备通电并等待 1–2 秒后按下 **Reset** 按钮。
  - **Backup Booter:** 关闭设备电源。按住 **Reset** 按钮，然后给设备通电。等待 **LED** 序列（闪烁 → 常亮 → 熄灭），然后松开按钮。设备将启动进入 **BOOTP** 模式，准备好使用 **Netinstall** 重新安装 RouterOS。具体取决于型号，这可能会通过 **USR, USER, System** 或 **ACT** LED 指示，或通过 SFP 端口 LED 指示。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

## LED

- Reset 按钮后面的隐藏绿色 LED 是 USER LED
- 蓝色 LED 1 是 DC1 电源 LED
- 蓝色 LED 2 是 DC2 电源 LED
- 绿色 SFP LED 是 SFP 端口链路和活动 LED
- 以太网 RJ45 绿色 LED 是以太网端口 1Gbps 链路和活动 LED
- 以太网 RJ45 端口 1 橙色 LED 是 PoE-in 状态 LED
- 以太网 RJ45 端口 2-8 橙色 LED 仅表示 100Mbps

## 配件 {#accessories}

包装中包含设备随附的以下配件：

- ADAPT1_EU/US 开关电源，24 V，1.5 A，36 W。
- SET1_ K-55 紧固套件
- PAD1_ 4 片衬垫 D=7；H=1.5 mm，单面 3M988T 胶粘剂
支持的 SFP 模块请参阅 [MikroTik 有线接口兼容性](./docs/wired-connections/mikrotik-wired-interface-compatibility/) 表。

## 规格 {#specifications}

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

有关本产品的详细信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/l009uigs_2haxd_in

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。
