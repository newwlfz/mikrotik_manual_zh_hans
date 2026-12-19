---
title: "L009UiGS-RM"
slug: /l009uigs-rm
source: https://manual.mikrotik.com/hardware/l009uigs-rm
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T15:06:23.892Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/l009uigs-rm-3b1258237c3b33f182907e8a159863fa.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![L009UiGS-RM](/img/829210e28aa7893b.jpg)

## [L009UiGS-RM](https://mikrotik.com/product/l009uigs_rm)

L009 不仅仅是一台路由器。该产品线比 RB2011 快达 4 倍，采用支持 Container 的现代 ARM CPU、可在单个 1U 空间内安装最多四台路由器的创新机壳，并具有更大的 RAM、PoE 和 2.5G SFP 支持。此版本附带 1U 机架安装配件。完整规格和宣传册请参阅 [L009UiGS-RM 产品页面](https://mikrotik.com/product/l009uigs_rm)。

## 安全警告 {#safety-warnings}

- 在处理任何设备之前，请了解电路相关的危险，并熟悉防止事故的标准操作规范。
- 本产品的最终处置应遵循所有国家法律和法规。
- 设备安装必须符合当地和国家电气规范。
- 本设备设计用于机架安装。安装前请仔细阅读安装说明。使用错误的硬件或未遵循正确的操作步骤可能导致人员危险和设备损坏。
- 本产品设计用于室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商认可的电源和附件，这些可在本产品的原始包装中找到。
- 将系统连接到电源前，请阅读安装说明。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备故障时，请断开电源。最快的方法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家法规，包括在法律允许的频率信道内运行、输出功率、布线要求以及动态频率选择 (DFS) 要求。所有 MikroTik 设备必须由专业人员安装。

## 快速入门 {#quickstart}

- 确保您的 ISP 允许硬件变更，并会自动分配 IP 地址；
- 将 ISP 线缆连接到第一个以太网端口；
- 将 PC 连接到任意一个以太网端口；
- 将设备连接到电源；
- 配置网卡设置，使其通过 DHCP 自动获取 IP 地址；
- 使用网页浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 进行配置。**提供多种配置方法以确保可访问性；**
- 在网页浏览器中打开 `http://192.168.88.1` 开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡查找设备，然后使用 MAC 地址进行连接。用户名为“**admin**”，没有密码（某些型号的用户和无线密码请查看贴纸）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件更新到最新版本，可确保获得最佳性能、稳定性并提供安全更新；
- 在“Quick Set”菜单中选择您所在的国家以应用国家法规设置；
- 设置路由器密码。

## 供电 {#powering}

最大负载下的功耗可达 40 W。设备可通过电源插孔或第一个以太网端口供电：

- 直接输入电源插孔（外径 5.5 mm、内径 2 mm，母头，正极插针）接受 24-56 V DC。
- 第一个以太网端口支持 Power over Ethernet 802.3af/at。
- 侧面的 2 针接线端子接受 24-56 V DC。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将以太网线从设备连接到 PoE 适配器的 PoE 端口；
- 将以太网线从 LAN 连接到 PoE 适配器的 LAN 端口，注意数据与供电方向的箭头；
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 配置 {#configuration}

RouterOS 除本文档所述内容外，还提供了许多配置选项。建议先参阅 [RouterOS 文档](https://mt.lv/help)，以熟悉各种可用功能。如果无法建立 IP 连接，可使用 **WinBox** 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自 Internet 端口的所有访问均被阻止）。为便于恢复，可以从网络引导设备，详情请参阅 [Reset 按钮](./hardware/l009uigs-rm/#reset-button)。

## 安装 {#mounting}

该设备设计用于室内，可安装在墙上，也可放置在桌面上。

![L009UiGS-RM with the red case and Ethernet ports](/img/c9aa03e44924a564.webp)

- 在设备两侧找到设计好的安装孔，如图所示；
- 使用随附的螺丝将设备固定到墙上；
- 根据墙体材质，可使用钻头和随附的膨胀管。

该设备不具备防水保护。请将其安装在干燥且通风的环境中。
使用 Cat6 网线。
*本设备的安装和配置应由具备资质的人员完成。*

## Rackmount

如需采用机架安装方式，可单独购买额外的支架：

### RB5009/L009 rackmount kit K-79

![RB5009 and L009 rackmount kit K-79, two views](/img/d12c6eeeff2b274e.webp)

## 扩展槽和端口 {#extension-slots-and-ports}

- 8 个 10/100/1000 千兆以太网端口。
- 1 个 2.5G SFP 端口。
- 1 个 USB 3.0 type-A 端口。
- RJ45 串行控制台端口。
- Ether1 支持 PoE-in，Ether8 支持 PoE-out。

## Reset 按钮 {#reset-button}

RouterBOOT reset 按钮具有以下功能。按住按钮并接通电源，然后：

- 在绿色 LED 开始闪烁时松开按钮，将 RouterOS 配置重置为默认值。
- 在 LED 熄灭后（约 20 秒）松开按钮，使设备查找 Netinstall 服务器（使用 Ether1 通过网络重新安装 RouterOS 时需要）。

无论使用上述哪个选项，如果在设备接通电源之前按下按钮，系统将加载备份 RouterBOOT 加载器。适用于 RouterBOOT 调试和恢复。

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

- ADAPT1_EU/US 开关电源 24V 1.5A 36W
- SET1_ K-55 紧固件套装
- PAD1_ 4 个垫片 D=7；H=1.5 mm，单面 3M988T 胶粘

请参阅 [MikroTik SFP 模块兼容性表](./docs/wired-connections/mikrotik-wired-interface-compatibility/)。

## 规格 {#specifications}

- CPU：IPQ-5018 800 MHz。
- CPU 架构：ARM。
- CPU 核心数：2。
- RAM 大小：512 MB。
- RAM 类型：DDR3L。
- 存储：128 MB，NAND。
- 1G 以太网端口数量：8。
- 2.5G SFP 端口数量：1。
- USB 端口：1（3.0 type A）。
- PoE-in：Ether1。
- PoE-out：Ether8。
- 串行控制台端口：RJ45。
- 操作系统：RouterOS（许可证级别 5）。
- 交换芯片型号：88E6190。
- 尺寸：220 x 125 x 22 mm。
- 工作温度：-40°C 至 +70°C。
- IP 等级：IP20。

有关本产品的详细信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/l009uigs_rm

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请了解将设备妥善运送至所在地区指定处置场所的相关流程。
