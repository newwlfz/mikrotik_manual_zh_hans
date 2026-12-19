---
title: "CRS310-8G+2S+IN"
slug: /crs310-8g-plus-2s-plus-in
source: https://manual.mikrotik.com/hardware/crs310-8g-plus-2s-plus-in
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T22:26:40.876Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![CRS310-8G+2S+IN](/img/610602c12baf973a.jpg)

## [CRS310-8G+2S+IN](https://mikrotik.com/product/crs310_8g_2s_in)

充分利用超高速 2.5/10 Gigabit 组合，升级你的工作区！该交换机可以发挥 RouterOS v7 的全部潜力：运行 VLAN、Jumbo frames、链路聚合、ACL 规则等更多功能！完整规格和宣传册请参阅 [CRS310-8G+2S+IN 产品页面](https://mikrotik.com/product/crs310_8g_2s_in)。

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

- 将 PC 连接到任意以太网端口；
- 将设备连接到电源；
- 将网卡的 IP 设置配置为 192.168.88.2/24；
- 在网页浏览器中使用 WebFig，或使用“WinBox”配置工具 https://mt.lv/winbox。**提供多种配置方式以确保可访问性；**
- 在网页浏览器中打开 `http://192.168.88.1` 开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡查找设备，然后使用 MAC 地址进行连接。用户名为“**admin**”，无密码（某些型号的用户名和无线密码请查看贴纸）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 安装 {#mounting}

![Rackmount ear attached to the side of the device with four screws](/img/27bf22aa32ecbced.webp)

该设备设计用于室内使用，可使用随附的机架安装件安装在机架外壳中，也可放置在桌面上。如果希望放置在平面上，请在路由器底部贴上橡胶脚垫；如果指定用于机架外壳，请使用十字螺丝刀在设备两侧安装机架耳。

- 将机架耳安装到设备两侧，拧紧四颗螺丝将其固定到位，如右图所示。
- 将设备放入机架外壳并对准孔位，使设备顺利安装。
- 拧紧螺丝将其固定到位。
该设备的 IP 等级为 IP20。设备不具备防水污染保护，请确保将设备放置在干燥通风的环境中。
建议设备使用屏蔽 Cat5/6 线缆。
*该设备的安装和配置应由具备资质的人员完成。*

## 供电 {#powering}

设备通过直连输入电源插孔（外径 5.5 mm、内径 2 mm，母座，中心正极插头）接受 18-57 V DC ⎓ 输入。
该设备在最大负载下的功耗最高可达 34 W。

## 规格 {#specifications}

| Parameter | Specification |
| --- | --- |
| **Product Code** | CRS310-8G+2S+IN |
| **CPU** | 98DX226S, 800 MHz |
| **CPU Architecture** | ARM 32bit |
| **CPU Core Count** | 2 |
| **Switch Chip Model** | 98DX226S |
| **RAM** | 256 MB DDR3 |
| **Storage** | 32 MB Flash |
| **2.5G Ethernet (RJ45)** | 8 |
| **10G SFP+** | 2 |
| **Operating System** | RouterOS v7 (License Level 5) |
| **Operating Temperature** | -40°C to +60°C |
| **Case Dimensions** | 200 × 206.1 × 44 mm |

## 配置 {#configuration}

RouterOS 的完整文档位于 [https://mt.lv/help](https://mt.lv/help)。可以在网页浏览器中使用 **WebFig**，或使用 **WinBox** 配置工具 https://mt.lv/winbox 配置设备。**提供多种配置方法以确保可访问性。**

在网页浏览器中打开 `http://192.168.88.1` 开始设置。如果该 IP 地址不可用，请使用 **WinBox**，在“**Neighbors**”选项卡中查找设备。随后使用 MAC 地址进行连接。用户名为“**admin**”，没有密码（部分型号的用户名和无线密码请查看贴纸）。
如需恢复，可以通过网络重新安装设备，详情请参阅 [Reset 按钮](./hardware/crs310-8g-plus-2s-plus-in/#reset-button)。

Marvell Prestera 交换芯片的功能说明请参阅 [Marvell Prestera switch chip features](./docs/bridging-and-switching/marvell-prestera-switch-chip-features/) 手册。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 要重置配置，请断开设备电源，按住 Reset 按钮，重新接通电源，并在 PWR LED 开始闪烁时松开按钮。
- 要加载备份引导程序，请在接通电源前按住 Reset 按钮，3 秒后松开。
- 要使用 [Netinstall](./docs/tags/netinstall/) 工具重新安装 RouterOS，请让设备进入 BOOTP 模式。有 2 个引导选项可用：**Regular Booter** 和 **Backup Booter**。建议两个选项都进行验证，以防其中一个无法使用。
  - **Regular Booter：** 要进入 etherboot 模式，请在设备通电后等待 1–2 秒再按 **Reset** 按钮。
  - **Backup Booter：** 关闭设备电源。按住 **Reset** 按钮，然后接通设备电源。等待 **LED** 状态序列（闪烁 → 常亮 → 熄灭），然后松开按钮。设备将启动进入 **BOOTP** 模式，准备通过 Netinstall 重新安装 RouterOS。具体指示方式因型号而异，可能是 **USR**、**USER**、**System** 或 **ACT** LED，也可能是 SFP 端口 LED。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

## LED indicators

- 当路由器通过 DC 插孔或 PoE 供电时，电源 LED 点亮。
- 用户 LED 可在 RouterOS 中配置。
- 端口 LED 指示各个以太网和 SFP 端口活动。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

![Accessories: 24V 1.2A power adapter, K48 screw kit and ears](/img/8c36c3fbb0b4f6fe.webp)

请访问 wiki 页面查看 MikroTik SFP 模块兼容性表：MikroTik 有线接口兼容性。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。
