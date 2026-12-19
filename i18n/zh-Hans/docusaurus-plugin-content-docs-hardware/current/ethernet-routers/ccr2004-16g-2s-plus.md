---
title: "CCR2004-16G-2S+"
slug: /ccr2004-16g-2s-plus
source: https://manual.mikrotik.com/hardware/ccr2004-16g-2s-plus
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T14:36:35.545Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/ccr2004-16g-2s-plus-fce68c6ade96560cfd56c14f1ca2bc70.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![CCR2004-16G-2S+](/img/f7b1b7928d52fd10.jpg)

## [CCR2004-16G-2S+](https://mikrotik.com/product/ccr2004_16g_2splus)

这款强大且价格实惠的路由器在单核性能上全面超越以往所有 CCR 型号。配备 16 个千兆以太网端口、USB、2 个 10G SFP+ 笼、主动散热，并且在所有 CCR 设备中拥有最佳的单核每瓦性能以及最佳的整体每瓦性能。完整规格和产品手册请参阅 [CCR2004-16G-2S+ 产品页面](https://mikrotik.com/product/ccr2004_16g_2splus)。

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，请了解与电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家法律和法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本设备设计用于机架安装。开始安装前，请仔细阅读安装说明。使用错误的硬件或未遵循正确的操作步骤可能导致人员危险和系统损坏。
- 本产品设计用于室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商批准且可在本产品原包装中找到的电源和附件。
- 将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 设备发生故障时，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 设备必须由专业人员安装。

## 快速入门 {#quickstart}

- 将 PC 连接到标有 **MGMT/BOOT** 的端口或第一个以太网端口；
- 将设备连接到电源；
- 将网卡的 IP 设置配置为 `192.168.88.2/24`；
- 可使用浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 进行配置。**提供多种配置方式以确保可访问性；**
- 在浏览器中打开 `192.168.88.1` 开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡查找设备。然后使用 MAC 地址进行连接。用户名为“**admin**”，没有密码（部分型号请查看贴纸上的用户和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，然后在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 供电 {#powering}

![CCR2004-16G-2S+ rear panel with two power supplies and fans](/img/f8d0b2c8b9e368d0.webp)

设备配备双路集成电源，交流 **⏦** 100-240V，配有标准 IEC 兼容插座，最大功耗为 48 W。

## 规格 {#specifications}

产品代码 CCR2004-16G-2S+
CPU AL32400 1.7 GHz
CPU 架构 ARM 64bit
CPU 核心数 4
RAM 大小 4 GB
RAM 类型 DDR4
存储 128 MB，NAND
1G 以太网端口数量 16
10G SFP+ 端口数量 2
操作系统 RouterOS（许可证级别 6）
交换芯片型号 88E6191X, 88E619X
尺寸 443 x 210 x 44 mm
工作温度 -20°C 至 +60°C

## Reset 按钮 {#reset-button}

**Reset 按钮**：

- 在启动过程中按住此按钮，直到 USER LED 指示灯开始闪烁，然后松开按钮以重置 RouterOS 配置。
- 按住 Reset 按钮并为设备上电（等待 “USER” LED 闪烁后变为稳定 “On”，当 “USER” LED 变为 “Off” 时松开 Reset 按钮）——设备将以 BOOTP 模式启动，使用 [Netinstall](./docs/getting-started/installation-and-upgrade/netinstall/) 重新安装 RouterOS。**MGMT/BOOT 以太网端口用于 Netinstall 过程。** 有关使用 Netinstall 恢复实用工具的详细信息，请参阅 RouterOS 文档。

无论使用上述哪种方式，如果在设备通电前按下按钮，系统将加载备份 RouterBOOT 加载程序。若只需加载备份 RouterBOOT 而不重置，请在 LED 开始闪烁前松开按钮。该功能适用于 RouterBOOT 调试和恢复。

## 安装 {#mounting}

该设备设计用于室内，可使用随附的机架安装件安装在机架式机柜中，也可放置在桌面上。如果指定用途为机架式机柜，请使用十字螺丝刀将机架耳安装到设备两侧：

![Rackmount ear attached to the side of the device with four screws](/img/27bf22aa32ecbced.webp)

- 将机架耳安装到设备两侧，并拧紧四颗螺钉将其固定到位，如右图所示；
- 将设备放入机架式机柜并对准孔位，使设备顺利装入；
- 拧紧螺钉将其固定到位。
该设备不具备防水污染保护。请将其安装在干燥且通风的环境中。使用 Cat6 线缆。

## 随附部件 {#included-parts}

![Included parts: two power cords, rackmount bracket white and fastening set](/img/7f015b1e7f1ade2d.webp)

- PLUG1-2_ EU/US 电源线，JL3-JL38C (D03+QT3) H05VV-F 3x0.75mm2 1.83m
- SET1_ 紧固件套装 K-57
- CASE3-4_ 1U 机架安装支架（白色）

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。
