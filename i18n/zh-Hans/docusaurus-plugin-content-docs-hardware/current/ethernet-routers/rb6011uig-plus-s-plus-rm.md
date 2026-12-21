---
title: "RB6011UiG+S+RM"
slug: /rb6011uig-plus-s-plus-rm
source: https://manual.mikrotik.com/hardware/rb6011uig-plus-s-plus-rm
captured_at: '2026-12-21T10:04:38.427Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/rb6011uig-plus-s-plus-rm-e84aea82b52b3a34bf0c9d52dcc46a72.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![RB6011UiG+S+RM](/img/494c89ea838a6f90.webp)

## [RB6011UiG+S+RM](https://mikrotik.com/product/rb6011)

传奇的 RB4011 更上一层楼。更强大的处理能力、2.5/10 Gigabit 连接能力，以及令人期待的 Container 和 NVMe 存储新可能。从要求严苛的企业网络到雄心勃勃的家庭实验室，全部集成在紧凑、静音的机架式机箱中。完整规格和宣传手册请参阅 [RB6011UiG+S+RM 产品页面](https://mikrotik.com/product/rb6011)。

## 安全警告 {#safety-warnings}

- 在操作任何 MikroTik 设备之前，请了解电气电路相关危险，并熟悉防止事故的标准做法。安装人员应熟悉网络结构、术语和概念。
- 仅使用制造商批准且可在本产品原包装中找到的电源和附件。
- 本设备仅设计和用于工业用途。不适用于住宅用途，不得安装在住宅环境中。安装必须由专业且合格的人员在工业或商业设施中进行。安装人员负责确保设备安装符合当地和国家电气规范。
- 请勿尝试拆卸、维修或改装设备。如需服务，请联系 MikroTik 支持。
- 本产品仅供室内安装。请使本产品远离水、火、潮湿或高温环境。
- 无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 插座应安装在设备附近，且应易于触及。
- 设备故障时，请断开电源。最快的方法是将电源适配器从电源插座中拔出。
- 为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如在指定区域。请熟悉将设备妥善运送至当地指定收集点的流程。
- 如使用交流输入，存在触电危险。本设备仅可由经过培训的人员进行维护！

## 快速入门 {#quickstart}

- 确保互联网服务提供商（ISP）允许硬件变更并会自动分配 IP 地址；
- 将 ISP 网线连接到第一个 2.5G 以太网端口（Ether1）；
- 将 PC 连接到其他任意以太网端口；
- 选择供电方案，请参阅 [供电](./hardware/rb6011uig-plus-s-plus-rm/#powering)；
- 将设备连接到电源；
- 配置网卡设置，使其通过 DHCP 自动获取 IP 地址；
- 配置应使用网页浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 完成。**提供多种配置方式以确保可访问性；**
- 在网页浏览器中打开 `http://192.168.88.1` 以开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡查找设备。然后使用 MAC 地址进行连接。用户名为“**admin**”，没有密码（对于某些型号，请查看贴纸上的用户密码和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件更新到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 供电 {#powering}

设备有三个电源输入，可接受来自内置 AC 电源、DC 插孔或第一个以太网端口的供电：

- 内置开放式架构 AC 电源，后面板配有 IEC C14 输入插座，100-240 V AC，47-63 Hz。
- 前面板的 DC 插孔接受 24-57 V DC，中心为正极。
- Ether1（第一个 2.5G 以太网端口）接受 802.3bt Power over Ethernet，43.5-57 V DC。

无附加组件时最大功耗为 15 W，不启用 PoE-out 时为 32 W，连接附加组件时可达 64 W。

### PoE 输出 {#poe-output}

Ether10 提供被动 PoE-out，用于为另一台兼容设备供电。

- 输出电压：被动 PoE 最高 57 V。
- 低压 PoE-out 电流限制：1 A。
- 高压 PoE-out 电流限制：0.6 A。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备上的以太网线连接到 PoE 适配器的 PoE 端口；
- 将以太网线从 LAN 连接到 PoE 适配器的 LAN 端口，注意数据和电力流向的箭头；
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 安装 {#mounting}

该设备采用紧凑的被动散热外壳，适用于室内环境。可使用随附的机架安装支架将其安装在 19" 或 10" 机架中，也可放置于桌面。

![RB6011UiG+S+RM rack mounting in 19 inch and 10 inch rack with breakaway brackets](/img/e02c0e9a43d8bf8e.webp)

随附的机架安装支架采用可折断设计：

- 用于 19" 机架时，用各四颗螺丝将完整支架固定到设备两侧。
- 用于 10" 机架时，沿标记的折断点掰下每个支架的外侧部分，然后用各四颗螺丝将剩余支架固定到设备两侧。

![Two RB6011UiG+S+RM units mounted side by side in a 19 inch rack with the RMK-2x10/19 accessory](/img/5d73c7ff0509ce58.webp)

配合额外的 [RMK-2x10/19](https://mikrotik.com/product/rmk_css318) 安装配件，可将两台 RB6011 并排安装在 19" 机架中。

该设备不具备防水保护。请将其安装在干燥且通风的环境中。
使用 Cat6 网线。
*本设备的安装和配置应由具备资质的人员完成。*

[Download the mounting instructions (PDF)](./img/rb6011_mounting.pdf).

## M.2 SSD 安装 {#m2-ssd-installation}

设备有两个用于 NVMe SSD 的 M.2 插槽。M.2 SSD 不随附。

:::danger[打开机箱前请先断电]
在打开机箱或安装、更换任何内部组件（例如 M.2 SSD）之前，请完全关闭系统，并从交流电源上拔下电源线。拔下电源线后，至少等待 10 秒，让主板中的残余电量完全消散。
:::

![RB6011UiG+S+RM M.2 SSD installation in three steps: removing the top cover, inserting the spacers, and securing the SSD with the mounting clip](/img/19145682de1fde26.webp)

1. 拧下顶盖上的四颗螺钉，并取下顶盖。
2. 将随附 K-105 套件中的 M.2 卡垫柱插入插槽的垫柱孔中。
3. 将 M.2 SSD 插入插槽，并用固定卡扣将其固定。

板上的插槽标记为 **Slot #1** 和 **Slot #2**。K-105 套件包含两个 M.2 卡垫片。

## 配置 {#configuration}

RouterOS 除了本文档所述内容外，还包含许多配置选项。有关概述，请参阅 [RouterOS 文档](https://mt.lv/help)。如果无法使用 IP 连接，可以使用 **WinBox** 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自 Internet 端口的所有访问均被阻止）。为便于恢复，可以从网络引导设备，请参阅 [Reset 按钮](./hardware/rb6011uig-plus-s-plus-rm/#reset-button)。

设备后面板配备一个 RJ45 串行控制台端口，默认设置为 115200 bit/s、8 个数据位、1 个停止位、无校验。

## 扩展槽和端口 {#extension-slots-and-ports}

- 四个 2.5 千兆以太网端口（Ether1 - Ether4），支持自动交叉/直通线缆纠正（Auto MDI/X）。Ether1 支持 802.3bt PoE-in。
- 六个 10/100/1000 千兆以太网端口（Ether5 - Ether10），通过 Marvell 88E6191X 交换芯片连接。Ether10 支持被动式 PoE-out。
- 一个 10G SFP+ 端口。支持的 SFP 模块请参阅 [MikroTik 有线接口兼容性](./docs/wired-connections/mikrotik-wired-interface-compatibility/) 表。
- 一个 USB 3.0 type A 端口，最大电流 1.5 A。支持 USB 电源重置。
- 两个用于 NVMe SSD 的 M.2 插槽。
- 后面板上的 RJ45 串行控制台端口。

![RB6011UiG+S+RM rear panel with the IEC AC inlet, ventilation grille and RJ45 console port](/img/daee3190113bd43a.webp)

## Reset 按钮 {#reset-button}

RouterBOOT 复位按钮具有以下功能。按住按钮并接通电源，然后：

- 当用户 LED 开始闪烁时松开按钮，以将 RouterOS 配置重置为默认值。
- 当 LED 熄灭后（约 20 秒）松开按钮，设备将开始查找 Netinstall 服务器（通过网络的 RouterOS 重新安装所必需）。

完整的 Netinstall 操作步骤请参阅 [Netinstall](./docs/getting-started/installation-and-upgrade/netinstall/)。

无论使用哪种方式，如果在给设备上电之前按下按钮，系统都会加载备份 RouterBOOT 引导程序。该功能适用于 RouterBOOT 调试和恢复。

## LEDs

- 电源 LED（电源符号）在设备通电时点亮。
- 用户 LED（人形符号）指示设备在启动过程中的状态，例如正在重置配置或正在启动以进入 Netinstall 工具。
- SFP+ 端口旁的 `ACT` LED 指示 SFP+ 端口活动。
- SFP+ 端口旁的 `10G` LED 指示 SFP+ 端口具有 10G 链路。
- 以太网端口 LED 指示各以太网端口的链路和活动状态。
- Ether10 旁的 `PoE out` LED 在该端口 PoE-out 启用时点亮。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

![Included parts: power cord, rackmount bracket, fastening set and K-105 set](/img/d1c4bdb4e9d53578.webp)

- 电源线。
- 机架安装支架（2 个）。
- K-57 固定套件。
- K-105 套件：M.2 卡垫片。

## 规格 {#specifications}

| Parameter | Value |
| --- | --- |
| **Product code** | RB6011UiG+S+RM |
| **Architecture** | ARM 64bit |
| **CPU** | IPQ-9570 |
| **CPU core count** | 4 |
| **CPU threads count** | 8 |
| **CPU nominal frequency** | Up to 2.2 GHz (auto) |
| **Switch chip model** | 88E6191X |
| **Operating system** | RouterOS v7, license 5 |
| **Size of RAM** | 2 GB DDR4 |
| **Storage** | 128 MB NAND |
| **MTBF** | Approximately 200,000 hours at 25 °C |
| **Tested ambient temperature** | -40 °C to +70 °C |
| **Powering** | |
| **Number of AC inputs** | 1 |
| **AC input range** | 100-240 V |
| **Frequency** | 47-63 Hz |
| **Number of DC inputs** | 2 (DC jack, PoE-in) |
| **DC jack input voltage** | 24-57 V |
| **PoE in** | 802.3bt |
| **PoE in input voltage** | 43.5-57 V |
| **PoE-out ports** | Ether10 |
| **PoE out** | Passive PoE up to 57 V |
| **Low voltage PoE-Out current limit** | 1 A |
| **High voltage PoE-Out current limit** | 0.6 A |
| **Max power consumption** | 64 W |
| **Max power consumption without attachments** | 15 W |
| **Max power consumption without PoE-Out** | 32 W |
| **Ethernet** | |
| **10/100/1000 Ethernet ports** | 6 |
| **Number of 1G Ethernet ports with PoE-out** | 1 |
| **Number of 2.5G Ethernet ports** | 4 |
| **Fiber** | |
| **SFP+ ports** | 1 |
| **Peripherals** | |
| **Serial console port** | RJ45 |
| **Number of USB ports** | 1 |
| **USB slot type** | USB 3.0 type A |
| **Max USB current** | 1.5 A |
| **USB Power Reset** | Yes |
| **Number of M.2 slots** | 2 |
| **Other** | |
| **CPU temperature monitor** | Yes |
| **Dimensions** | 218 x 206 x 44 mm |
| **Certification & Approvals** | |
| **Certification** | CE, EAC, ROHS |
| **IP rating** | IP20 |

有关本产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/rb6011

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。
