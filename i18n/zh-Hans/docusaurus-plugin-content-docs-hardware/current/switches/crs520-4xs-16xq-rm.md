---
title: "CRS520-4XS-16XQ-RM"
slug: /crs520-4xs-16xq-rm
source: https://manual.mikrotik.com/hardware/crs520-4xs-16xq-rm
captured_at: '2026-12-21T07:33:13.116Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![CRS520-4XS-16XQ-RM](/img/3c0b35575e792c18.jpg)

这是一款超高速企业级交换机，得益于 CCR 系列 CPU 带来的额外处理能力，并拥有市场上每 100 Gigabit 端口的最佳价格！完整规格和宣传册请参阅 [CRS520-4XS-16XQ-RM 产品页面](https://mikrotik.com/product/crs520_4xs_16xq_rm)。

## 安全警告 {#safety-warnings}

在操作任何设备前，请了解电气电路相关危险，并熟悉防止事故的标准做法。
本产品的最终处置应遵守所有国家法律法规。
设备安装必须符合当地和国家电气规范。
本设备用于机架式安装。开始安装前，请仔细阅读安装说明。未使用正确的硬件或未遵循正确的程序，可能导致人员危险并损坏系统。
本产品用于室内安装。请使本产品远离水、火、潮湿或高温环境。
仅使用制造商批准的电源和附件，这些电源和附件可在本产品的原包装中找到。
插座应安装在设备附近，并应便于触及。
将系统连接到电源前，请阅读安装说明。
无法保证不会因设备使用不当而发生事故或损坏。请谨慎使用本产品，操作风险由用户自行承担！
如果设备发生故障，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
客户有责任遵守当地国家的法规。所有 MikroTik 设备必须由专业人员安装。
本产品为 A 类产品。在居住环境中，本产品可能产生无线电干扰，此时用户可能需要采取适当措施。

## 快速入门 {#quickstart}

- 将 PC 连接到任意以太网端口；
- 将设备连接到电源；
- 将网卡的 IP 设置配置为 192.168.88.2/24；
- 在网页浏览器中使用 WebFig，或使用“WinBox”配置工具 https://mt.lv/winbox。**提供多种配置方式以确保可访问性；**
- 在网页浏览器中打开 http://192.168.88.1 开始设置。如果该 IP 地址不可用，请使用 WinBox 并选择“Neighbors”选项卡查找设备。然后使用 MAC 地址连接。用户名为“admin”，没有密码（或者，对于某些型号，请查看标签上的用户和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 安装 {#mounting}

本设备设计用于室内使用，可使用随附的机架挂耳安装在机架式机箱中，也可放置在桌面上。如果希望将设备放置在平面上，请在路由器底部贴上橡胶脚垫；如果指定用于机架式机箱，请使用十字螺丝刀将机架挂耳安装到设备两侧：

- 将机架安装耳和后部支撑耳安装到设备两侧，并拧紧四颗螺钉将其固定到位，如图所示。
![用两颗螺钉将机架安装耳固定到设备前端](/img/837a6d2bb5f312fe.webp)
- 将设备放入机架式机箱并对准孔位，使设备安装顺畅。
- 拧紧螺钉将其固定到位。
该设备不具备防液体污染保护，请确保将设备放置在干燥、通风的环境中。
建议为设备使用 Cat6 线缆。
本设备的安装和配置应由具备资质的人员完成。

## 供电 {#powering}

该设备配备两个 150W 热插拔 IEC 型交流电源，支持 100-240 V ⏦（约 50/60 Hz，最大 12.5 A）。
无附件时最大功耗为 123 W，最大负载下可达 150W。

## 配置 {#configuration}

RouterOS 和 SwOS 的完整文档位于：https://mt.lv/help。可以在网页浏览器中使用 WebFig，或使用“WinBox”配置工具（https://mt.lv/winbox）配置设备。**提供多种配置方式，以确保可访问性。**
**要开始设置，请在网页浏览器中打开 http://192.168.88.1。如果 IP 地址不可用，请使用 WinBox，并选择“Neighbors”选项卡以查找设备。然后使用 MAC 地址连接。用户名为“admin”，没有密码（或者，对于某些型号，请查看标签上的用户密码和无线密码）。**
设备配备 RS-232 串口，默认设置为 115200 bit/s、8 个数据位、1 个停止位、无校验。为恢复目的，可以从网络重新安装设备，请参阅 Reset 按钮。

Marvell Prestera 交换芯片功能用户手册

该设备支持启动 RouterOS（用于完整的路由和交换功能）或 SwOS（仅用于交换操作）。设备默认启动进入 RouterOS，但可以按如下方式切换到另一操作系统：

- 从 SwOS：进入 System 菜单，然后单击页面底部的 Boot RouterOS 按钮。
- 从 RouterOS：打开 System → RouterBOARD → Settings 并选择 Boot OS。
也可以使用串口控制台菜单选择操作系统并配置其他启动选项。

## Cooling

该设备配备四个 MT-HotSwapFan 单元。

## Buttons

**Reset 按钮**：

- 在启动过程中按住此按钮，直到 USR LED 指示灯开始闪烁，然后松开按钮以重置 RouterOS 配置。
- 按住 Reset 按钮并给设备上电（等待 “USR” LED 闪烁后变为稳定 “On”，当 “USR” LED 为 “Off” 时松开 Reset 按钮）——设备将以 bootp 模式启动，使用 Netinstall 重新安装 RouterOS。**Netinstall 过程使用 MGMT/BOOT 以太网端口。** 有关使用 Netinstall 恢复工具的说明，请参阅 RouterOS 文档。
无论使用上述哪种选项，只要在设备上电之前按下按钮，系统就会加载备份 RouterBOOT 加载器。在 LED 开始闪烁之前松开按钮，则仅加载备份 RouterBOOT 而不进行重置。这对于 RouterBOOT 调试和恢复很有用。

## 扩展槽和端口 {#extension-slots-and-ports}

- 16 个 100G QSFP28 端口。
- 4 个 25G SFP28 端口。
- 2 个用于管理访问的 1G/10G 以太网端口。
- 1 个 RJ45 控制台端口（设置为 115200bits/s、8 个数据位、1 个停止位、无奇偶校验）。
有关 MikroTik SFP 模块兼容性和配置表，请访问帮助页面：MikroTik 有线接口兼容性

## LED 指示灯 {#led-indicators}

- 使用中的 PSU 为路由器供电时，PWR1、PWR2 LED 点亮。
- USER LED 指示设备以不同模式启动时的状态，例如重置配置或为使用 Netinstall 工具而启动设备。
- FAULT LED 指示任一散热风扇出现问题。

## 配件 {#accessories}

包装包含随设备附带的以下配件：

![CRS520-4XS-16XQ-RM accessories: two IEC cords, rackmount rear support ears, cable management brackets, K-82 fastening set and rackmount ears](/img/e3bdbf6673924349.webp)

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。
