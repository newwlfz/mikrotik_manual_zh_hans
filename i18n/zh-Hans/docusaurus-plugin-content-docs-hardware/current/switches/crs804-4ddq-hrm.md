---
title: "CRS804-4DDQ-hRM"
slug: /crs804-4ddq-hrm
source: https://manual.mikrotik.com/hardware/crs804-4ddq-hrm
captured_at: '2026-12-21T07:33:13.116Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![CRS804 DDQ](/img/061c0cdafc4d6be6.jpg)

紧凑型 1U 400G 交换机，专为 AI 集群、存储网络和高速汇聚而设计，配备四个 400G QSFP56-DD 端口、双 10 千兆以太网和 RouterOS v7。完整规格和产品手册请参阅 [CRS804-4DDQ-hRM 产品页面](https://mikrotik.com/product/crs804_ddq)。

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

## 扩展槽和端口 {#extension-slots-and-ports}

- 产品代码：**CRS804-4DDQ-hRM**。
- CPU：四核 AL52400 2000 MHz。
- CPU：架构 ARM 64bit。
- RAM 容量：4 GB。
- RAM 类型：DDR4。
- 存储：512 MB，NAND。
- 10M/100M/1G/10G 以太网端口数量：2 个。标记为 **MGMT/BOOT**。可在 System → RouterBOARD → Settings → Etherboot Port 中将 **Ether1** 或 **Ether2** 设置为 **Etherboot port**。
- 400G QSFP56-DD 端口数量：4 个。
- PoE-out 端口：Ether9-Ether16，802.3af/at，总输出功率 150 W。
- 1 个 RJ45 控制台端口（设置为 115200bits/s、8 个数据位、1 个停止位、无奇偶校验）。
- 交换芯片型号：98DX7335。
- 尺寸：387 x 218 x 44 mm。
- 操作系统 RouterOS：v7，许可证级别 6。
- 工作温度：-10°C 至 +60°C。
- IP：20
请参阅 [MikroTik 有线接口兼容性](./docs/wired-connections/mikrotik-wired-interface-compatibility/) 表，了解支持的 SFP 模块。

## LED 指示灯 {#led-indicators}

- 使用中的 PSU 为路由器供电时，PWR1、PWR2 LED 点亮。
- USER LED 指示设备以不同模式启动时的状态，例如重置配置或为使用 Netinstall 工具而启动设备。
- FAULT LED 指示任一散热风扇出现问题。

## 安装 {#mounting}

该设备仅供室内使用，可使用随附的机架安装配件安装在 1U 机架式机箱中，或放置在平坦表面上。桌面安装时，将随附的橡胶脚垫贴在设备底部。机架安装时，按照以下说明使用十字螺丝刀将机架耳安装到设备上。

### 在 1U 机架式机箱中安装单台设备 {#single-device-installation-in-a-1u-rackmount-enclosure}

![Exploded drawing of installing one CRS804-4DDQ-hRM in a 1U rackmount enclosure with front and rear brackets](/img/b3a5c211837424ae.webp)

- 将前部机架安装支架安装到设备的一侧。
- 将长机架安装支架安装到相对的一侧。
- 将后部支撑耳安装到设备上。
- 如插图所示，使用四颗螺钉固定所有支架。
- 将设备放入机架式机箱，并与安装孔对齐。
- 拧紧机架螺钉，将设备固定在位。

![CRS804-4DDQ-hRM with the front and long rackmount brackets fitted for a 1U rack](https://cdn.mikrotik.com/web-assets/rb_images/2550_lg.webp)

#### 使用 RMK-2x10/19 安装两台 CRS804-4DDQ-hRM 设备 {#installing-two-crs804-4ddq-hrm-devices-using-rmk-2x1019}

使用包装内附带的 RMK-2x10/19 套件，可在单个 1U 机架单元内并排安装两台 CRS804-4DDQ-hRM 设备。

![Drawing of installing two CRS804-4DDQ-hRM devices side by side in one 1U rack unit with RMK-2x10/19](/img/dd4da1d5c0ab0cc9.webp)

- 将前机架安装支架和后支撑耳安装到每台设备的同一侧（两台设备取相反侧）。
- 如插图所示，使用四颗螺钉固定每个支架。
- 将 RMK-2x10/19 安装部件安装到两台设备的其余侧。
- 如插图所示，使用四颗螺钉固定 RMK-2x10/19 部件。
- 按照安装指南将两台设备对齐并锁扣在一起。
- 将组装后的单元放入机架外壳，并与安装孔对齐。
- 拧紧机架螺钉，将组件固定到位。

![Two CRS804-4DDQ-hRM joined side by side with the RMK-2x10/19 kit in one 1U rack space](https://cdn.mikrotik.com/web-assets/rb_images/2551_xl.webp)

该设备不具备防水保护；请将其安装在干燥、通风良好的位置。
建议使用 Cat 6 线缆连接设备。
本设备的安装和配置应由合格的专业人员执行。

## 供电 {#powering}

该设备配备两个 Hot Swap IEC 类型 AC 电源 G1394-0350WNA。AC 输入 100-240 V ⏦（~ 50/60 Hz，最大 8 A）。DC 输入 240V，27,5A MAX +5VSB，4A。
不含附件时最大功耗为 92 W，最大负载下可达 123W。

## 配置 {#configuration}

RouterOS 的完整文档位于：https://mt.lv/help。可使用 WebFig 在网页浏览器中配置设备，或使用“WinBox”配置工具 https://mt.lv/winbox。**提供多种配置方式以确保可访问性。**
**要开始设置，请在网页浏览器中打开 http://192.168.88.1。如果该 IP 地址不可用，请使用 WinBox 并选择“Neighbors”选项卡查找设备。请使用 MAC 地址继续连接。用户名为“admin”，没有密码（或者对于某些型号，请查看贴纸上的用户密码和无线密码）。
设备配备一个 RJ45 串口，默认设置为 115200 bit/s、8 个数据位、1 个停止位、无奇偶校验。出于恢复目的，可以从网络重新安装设备，请参阅 Reset 按钮。

Marvell Prestera 交换芯片功能用户手册

## Cooling

该设备配备两个 New MT-HotSwapFan-V2 单元。

## Buttons

**Reset 按钮**：

- 在启动期间按住此按钮，直到 USR LED 灯开始闪烁，松开按钮以重置 RouterOS 配置。
- 按住 Reset 按钮并为设备通电（等待“USR” LED 闪烁，随后稳定为“On”，当“USR” LED 为“Off”时松开 Reset 按钮）——设备将以 bootp 模式启动，使用 Netinstall 重新安装 RouterOS。**Netinstall 过程使用 MGMT/BOOT 以太网端口（Ether1 或 Ether2）。** 有关使用 Netinstall 恢复工具的详细信息，请参阅 RouterOS 文档。
无论采用上述哪种方式，如果在设备通电前按下按钮，系统将加载备份 RouterBOOT 加载程序。在 LED 开始闪烁前松开按钮，则仅加载备份 RouterBOOT 而不进行重置。此功能可用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装包含随设备附带的以下配件：

![CRS804-4DDQ-hRM accessories: IEC cords, rackmount brackets, rear support ears, K-96 fastening set and RMK-2x10/19](/img/c863b0f847cac7c0.webp)

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。
