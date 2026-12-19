---
title: "LtAP LR8 LTE6 kit"
slug: /ltap-lr8-lte6-kit
source: https://manual.mikrotik.com/hardware/ltap-lr8-lte6-kit
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T19:30:20.324Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/ltap-lr8-lte6-kit-71d41280de7103b44c39d02f829e279a.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![LtAP LR8 LTE6 kit](/img/30e4f8523c74a8b6.jpg)

## [LtAP LR8 LTE6 kit](https://mikrotik.com/product/ltap_lr8g_lte6_kit) (LtAP-2HnD&FG621-EA&LR8)

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，应了解电路相关危险，并熟悉防止事故的标准操作规范。
- 本产品的最终处置应按照所有国家法律法规执行。
- 在任何墙面上安装接入点的所有安装方法均须获得当地主管部门认可。
- 设备安装必须符合当地和国家电气规范。
- 本产品设计用于室外立杆安装，也可在室内安装。开始安装前，请仔细阅读安装说明。未使用正确的硬件和配置，或未遵循正确的操作规程，可能导致人员危险和系统损坏。
- 仅使用制造商认可且可在本产品原包装中找到的电源和配件。
- 将系统连接至电源前，请阅读安装说明。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家法规，包括在合法频率信道内运行、满足发射功率和布线要求，以及遵守动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。
- 本设备为 A 类设备。在家庭环境中，本产品可能造成无线电干扰，此时用户可能需要采取适当措施。

**射频辐射暴露：** 本 MikroTik 设备符合欧盟针对非受控环境规定的辐射暴露限值。安装和操作本 MikroTik 设备时，其与您的身体、职业用户或公众的距离不得小于 30 厘米。

## 快速入门 {#quickstart}

按照以下简要步骤设置设备：

- 打开底部盖板；
- 将 Mini SIM 卡插入插槽；
- 将设备连接到电源；
- 在计算机上进入网络连接部分，找到名为“MikroTik-...”的无线网络，然后连接到该网络（无线密码请查看贴纸）；
- 通过无线网络使用移动应用完成配置，或使用“WinBox”配置工具 https://mt.lv/winbox。下载并打开“WinBox”，选择“Neighbors”选项卡以查找设备；
- 点击 MAC 地址。用户名为“admin”，密码为空（部分型号请查看贴纸上的用户名和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择设备型号，并在“Downloads”部分查找所需的软件包；
- 将下载的软件包上传到“WinBox”的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 在“QuickSet”菜单中设置以下内容：选择所在国家/地区，以应用该国家/地区的法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码；
- 在产品标签上找到 LR Gateway ID，并将其注册到 Network Server 中。

## 扩展槽和端口 {#extension-slots-and-ports}

![LtAP LR8 LTE kit connectors: DC jack, USB, Gigabit Ethernet, 3 MiniSIM slots, SMA for LoRa, RS232, automotive, GPS antenna SMA](/img/7b3321c1cbf665d8.webp)

- 内置 2 GHz 无线接入点模块，支持 AP/station/bridge/p2p 模式。板载内置 PIF 天线，并提供用于外接天线的 MMCX 连接器（可通过软件选择）。
- 两个 miniPCIe 插槽和三个 SIM 插槽。
- 内置 GPS 模块，带外接 SMA 连接器。
- 千兆以太网端口，支持自动交叉/直通线缆修正（Auto MDI/X）。可使用直通或交叉线缆连接到其他网络设备。以太网端口接受来自无源 PoE 注入器的 12-30 V DC 供电。
- 一个 DB9 RS232 串行端口，用于串行控制台访问。配置为 115200 bit/s、8 个数据位、1 个停止位、无奇偶校验。
- 一个 USB 2.0 端口。
- R11e-LR8，带外接 SMA 连接器的 miniPCIe 卡。

## 安装 {#mounting}

- 可使用随附的四颗螺丝和设备上的四个预留孔将设备安装到墙上。
- 端口由一个小门保护，小门通过两颗螺丝固定。拆下小门即可接触以太网端口、天线接口、SIM 卡槽等。
- 小门上为所有可用端口预留了开口，便于穿引所有必要的线缆，但请仅敲开将要使用的开口。
- 机壳上设有多个用于外置天线的位置，使用合适尺寸的钻头将其打通。操作时请小心并测量所选天线，确保安装后不会接触内部 PCB 板。

![LtAP LR8 LTE kit bottom lid and mounting plate with numbered screw positions](/img/dc0a3d4ff60b80cb.webp)

该设备可在室内和室外使用。IP 防护等级为 IP54。

如果打算在室外安装，请确保所有线缆开口朝下。设备上以向上箭头标示安装方向。使用 PoE 注入器和正确接地。建议使用 Cat6 屏蔽线缆。
警告！安装和操作本设备时，设备与身体之间的最小距离应为 30 cm。在住宅环境中操作本设备可能会造成无线电干扰。
设备外壳上留有可为外置 LTE 和 GPS 天线钻孔的位置。使用钻头打出适合所用天线线缆的孔。

## 配置 {#configuration}

建议点击“检查更新”按钮，并将 RouterOS 软件更新到最新版本，以确保最佳性能和稳定性。RouterOS 除本文档所述内容外，还包含许多配置选项。建议从此处开始熟悉这些功能：https://mt.lv/help。如果无法使用 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自互联网端口的所有访问均被阻止）。出于恢复目的，可以从网络引导设备，请参阅（链接）部分中的第 4 部分；- 请参阅下图，了解如何放置橡胶密封件以获得最佳防水保护；

- 按相反顺序重新组装。PCB 螺钉的拧紧扭矩为 0.3 Nm，外壳盖/外壳螺钉为 0.5 Nm。

![Antenna connector with red rubber seal and white washer fitted through the case wall](/img/03bc306812c7acce.webp)

将设备重新插入外壳并用先前拆下的螺钉固定后，将移动运营商的 SIM 卡滑入 SIM 插槽，芯片朝向如端口标签所示。该插槽支持 miniSIM（2FF）。SIM 插槽 2 和 3 适用于底部 miniPCIe 插槽，并可在 RouterOS 的“/system routerboard sim”菜单中切换。

## Reset 按钮 {#reset-button}

- 启动时按住此按钮，直到 LED 开始闪烁，松开按钮以重置 RouterOS 配置（总计 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开可开启 CAP 模式。设备随后会查找 CAPsMAN 服务器（总计 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（总计 15 秒）。
无论使用上述哪种方式，如果在设备通电前按下按钮，系统将加载备份 RouterBOOT 加载器。适用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装内含设备随附配件：

- K-67 紧固件套装。包含 4 颗 4x25 mm 螺钉、4 颗 6x30 mm 膨胀管。
- 线缆 DC ⎓（H4130-04PDB000R 3 mm 2x2P 外壳）转（StripJacket 5 cm+WireEnd Strip/Tin 1 cm）24 AWG（黑/红/蓝/橙）0.35 m。
- EU/US 开关电源 24 V、1.2 A、28.8 W、86.8%、VI，DC ⎓ 线缆：220 cm RA DC plug mod Hor CMC shorter plug。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 扫描二维码并选择所需操作系统。
- 安装并打开应用程序。
- 默认情况下，IP 地址和用户名已自动填入。
- 点击 Connect，通过无线网络建立与设备的连接。
- 选择 Quick setup，应用程序将通过几个简单步骤引导您完成所有基本配置设置。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。
