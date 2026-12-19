---
title: "CRS328-4C-20S-4S+RM"
slug: /crs328-4c-20s-4s-plus-rm
source: https://manual.mikrotik.com/hardware/crs328-4c-20s-4s-plus-rm
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T22:26:40.876Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![CRS328-4C-20S-4S+RM](/img/9b881b49523c4a97.jpg)

智能交换机，20 x SFP 笼、4 x SFP+ 笼、4 x Combo 端口（Gigabit Ethernet 或 SFP）、800MHz CPU、512MB RAM、1U 机架式外壳、双电源、RouterOS L5 或 SwitchOS（双启动）。完整规格和宣传册请参阅 [CRS328-4C-20S-4S+RM 产品页面](https://mikrotik.com/product/crs328_4c_20s_4s_rm)。

## 安全警告 {#safety-warnings}

在操作任何设备之前，应了解电路相关的危险，并熟悉防止事故的标准做法。
本产品的最终处置应遵守所有国家和地区的法律法规。
设备的安装必须符合当地和国家的电气规范。
本设备设计用于安装在机架中。开始安装前请仔细阅读安装说明。未使用正确的硬件或未遵循正确的操作步骤，可能导致人员处于危险环境并损坏系统。
本产品设计用于室内安装。请使本产品远离水、火、潮湿或高温环境。
仅使用制造商认可的电源和附件，相关信息可在本产品的原始包装中找到。
连接系统电源之前，请先阅读安装说明。
对于因不当使用设备而造成的任何事故或损坏，我们无法提供保证。请谨慎使用本产品，风险自负！
设备发生故障时，请断开其电源。最快的方法是拔下电源插座上的电源插头。
客户有责任遵守当地国家的法规，包括在合法的频率信道内运行、输出功率、线缆要求以及动态频率选择（DFS）要求。所有 MikroTik 设备必须由专业人员安装。

## 快速入门 {#quickstart}

- 将 PC 连接到任意以太网端口；
- 将设备连接到电源；
- 将网卡的 IP 设置配置为 192.168.88.2/24；
- 使用 Web 浏览器中的 WebFig 或“WinBox”配置工具 https://mt.lv/winbox。**提供多种配置方式，确保可访问性；**
- 在 Web 浏览器中打开 http://192.168.88.1 开始设置。如果该 IP 地址不可用，请使用 WinBox 并选择“Neighbors”选项卡查找设备。然后使用 MAC 地址进行连接。用户名为“admin”，没有密码（某些型号请查看贴纸上的用户和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 供电 {#powering}

- 设备可通过两个 IEC 连接器供电。AC 输入范围为 100-240 V ⏦。
最大负载下的功耗可达 43 W。

## 配置 {#configuration}

RouterOS 和 SwOS 的完整文档位于：https://mt.lv/help。可以使用 WebFig（在网页浏览器中）或“WinBox”配置工具 https://mt.lv/winbox 配置设备。**提供多种配置方式以确保可访问性。**
**要开始设置，请在网页浏览器中打开 http://192.168.88.1 以启动设置。如果该 IP 地址不可用，请使用 WinBox 并选择“Neighbors”选项卡查找设备。然后使用 MAC 地址进行连接。用户名为“admin”，没有密码（对于某些型号，请查看贴纸上的用户密码和无线密码）。
设备配备一个 RJ45 串行端口，默认设置为 115200 bit/s、8 个数据位、1 个停止位、无奇偶校验。为便于恢复，可以从网络重新安装设备，详情请参阅 Reset 按钮。

Marvell Prestera 交换芯片功能用户手册

该设备支持启动 RouterOS（用于完整的路由和交换功能）或 SwOS（仅用于交换操作）。设备默认启动进入 RouterOS，但可以按如下方式切换到另一操作系统：

- 从 SwOS：进入 System 菜单，然后单击页面底部的 Boot RouterOS 按钮。
- 从 RouterOS：打开 System → RouterBOARD → Settings 并选择 Boot OS。
也可以使用串口控制台菜单选择操作系统并配置其他启动选项。

## 扩展槽和端口 {#extension-slots-and-ports}

| **Product Code** | CRS328-4C-20S-4S+RM |
| --- | --- |
| **CPU** | 98DX3236, 800 MHz |
| **CPU Architecture** | ARM 32bit |
| **CPU Core Count** | 2 |
| **Switch Chip Model** | 98DX3236 |
| **RAM** | 512 MB |
| **Storage** | 16 MB Flash |
| **Combo Ethernet/SFP Ports** | 4 |
| **SFP Ports** | 20 |
| **SFP+ Ports** | 4 |
| **Serial Console (RJ45)** | 1 |
| **Operating System** | RouterOS (license level 5) / SwitchOS (Dual boot) |
| **Operating Temperature** | -20 °C to +60 °C |
| **Case Dimensions** | 443 × 194 × 44 mm |

请访问帮助页面查看 MikroTik SFP 模块兼容性表：MikroTik 有线接口兼容性

## Combo 端口 {#combo-ports}

四个 Combo 接口各有两个物理连接器，同一时间只能使用其中一个。这些端口在 RouterOS 中会自动表示为 combo1-4。可以在 RouterOS 软件的 Ethernet 菜单中选择要使用的物理端口。如果保留默认的“auto”，且 F/T 都连接了线缆，则 SFP 优先。例如，如果将 Ethernet 网线插入 1T 端口，并将 SFP 模块插入 1F 端口，则必须在 RouterOS 中选择要使用哪一个。在 RouterOS GUI 中双击相应的 Combo 接口，查看当前使用的是哪个插槽。

## 安装 {#mounting}

The device is designed to use indoors and it can be mounted in a rackmount enclosure using provided rack mounts, or it can be placed on the desktop. Please attach rubber pegs on the bottom of the router if the desired placement is on the flat surface or use a Phillips screwdriver to attach rackmount ears on both sides of the device if the designated use is for rackmount enclosure:

- Attach rack ears to both sides of the device and tighten four screws to secure them in place, as shown in the picture.
- Place the device in a rackmount enclosure and align with the holes so that the device fits conveniently.
![Rackmount ear attached to the front of the device with two screws](/img/837a6d2bb5f312fe.webp)
- Tighten screws to secure it in place.
The IP rating scale for this device is IPX0. The device has no protection from water contamination, please ensure the placement of the device in a dry and ventilated environment.
*The mounting and configuration of this device should be done by a qualified person.* *We recommend using Cat6 cables for our devices.*

## Buttons and jumpers

### Reset button

- Hold this button during boot time until the LED light starts flashing, release the button to reset RouterOS configuration (total 5 seconds).
- Keep holding the button for 5 more seconds until LED turns off, then release it to make the RouterBOARD look for Netinstall servers (total of 15 seconds). **The first Ethernet port (combo-ether1) is used for the Netinstall process.** See RouterOS documentation about using the Netinstall recovery utility.
Regardless of the above option used, the system will load the backup RouterBOOT loader if the button is pressed before power is applied to the device. Useful for RouterBOOT debugging and recovery.

### Mode button

The action of the mode button can be configured from RouterOS software to execute any user-supplied RouterOS script. For configuration, use the menu /system routerboard mode-button

![CRS328-4C-20S-4S+RM included parts: two IEC cords and rackmount ears](/img/ea2449a97b0b8831.webp)

## Operating system support

The device supports RouterOS v7 and above. The specific factory-installed version is listed in `/system resource`. Other operating systems have not been tested.
