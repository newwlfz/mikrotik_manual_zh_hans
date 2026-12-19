---
title: "RB5009UPr+S+OUT"
slug: /rb5009upr-plus-s-plus-out
source: https://manual.mikrotik.com/hardware/rb5009upr-plus-s-plus-out
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T15:35:10.587Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/rb5009upr-plus-s-plus-out-fd77ee39d2cc5e218039daaab3a7cb8c.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![RB5009UPr+S+OUT](/img/011a389be62b7e0a.jpg)

## [RB5009UPr+S+OUT](https://mikrotik.com/product/rb5009_out)

最畅销重型 PoE 路由器的室外版本。以最优价格提供丰富的电源冗余！7x 千兆以太网端口、1x 2.5 千兆以太网、10G SFP+、1GB RAM、1GB NAND、现代四核 CPU、9（！）种供电选项、耐用的 IP66 防水外壳。完整规格和宣传册请参阅 [RB5009UPr+S+OUT 产品页面](https://mikrotik.com/product/rb5009_out)。

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，请了解与电路相关的危险，并熟悉防止事故的常规做法。
- 本产品的最终处置应按照所有国家法律法规进行处理。
- 设备的安装必须符合当地和国家电气规范。
- 本设备用于户外。开始安装前，请仔细阅读安装说明。未使用正确的硬件或不遵循正确的操作步骤，可能导致人员面临危险并损坏系统。
- 仅使用制造商认可的电源和附件，这些附件可在本产品的原包装中找到。
- 将系统连接到电源之前，请阅读安装说明。
- 无法保证设备使用不当不会导致事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备出现故障时，请断开其电源。最快的方法是将电源插头从电源插座上拔下。
- 客户有责任遵守所在国家/地区的法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 设备都必须由专业人员安装。

## 快速入门 {#quickstart}

- 确保 ISP 允许硬件更改并会自动分配 IP 地址；
- 将 ISP 网线连接到第一个以太网端口；
- 将 PC 连接到任意以太网端口；
- 将设备连接到电源；
- 将网卡设置为通过 DHCP 自动获取 IP 地址；
- 可通过 Web 浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 进行配置。**提供多种配置方式以确保可访问性；**
- 在 Web 浏览器中打开 `http://192.168.88.1` 开始设置。如果 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡查找设备。然后使用 MAC 地址继续连接。用户名为“**admin**”，无密码（某些型号请查看贴纸上的用户名和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择型号，并在“Downloads”部分查找所需软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件更新到最新版本可确保最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 供电 {#powering}

- PoE-in：802.3af/at。
- PoE-out：802.3af/at，电压与通过 2-pin 端子提供的电压相同（被动 PoE）；若使用 44-57 V PSU，则兼容 802.3af/at。
- PoE-out 端口：Ether1 - Ether8。输入低于 30 V 时每端口最大输出为 620 mA，输入高于 30 V 时为 420 mA。
- 最大总输出：2.59 A。
- 总输出功率：130 W。
- 总输出电流：2.28 A。
- DC 输入数量：2。
- 支持的输入电压：24-57 V（PoE-in）和 24-57 V（2-pin 端子）。
- 无附件时的最大功耗：15 W。
- 最大功耗：150 W。
- 2-pin 端子：Connector Plug P=5.08 mm 1x2pin RA TH，镀锡，300 V 10 A。

## 配置 {#configuration}

RouterOS 除了本文档所述内容外，还包含许多配置选项。建议先参阅 [RouterOS 文档](https://mt.lv/help)，以熟悉各项功能。如果无法建立 IP 连接，可使用 **WinBox** 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自 Internet 端口的所有访问均被阻断）。如需恢复，可从网络引导设备，详情请参阅[复位按钮](./hardware/rb5009upr-plus-s-plus-out/#reset-button)。

## 安装 {#mounting}

该设备专为户外使用而设计，可安装在墙壁或杆上。确保以太网端口朝下。

使用 Cat6 电缆。

*本设备的安装和配置应由具备资质的人员完成。为符合 **IP66** 等级要求，请严格遵守安装说明中的规程。*

## 扩展槽和端口 {#extension-slots-and-ports}

- 七个 10/100/1000 千兆以太网端口，支持 PoE-in 和 PoE-out。
- 一个 2.5G 以太网端口。
- 一个 10G SFP+ 端口。
- 一个 USB 3.0 type-A 端口。

## Reset 按钮 {#reset-button}

RouterBOOT 复位按钮具有以下功能。按住按钮并接通电源，然后：

- 当绿色 LED 开始闪烁时松开按钮，将 RouterOS 配置重置为默认值。
- 当 LED 不再亮起（约 20 秒）后松开按钮，使设备开始查找 Netinstall 服务器（通过 网络重新安装 RouterOS 时必需）。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

## LED

- Reset 按钮后的隐藏绿色 LED 是 USER LED
- 蓝色 LED 1 是 DC1 电源 LED
- 蓝色 LED 2 是 DC2 电源 LED
- 绿色 SFP+ LED 是 SFP+ 端口链路和活动 LED
- 以太网 RJ45 绿色 LED 是以太网端口链路和活动 LED
- 以太网 RJ45 端口 1 橙色 LED 是 PoE-in 状态 LED
- 以太网 RJ45 端口 2-8 的橙色 LED 在此型号上未使用

## 配件 {#accessories}

包装中包含设备随附的以下配件：

![Accessories: two hose clamps, fastening set and screw set](/img/ca4b47fd9b0e4896.webp)

支持的 SFP 模块请参阅 [MikroTik 有线接口兼容性](./docs/wired-connections/mikrotik-wired-interface-compatibility/) 表。

## 规格 {#specifications}

- CPU：四核 88F7040 1.4 GHz。
- CPU 架构：ARM 64 位。
- RAM 容量：1 GB。
- RAM 类型：DDR4。
- 存储：1 GB，NAND。
- 1G 以太网端口数量：7。
- 2.5G 以太网端口数量：1。
- 10G SFP+ 端口数量：1。
- USB 端口：1（USB 3 type A）。
- 操作系统：RouterOS v7（License level 5）。
- 交换机芯片型号：88E6393。
- 尺寸：222 x 239 x 57 mm。
- 工作温度：-40°C 至 +70°C。

有关该产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/rb5009_out

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请了解将设备妥善运送至所在地区指定处置场所的相关流程。
