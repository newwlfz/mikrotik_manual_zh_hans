---
title: "CRS326-4C+20G+2Q+RM"
slug: /crs326-4c-plus-20g-plus-2q-plus-rm
source: https://manual.mikrotik.com/hardware/crs326-4c-plus-20g-plus-2q-plus-rm
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T22:26:40.876Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![CRS326-4C+20G+2Q+RM](/img/5bbe728d7bb856ed.jpg)

CRS326-4C+20G+2Q+RM 是一款网络交换机，配备 20 个 2.5G 以太网端口、4 个 2.5/10G SFP+ 端口、1 个 100M 端口和 2 个 40G QSFP+ 端口。该设备开箱即可作为交换机使用。完整规格和产品手册请参阅 [CRS326-4C+20G+2Q+RM 产品页面](https://mikrotik.com/product/crs326_4c_20g_2q_rm)。

## 安全警告 {#safety-warnings}

在处理任何 MikroTik 设备之前，须了解电路相关的危险，并熟悉防止事故的标准做法。安装人员应熟悉网络结构、术语和概念。
仅使用制造商认可的电源和附件，这些可在本产品的原始包装中找到。
本设备须由经过培训的合格人员按照本安装说明进行安装。安装人员负责确保设备的安装符合当地和国家的电气规范。请勿尝试拆卸、维修或改装该设备。
本设备设计用于机架安装。开始安装前请仔细阅读安装说明。使用错误的硬件或不遵循正确的操作步骤，可能导致人员陷入危险并损坏系统。
本产品仅供室内安装。请使本产品远离水、火、潮湿或高温环境。
对于因不当使用设备而导致的任何事故或损坏，我们无法提供保证。请谨慎使用本产品，风险自负！
电源插座应安装在设备附近，且便于操作。
如果设备发生故障，请断开其电源。最快的方法是将电源适配器从电源插座上拔下。
为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如在指定区域处置。请熟悉本地区将设备运送至指定收集点的相关流程。

![Electric shock warning symbol, lightning bolt in a yellow triangle](/img/ee40bff277b50ded.webp)

 有触电危险。本设备仅可由经过培训的人员进行维修

## 快速入门 {#quickstart}

- 将 PC 连接到任意以太网端口；
- 将设备连接到电源；
- 将网卡的 IP 设置配置为 192.168.88.2/24；
- 在网页浏览器中使用 WebFig，或使用“WinBox”配置工具 https://mt.lv/winbox。**提供多种配置方式以确保可访问性；**
- 在网页浏览器中打开 http://192.168.88.1 开始设置。如果该 IP 地址不可用，请使用 WinBox 并选择“Neighbors”选项卡查找设备。然后使用 MAC 地址进行连接。用户名为“admin”，没有密码（对于某些型号，请在贴纸上查看用户和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 安装 {#mounting}

本设备设计用于室内使用，可使用随附的机架挂耳安装在机架式机箱中，也可放置在桌面上。如果希望将设备放置在平面上，请在路由器底部贴上橡胶脚垫；如果指定用于机架式机箱，请使用十字螺丝刀将机架挂耳安装到设备两侧：

- 将机架耳安装到设备两侧，并拧紧四颗螺钉将其固定到位，如图所示。
- 将设备放入机架式机箱并对准孔位，使设备顺利安装。
- 拧紧螺钉将其固定到位。
![用两颗螺钉将机架耳固定到设备前部](/img/837a6d2bb5f312fe.webp)

该设备的 IP 防护等级为 IP20。设备不具备防水保护，请确保将设备放置在干燥通风的环境中。
该设备的安装和配置应由具备资质的人员完成。

## 供电 {#powering}

设备支持从两个 100 – 240 V AC ⏦ 输入供电。
不带附件时的功耗为 51 W；带附件时最高可达 70 W。

## 配置 {#configuration}

RouterOS 和 SwOS 的完整文档位于：https://mt.lv/help 可以使用 WebFig 在网页浏览器中配置设备，或使用 “WinBox” 配置工具 https://mt.lv/winbox。**提供多种配置方式，以确保均可访问。**
**开始设置时，在网页浏览器中打开 http://192.168.88.1 即可进入设置。如果该 IP 地址不可用，请使用 WinBox 并选择 “Neighbors” 选项卡查找设备。然后使用 MAC 地址进行连接。用户名为 “admin”，没有密码（部分型号的用户密码和无线密码请查看标签上的标注）。
设备配备 RJ45 串行端口，默认设置为 115200 bit/s、8 个数据位、1 个停止位、无奇偶校验。为便于恢复，可以通过网络重新安装设备，请参阅 Reset button。

Marvell Prestera 交换芯片功能用户手册

The device supports booting either RouterOS (for full routing and switching functionality) or SwOS (for switch-only operation). By default, the device boots into RouterOS, but you can switch to the other operating system as follows:

- From SwOS: Go to the System menu and click the Boot RouterOS button at the bottom of the page.
- From RouterOS: Open System → RouterBOARD → Settings and select Boot OS.
It is also possible to choose the operating system and configure other boot options using the serial console menu.

## Extension slots and ports

| **Product Code** | CRS326‑4C+20G+2Q+RM |
| --- | --- |
| **CPU** | QCA9531, 650 MHz |
| **CPU Architecture** | MIPSBE |
| **CPU Core Count** | 1 |
| **Switch Chip Model** | 98DX8332 |
| **RAM** | 128 MB |
| **Storage** | 32 MB Flash |
| **100 Mbps Ethernet (RJ45)** | 1 |
| **2.5G Ethernet (RJ45)** | 20 |
| **Combo 10G (2.5G ETH / SFP+) Ports** | 4 |
| **40G QSFP+ Ports** | 2 |
| **Serial Console (RJ45)** | 1 |
| **Operating System** | RouterOS v7 (License 6) |
| **Operating Temperature** | ‑20 °C to +60 °C |
| **Case Dimensions** | 443 × 258 × 44 mm |

Please visit help pages for MikroTik SFP module compatibility table: MikroTik wired interface compatibility

## Reset button

The RouterBOOT reset button has the following functions. Press the button and apply the power, then:

- Release the button when green LED starts flashing, to reset RouterOS configuration to defaults.
- Release the button when the LED turns solid green to clear all configuration and defaults.
- Hold the Reset button and power on your device (wait until the "USR" led is blinking then stable "On", and when the "USR" led is "Off" - release the Reset button) - the device is booting in bootp mode to reinstall RouterOS using Netinstall. **The MGMT/BOOT Ethernet port is used for the Netinstall process.** See RouterOS documentation about using the Netinstall recovery utility.
Regardless of the above option used, the system will load the backup RouterBOOT loader if the button is pressed before power is applied to the device. Useful for RouterBOOT debugging and recovery.

## Accessories

Package includes the following accessories that come with the device:

![CRS326-4C+20G+2Q+RM accessories: screw and feet kit K10, two IEC cords and rack ears](/img/a00204c74fd80c9c.webp)

## Operating system support

The device supports RouterOS v7 and above. The specific factory-installed version is listed in `/system resource`. Other operating systems have not been tested.
