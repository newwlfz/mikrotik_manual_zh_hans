---
title: "CRS328-24P-4S+RM"
slug: /crs328-24p-4s-plus-rm
source: https://manual.mikrotik.com/hardware/crs328-24p-4s-plus-rm
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T22:26:40.876Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![CRS328-24P-4S+RM](/img/7e3f0e1ac8101182.jpg)

24 端口千兆以太网路由器/交换机，1U 机架式机箱中配有四个 10Gbps SFP+ 端口，支持双启动和 PoE 输出，500W。完整规格和宣传册请参阅 [CRS328-24P-4S+RM 产品页面](https://mikrotik.com/product/crs328_24p_4s_rm)。

## 安全警告 {#safety-warnings}

在操作任何设备之前，请了解电路相关的危险，并熟悉防止事故的标准做法。
本产品的最终报废处理应按照所有国家和地区的法律法规执行。
设备的安装必须符合当地和国家的电气规范。
本设备设计用于安装在机架中。开始安装前，请仔细阅读安装说明。未使用正确的硬件或未遵循正确的操作步骤，可能导致人员处于危险境地并损坏系统。
本产品设计用于室内安装。请使本产品远离水、火、潮湿或高温环境。
仅使用制造商批准的电源和配件，这些均可在本产品的原包装中找到。
将系统连接到电源之前，请阅读安装说明。
我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
设备发生故障时，请断开其电源。最快的方法是拔下电源插座上的电源插头。
客户有责任遵守当地国家的法规，包括在合法频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 设备必须由专业人员安装。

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

- 将机架耳安装到设备两侧，拧紧四颗螺钉固定到位，如图所示。
![使用两颗螺钉将机架耳安装到设备正面](/img/837a6d2bb5f312fe.webp)
- 将设备放入机架机箱，对准孔位，使设备顺利装入。
- 拧紧螺钉将其固定到位。
该设备不具备防水保护，请确保将设备放置在干燥且通风的环境中。
建议为设备使用 Cat6 网线。
本设备的安装和配置应由具备资质的人员完成。

## 供电 {#powering}

The unit is equipped with one IEC type AC power input, which accepts 100-240 V **⏦** powering (~ 50/60 Hz 7 A max). The power consumption of this device itself under maximum load is up to 44 W.

## Configuration

Full documentation for both RouterOS and SwOS is available at: https://mt.lv/help You can configure the device using WebFig in a web browser or the "WinBox" configuration tool https://mt.lv/winbox. **Multiple configuration methods are available to ensure accessibility.**
**To start setup, open http://192.168.88.1 in a web browser to start setup. If the IP address is unavailable, use WinBox and choose the "Neighbors" tab to find the device. Proceed to connect using the MAC address. The username is "admin", and there is no password (or, for some models, check user and wireless passwords on the sticker).
The device is equipped with an RJ45 serial port, set by default to 115200 bit/s, 8 data bits, 1 stop bit, no parity. For recovery purposes, it is possible to reinstall the device from the network, see the Reset button.

Marvell Prestera switch chip features user manual

The device supports booting either RouterOS (for full routing and switching functionality) or SwOS (for switch-only operation). By default, the device boots into RouterOS, but you can switch to the other operating system as follows:

- From SwOS: Go to the System menu and click the Boot RouterOS button at the bottom of the page.
- From RouterOS: Open System → RouterBOARD → Settings and select Boot OS.
It is also possible to choose the operating system and configure other boot options using the serial console menu.

## Power output

This device can supply PoE powering to external devices from its Ethernet ports. The output voltage will be selected automatically, depending on what kind of voltage the connected device requires. The device can power both 802.3af/at devices and devices that accept passive PoE power. If necessary, the output voltage can be switched manually. By default the PoE mode is set to auto, it will not damage devices and will auto-detect devices with PoE support and the needed voltage. Once a PoE device is detected, it will be powered and the PoE LEDs will turn on.
The PoE out ports is grouped in three PoE out groups of 8 ports each (PSE8). Total device PoE limit = 450w (150w per PSE8 group).
Each port can provide up to 30 W with high voltage, and 26,5 W with low voltage power output.

## Buttons and jumpers

**Reset button**:

- Hold this button during boot time until the USR LED light starts flashing, release the button to reset RouterOS configuration.
- Keep holding the button for 5 more seconds or until the user LED turns off, then release it to make the RouterBOARD look for Netinstall servers. **The first Ethernet port is used for the Netinstall process.** See RouterOS documentation about using the Netinstall recovery utility.
Regardless of the above option used, the system will load the backup RouterBOOT loader if the button is pressed before power is applied to the device. Release the button before LED begins to flash, to only load backup RouterBOOT without resetting. This is useful for RouterBOOT debugging and recovery.
**Mode button:**
The action of the mode buttons can be configured from RouterOS software to execute any user-supplied RouterOS script. You can also disable this button. The mode button can be configured in RouterOS menu /system routerboard mode-button

## Extension slots and ports

| **Product Code** | CRS328-24P-4S+RM |
| --- | --- |
| **CPU** | 98DX3236, 800 MHz |
| **CPU Architecture** | ARM 32bit |
| **CPU Core Count** | 1 |
| **Switch Chip Model** | 98DX3236 |
| **RAM** | 512 MB |
| **Storage** | 16 MB Flash |
| **1G Ethernet (RJ45) Ports** | 24 |
| **10G SFP+ Ports** | 4 |
| **Serial Console (RJ45)** | 1 |
| **Operating System** | RouterOS (license level 5) / SwitchOS (Dual boot) |
| **Operating Temperature** | -20 °C to +60 °C tested |
| **Case Dimensions** | 443 × 300 × 44 mm |
| **PoE-Out Support** | 802.3af/at, Passive PoE on all 24 Ethernet ports |

Please visit help pages for MikroTik SFP module compatibility table: MikroTik wired interface compatibility

## LED indicators

- PWR LED is lit when the router is powered on.
- The use of LEDs can be configured from RouterOS.
- Triangle LEDs (top row) indicate PoE out status. Green LED indicates that the respective port uses low voltage, a red LED indicates high voltage. Flashing single green LED: problem to start a low voltage device. Flashing single red LED: problem with high voltage device.
- The square port LEDs (bottom row) indicate the individual Ethernet, SFP port activity.
- FAN FAULT LED indicates a problem with any of the cooling fans.
- PoE FAULT LED indicates an exceeded overall max PoE output limit. Port PoE-out priorities will work in 3 independent sections (8 ports each) and overload will happen in any section that breach 150W consumption

## Accessories

Package includes the following accessories that come with the device:

![CRS320-8P-8B-4S+RM accessories: IEC cord and rackmount ears](/img/185d3677850674bc.webp)

## Operating system support

The device supports RouterOS v7 and above. The specific factory-installed version is listed in `/system resource`. Other operating systems have not been tested.
