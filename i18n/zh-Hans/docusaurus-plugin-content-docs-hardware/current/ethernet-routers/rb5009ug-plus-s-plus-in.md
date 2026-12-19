---
title: "RB5009UG+S+IN"
slug: /rb5009ug-plus-s-plus-in
source: https://manual.mikrotik.com/hardware/rb5009ug-plus-s-plus-in
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T15:35:10.587Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/rb5009ug-plus-s-plus-in-f34911ea866813291420e303794aeb64.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![RB5009UG+S+IN](/img/de416873eea75cb9.jpg)

## [RB5009UG+S+IN](https://mikrotik.com/product/rb5009ug_s_in)

配备 USB 3.0、1G 和 2.5G 以太网以及 10G SFP+ 笼的终极重型家庭实验室路由器。在单个 1U 机架空间中可安装四台此类新型路由器！在如此小巧的外形中实现了前所未有的处理能力。完整规格和宣传册请参阅 [RB5009UG+S+IN 产品页面](https://mikrotik.com/product/rb5009ug_s_in)。

## 安全警告 {#safety-warnings}

- 操作任何设备之前，应了解电气电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家和地区的法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本设备设计用于安装在机架中。开始安装前请仔细阅读安装说明。未使用正确的硬件或未遵循正确的操作步骤，可能导致人员处于危险境地并损坏系统。
- 本产品设计用于室内安装。请将本产品远离水、火、潮湿或高温环境。
- 仅使用制造商认可的电源和附件，可在本产品的原包装中找到这些信息。
- 将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 如果设备发生故障，请断开其电源。最快的做法是从电源插座中拔出电源插头。
- 客户有责任遵守当地国家的法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 设备必须由专业人员安装。

## 快速入门 {#quickstart}

- 确保 ISP 接受硬件更改，并将自动分配 IP 地址；
- 将 ISP 线缆连接到 Ethernet1 端口；
- 将 PC 连接到除 Ethernet1 以外的任意端口；
- 将设备连接到电源；
- 将网卡设置为通过 DHCP 自动获取 IP 地址；
- 配置应使用 Web 浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 完成。**有多种配置方式可确保可访问性；**
- 在 Web 浏览器中打开 `http://192.168.88.1` 开始设置。如果无法使用该 IP 地址，请使用 **WinBox** 并选择“**Neighbors**”选项卡查找设备。然后通过 MAC 地址进行连接。用户名为“**admin**”，无密码（或某些型号，请查看贴纸上的用户和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择型号，并在“Downloads”部分找到所需软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件更新到最新版本可确保获得最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 供电 {#powering}

最大负载下的功耗可达 20 W。设备可通过电源插孔或第一个以太网端口供电：

- 直接输入电源插孔（外径 5.5 mm、内径 2 mm，母头，中心正极插头）支持 24-57 V DC。
- 第一个以太网端口支持 Power over Ethernet 24-57 V DC。
- 侧面的 2 针接线端子支持 24-57 V DC。
- 2 针接线端子：Connector Plug P=5.08 mm 1x2pin RA TH，镀锡，300 V 10 A。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备上的以太网线连接到 PoE 适配器的 PoE 端口；
- 将以太网线从 LAN 连接到 PoE 适配器的 LAN 端口，注意数据和电力流向的箭头；
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 配置 {#configuration}

RouterOS 除了本文档所述内容外，还包含许多配置选项。建议先参阅 [RouterOS 文档](https://mt.lv/help)，以熟悉各项功能。如果无法建立 IP 连接，可使用 **WinBox** 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自 Internet 端口的所有访问均被阻断）。如需恢复，可从网络引导设备，详情请参阅[复位按钮](./hardware/rb5009ug-plus-s-plus-in/#reset-button)。

## 安装 {#mounting}

该设备设计用于室内，可安装在墙上，也可放置在桌面上。

![RB5009 with a red arrow at the mounting hole on the side](/img/8a5382c1f81612f6.webp)

- 在设备两侧找到设计好的安装孔，如图所示；
- 使用随附的螺丝将设备固定到墙上；
- 根据墙体材质，可使用钻头和随附的膨胀管。

该设备不具备防水保护。请将其安装在干燥且通风的环境中。
使用 Cat6 网线。
*本设备的安装和配置应由具备资质的人员完成。*

## Rackmount

如需采用机架安装方式，可单独购买额外的支架：

### RB5009 rackmount kit K-79

![RB5009 and L009 rackmount kit K-79, two views](/img/d12c6eeeff2b274e.webp)

## 扩展槽和端口 {#extension-slots-and-ports}

- 7 个 10/100/1000 千兆以太网端口。
- 1 个 2.5G 以太网端口。
- 1 个 10G SFP+ 端口。
- 1 个 USB 3.0 type-A 端口。

## Reset 按钮 {#reset-button}

RouterBOOT 复位按钮具有以下功能。按住按钮并接通电源，然后：

- 当绿色 LED 开始闪烁时松开按钮，将 RouterOS 配置重置为默认值。
- 在 LED 熄灭后（约 20 秒）松开按钮，让设备查找 Netinstall 服务器（通过网络重新安装 RouterOS 时需要）。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

## LED

- Reset 按钮后方隐藏的绿色 LED 是 USER LED
- 蓝色 LED 1 是 DC1 电源 LED
- 蓝色 LED 2 是 DC2 电源 LED
- 绿色 SFP+ LED 是 SFP+ 端口链路与活动 LED
- 以太网 RJ45 绿色 LED 是以太网端口链路与活动 LED
- 以太网 RJ45 端口 1 的橙色 LED 是 PoE-in 状态 LED
- 以太网 RJ45 端口 2-8 的橙色 LED 在此型号上未使用

## 配件 {#accessories}

包装中包含设备随附的以下配件：

- ADAPT1_EU/US 开关电源 24V 1.5A 36W
- SET1_ K-55 紧固套件
- PAD1_ 4 片垫片，D=7；H=1.5 mm，黑色，单面 3M988T 背胶

支持的 SFP 模块请参阅 [MikroTik 有线接口兼容性](./docs/wired-connections/mikrotik-wired-interface-compatibility/) 表。

## 规格 {#specifications}

- CPU：88F7040 1.4 GHz。
- CPU 架构：ARM 64 位。
- CPU 核心数量：4。
- RAM 大小：1 GB。
- RAM 类型：DDR4。
- 存储：1 GB，NAND。
- 1G 以太网端口数量：7。
- 2.5G 以太网端口数量：1。
- 10G SFP+ 端口数量：1。
- USB 端口：1（3.0 type A）。
- 操作系统：RouterOS（License level 5）。
- 交换芯片型号：88E6393。
- 尺寸：220 x 125 x 22 mm。
- 工作温度：-40°C 至 +60°C。

有关本产品、规格和图片的更多信息，请访问以下网页：https://mikrotik.com/product/rb5009ug_s_in

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请了解将设备妥善运送至所在地区指定处置场所的相关流程。
