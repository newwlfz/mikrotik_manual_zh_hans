---
title: "hEX 升级版"
slug: /hex-refresh
source: https://manual.mikrotik.com/hardware/hex-refresh
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T15:06:23.892Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "hEX 升级版"
---

本指南可下载为 <a href="/assets/files/hex-refresh-3278fe73169cfa45fcf76cf226a46b8b.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![hEX refresh](/img/8eba059757e4b7d0.jpg)

## [hEX refresh](https://mikrotik.com/product/hex_2024) (E50UG)

经典 hEX 焕新登场：价格不变，性能翻倍！这款深受每个家庭青睐的经济型路由设备强势回归——得益于现代 ARM CPU 和更大的内存，性能比以往更强劲。完整规格和产品手册请参阅 [hEX refresh 产品页面](https://mikrotik.com/product/hex_2024)。

## 安全警告 {#safety-warnings}

- 在对任何 MikroTik 设备进行操作之前，请了解与电路相关的危险，并熟悉防止事故的标准做法。安装人员应熟悉网络结构、术语和概念。
- 仅使用制造商批准且可在本产品原包装中找到的电源和配件。
- 本设备应由经过培训的合格人员按照本安装说明进行安装。安装人员负责确保设备安装符合当地和国家电气规范。请勿尝试拆卸、维修或改装设备。
- 本产品适用于室内安装。请使本产品远离水、火、潮湿或高温环境。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 插座应安装在设备附近，并应便于插拔。
- 设备发生故障时，请断开其电源。最快的方法是将电源适配器从电源插座上拔下。

## 快速入门 {#quickstart}

- 将 ISP 网线连接到 Ethernet1 端口，将本地网络计算机连接到端口 2-5；
- 将设备连接到电源；
- 配置网卡设置，使其通过 DHCP 自动获取 IP 地址；
- 应使用网页浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 进行配置。**提供多种配置方式以确保可访问性；**
- 在网页浏览器中打开 `http://192.168.88.1` 开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”标签页查找设备。然后使用 MAC 地址进行连接。用户名为“**admin**”，没有密码（部分型号请查看贴纸上的用户和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，然后在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件更新到最新版本，可确保最佳的性能、稳定性和安全更新；
- 设置路由器密码。

## 配置 {#configuration}

RouterOS 除本文档所述内容外还提供许多配置选项。建议先阅读 [RouterOS 文档](https://mt.lv/help)，以熟悉各项功能。如果无法建立 IP 连接，可使用 **WinBox** 工具（https://mt.lv/winbox）从 LAN 侧通过设备的 MAC 地址进行连接（默认情况下，来自 Internet 端口的所有访问均被阻止）。出于恢复目的，可以从网络引导设备，详情请参阅 [Reset 按钮](./hardware/hex-refresh/#reset-button)。

## 扩展槽和端口 {#extension-slots-and-ports}

- 五个 10/100/1000 Gigabit Ethernet 端口。
- 一个 USB 2.0 type-A 端口。
- Ether1 支持 PoE-in。

## Reset 按钮 {#reset-button}

RouterBOOT 复位按钮具有以下功能。按住按钮并接通电源，然后：

- 当绿色 LED 开始闪烁时松开按钮，将 RouterOS 配置重置为默认值。
- 在 LED 熄灭后松开按钮，使设备查找 Netinstall 服务器（通过网络重新安装 RouterOS 时需要）。

无论采用上述哪种方式，如果在设备接通电源前按住按钮，系统都将加载备份的 RouterBOOT 引导程序。适用于 RouterBOOT 调试和恢复。

## 模式按钮 {#mode-button}

RouterOS 软件中可配置模式按钮的操作，以执行任意用户提供的 RouterOS 脚本。也可以禁用该按钮。模式按钮可在 RouterOS 菜单 `/system routerboard mode-button` 中配置。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

- DC ⎓ 欧规/美规开关电源，24 V，0.38 A，9 W，Level VI，线缆：1.5 m。

## 规格 {#specifications}

- CPU：EN7562CT 950 MHz。
- CPU 架构：ARM。
- CPU 核心数：2。
- 内存容量：512 MB。
- RAM 类型：DDR3L。
- 存储：128 MB，NAND。
- 1G Ethernet 端口数量：5。
- USB 端口：1（2.0 type A）。
- PoE 输入：Ether1。
- 操作系统：RouterOS（License level 4）。
- 交换芯片型号：EN7562CT。
- 工作温度：-40°C 至 +70°C。
- 尺寸：113 x 89 x 28 mm。
- IP20。

有关本产品的更多信息、规格和图片，请访问产品页面：https://mikrotik.com/product/hex_2024

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。
