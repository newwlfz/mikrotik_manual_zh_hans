---
title: "NetMetal ax"
slug: /netmetal-ax
source: https://manual.mikrotik.com/hardware/netmetal-ax
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T23:52:51.719Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![NetMetal ax](/img/968aa8d79379672b.jpg)

## [NetMetal ax](https://mikrotik.com/product/netmetal_ax) (L23UGSR-5HaxD2HaxD-NM)

网络领域的火星探测器。最坚固耐用的远距离室外接入点——现已支持 Wi-Fi 6！完整规格和宣传册请参阅 [NetMetal ax 产品页面](https://mikrotik.com/product/netmetal_ax)。

## 安全警告 {#safety-warnings}

- 处理任何设备之前，请先了解电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应按照所有国家和地区的法律法规执行。
- 在任何墙面上安装接入点的所有安装方式均需获得当地管辖部门的认可。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计用于在室外立杆上安装。开始安装前，请仔细阅读安装说明。使用错误的硬件和配置，或未遵循正确的操作步骤，可能导致人员处于危险境地并损坏系统。
- 仅使用制造商批准且可在本产品原包装中找到的电源和附件。
- 将系统连接到电源之前，请先阅读安装说明。
- 我们无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 如果设备发生故障，请断开其电源。最快的断开方式是从电源插座上拔下电源插头。
- 客户有责任遵守当地国家的法规，包括在合法频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。
- 这是 A 类设备。在居住环境中，本产品可能造成无线电干扰，此时用户可能需要采取适当的措施。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

配置与 AP 模式下的 PTP Bridge 相同，PTMP 设置的无线模式同样设置为 AP。可直接使用该地址访问路由器。如果设备连接到启用了 DHCP Server 的网络，则在网桥接口上配置的 DHCP Client 将获取 IP 地址，该地址可用于访问路由器。

按照以下简要步骤设置设备：

- 打开上盖（请参阅[拆卸上盖和底盖](./hardware/netmetal-ax/#removing-upper-and-bottom-covers)）；
- 将外置天线连接到 SMA 连接器（请参阅[天线使用](./hardware/netmetal-ax/#antenna-usage)）；
- 打开底盖（请参阅[拆卸上盖和底盖](./hardware/netmetal-ax/#removing-upper-and-bottom-covers)）；
- 将 ISP 线缆连接到设备，确保 ISP 允许硬件变更并会自动分配 IP 地址；
- 将设备连接到电源（请参阅[供电](./hardware/netmetal-ax/#powering)）；
- 导航到计算机上的网络连接部分，找到名为“*MikroTik-...*”的无线网络。连接该网络（请查看贴纸上的无线密码）；
- 配置应通过无线网络使用移动应用程序进行，也可以使用 **WinBox** 配置工具 [https://mt.lv/winbox](https://mt.lv/winbox)；
- 下载并打开 **WinBox**，选择 **Neighbors** 选项卡以查找设备；
- 点击 MAC 地址。用户名为“**admin**”，没有密码（对于某些型号，请查看贴纸上的用户和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WinBox** 的“**Files**”菜单并重启设备。将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 在 wifi-interface 菜单中设置以下内容：选择所在国家/地区以应用国家/地区法规设置；SSID；模式；请参阅手册页：[WiFi](./docs/wireless/wifi/)
- 设置无线网络安全配置文件；
- 如需使用 SIM 卡，请打开外壳并将所需调制解调器安装到 miniPCIe 插槽中；
- 将 Nano SIM 卡插入插槽。

## 供电 {#powering}

设备可通过以下方式供电：

- Ethernet port accepts passive PoE, input voltage 18-28 V DC;
- Direct-input power jack (5.5 mm outside and 2 mm inside, female, pin positive plug) accepts 12-28 V DC.

The maximum power consumption without attachments is 12 W, and under maximum load it can reach 25 W.

### Connecting to a PoE Adapter

- Connect the Ethernet cable from the device to the PoE+DATA port of the PoE adapter;
- Connect an Ethernet cable from your local network (LAN) to the PoE adapter;
- Connect the power cord to the adapter, and then plug the power cord into a power outlet.

## MikroTik mobile app

Use the MikroTik smartphone app to configure your router in the field, or to apply the most basic initial settings for your MikroTik home access point.

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- Scan QR code and choose your preferred OS.
- Install and open application.
- By default, the IP address and user name will be already entered.
- Click Connect to establish a connection to your device through a wireless network.
- Choose Quick setup and application will guide you through all basic configuration settings in a couple of easy steps.
- An advanced menu is available to fully configure all necessary settings.

## Removing upper and bottom covers

- To remove the upper cover, unscrew two captive screws and slide it off the main body. Do not remove screws completely, when assembling tightening torque 0.2 Nm.
- To remove the bottom cover, release clips for both fasteners and cover will be free to open.

![NetMetal ax underside with numbered arrows at the top and bottom cover screws and clips](/img/26178b9c61788031.webp)

## Mounting

The NetMetal ax is designed to be used outdoors and mounted on pole or DIN rail.

When mounting, please ensure that cable feed is pointing downwards.
The IP rating scale of this device is IP66. We recommend using Cat6 shielded cables.
Warning! This equipment should be installed and operated with a minimum distance of 20 cm between the device and your body. Operation of this equipment in the residential environment could cause radio interference. Mounting and configuration of this device should be done by a qualified person. The mounting hose clamp is provided with the package.

![NetMetal ax on a pole with a hose clamp, TOP and BOTTOM marked](/img/888d0d7f203dd8db.webp)

- Guide hose clamp through the opening on the back of the device.
- Attach to the pole or mast.
- Align and secure by hose clamp screw using PH2 screwdriver.
- The device should be always placed by TOP cover facing upwards.

![NetMetal ax on a pole, hose clamp through the opening on the back of the device](/img/f15a01cb176e5195.webp)

- When mounting on DIN rail, please find a special bracket in the package and secure it with four screws to the back of the unit.

![Back of the NetMetal ax with the DIN rail bracket secured by four screws](/img/40aa019a9c63ef9b.webp)

- With the attached mounting bracket you will be able to slide the device on the DIN rail.

## Grounding

The installation infrastructure (towers and masts), as well as the router itself, must be properly grounded. The device includes a grounding wire attachment screw. Attach your grounding wire to the grounding screw, then attach the other end of the grounding wire to the grounded mast.

![NetMetal ax grounding screw with the grounding wire attachment point on the housing](/img/b3a6ace755736ed2.webp)

Please secure all loose Ethernet cables and antenna cables to the pole or mast approximately 30cm from the device, so that the cable weight is not pulling the ports and connectors.

## Front status LED behavior

RouterOS allows configuring each LED's activity the way that the user wishes. It is possible to configure the LEDs to display wireless strength, blink the LEDs on interface traffic activity and many other options. See the [LEDs](./docs/hardware/leds/) page for further information.
Default factory configuration for this device:

![Status LED panel: numbered LEDs 1 to 8 labeled PWR, USR, SFP, ETH and four signal strength bars](/img/526195de166b417d.webp)

- Solid Blue – The device is powered on.
- Solid Green – Active SFP port.
- Solid Green – Active Ethernet port.
- Solid Green – The set of five green LEDs, shows the signal strength.

## Configuration

The device is configured as a wireless access point, with the Ethernet port configured as a DHCP client, for connecting to your ISP router or switch. A DHCP server is configured on the wireless interface.
We recommend clicking the "Check for updates" button in the QuickSet menu, as updating your RouterOS software to the latest version ensures the best performance and stability. For wireless models, please make sure you have selected the country where the device will be used, to conform with local regulations.
RouterOS includes many configuration options in addition to what is described in this document. We suggest starting here to get yourself accustomed to the possibilities: https://mt.lv/help In case IP connection is not available, the WinBox tool (https://mt.lv/winbox) can be used to connect to the MAC address of the device from the LAN side (all access is blocked from the Internet port by default).
For recovery purposes, it is possible to boot the device for reinstallation, see a section [Reset button](./hardware/netmetal-ax/#reset-button).

## Extension slots and ports

- Gigabit Ethernet port, supporting automatic cross/straight cable correction (Auto MDI/X). Either straight or crossover cable can be used for connecting to other network devices.
- SFP port (2.5G supported).
- External SMA antenna connectors.
- MiniPCIe slot.
- Integrated Wireless module operating at 2.4 GHz, 802.11b/g/n/ax protocol.
- Integrated Wireless module operating at 5 GHz, 802.11a/n/ac/ax protocol.
- USB type-A.
- Nano SIM slot.

## Reset button

The reset button has three functions:

- Hold this button during boot time until LED light starts flashing, release the button to reset RouterOS configuration (total 5 seconds).
- Keep holding for 5 more seconds, LED turns solid, release now to turn on CAP mode. The device will now look for a CAPsMAN server (total 10 seconds).
- Or Keep holding the button for 5 more seconds until LED turns off, then release it to make the RouterBOARD look for Netinstall servers (total 15 seconds).

Regardless of the above option used, the system will load the backup RouterBOOT loader if the button is pressed before power is applied to the device. Useful for RouterBOOT debugging and recovery.

## Accessories

Package includes the following accessories that come with the device:

- EU Switching Power Supply 24 V ⎓ 1,2 A.
- Gigabit PoE injector.
- K-27 DIN rail bracket mounting set.
- Hose clamp 40/60 w2 A2 9 mm.
See the [MikroTik wired interface compatibility](./docs/wired-connections/mikrotik-wired-interface-compatibility/) table for supported SFP modules.

## MiniPCIe slot usage

This NetMetal ax version does not have a modem installed. To install the module you will need to remove the upper cover and open bottom cover (see [Removing upper and bottom covers](./hardware/netmetal-ax/#removing-upper-and-bottom-covers)). Installing a miniPCIe module should be done by a qualified person, please follow safety precautions when handling electrical equipment:

- Use a wrist grounding strap when unpacking and working with electrical components to avoid electrical discharge (ESD) damage.
- Use a screwdriver to remove the four screws.

![NetMetal ac² with the top cover lifted and arrows at the four screws to remove](/img/3d63a4287bb06b8b.webp)

- Remove the top cover by lifting it.
- Locate the miniPCIe slot on the PCB and remove two factory attached screws.

![NetMetal ac² board with the miniPCIe slot marked by an arrow](/img/d6c2929801f06cb6.webp)

- Attach provided a thick thermal pad to the card, and install the card into miniPCIe slot so that the thermal pad is between PCB and card.
- Secure the card in place using previously removed two screws.
- Attach the grey uFL connector to the MAIN antenna connector of the modem, attach the black cable to the secondary (or AUX) connector.
- Attach a thinner thermal pad to the top of the card.

![NetMetal ac² housing with two cable holes marked for SMA connectors](/img/5c2c2beff2ec1921.webp)

- Drill holes for SMA connectors.
- Guide through the card cables.
- Reassemble.

When assembling make sure the rubber sealing is placed firmly around the case for equal spread to prevent water contamination. Case screw torque 2,5 Nm.
When mounting the antenna for the installed card, please make sure to keep them separate at a good distance from Wireless antennas.

## Antenna usage

Antenna Installation. WARNING: It is the installer's responsibility to ensure that when using the authorized antennas in the United States (or where FCC rules apply); only those antennas certified with the product are used. The use of any antenna other than those certified with the product is expressly forbidden in accordance with FCC rules CFR47 part 15.204. The installer should configure the output power level of antennas, according to country regulations and per antenna type. Professional installation is required for equipment with connectors to ensure compliance with health and safety issues.
LIST OF APPROVED 2GHz ANTENNAS:

- 5 dBi Dipole ACOMNIRPSMA
LIST OF APPROVED 5GHz ANTENNAS:

- 30 dBi Parabolic dish MTAD-5G-30D3
- 19 dBi Sector MTAS-5G-19D120
Antennas of the same type and lower gain than those listed above may be used in compliance with certification.
More information on the WiFi interface: [WiFi](./docs/wireless/wifi/)

## Specifications

| Parameters | Description |
| --- | --- |
| **Product Code** | L23UGSR-5HaxD2HaxD-NM |
| **Architecture** | ARM 32-bit |
| **CPU** | IPQ-5010, 2 core, 800 MHz |
| **RAM** | 256 MB |
| **Storage** | 128 MB, NAND |
| **Operating System** | RouterOS v7 (license level 4) |
| **Wireless 2.4 GHz** | 802.11b/g/n/ax, 2 chains, 574 Mbit/s |
| **Wireless 5 GHz** | 802.11a/n/ac/ax, 2 chains, 2400 Mbit/s |
| **Antenna** | 2 × RP-SMA female, antennas not included |
| **10/100/1000 Ethernet ports** | 1 |
| **SFP ports** | 1 (2.5G supported) |
| **USB port** | 1 × USB type-A |
| **SIM slots** | 1 × Nano SIM |
| **miniPCIe slots** | 1 |
| **Number of DC inputs** | 2 (DC jack, PoE-in) |
| **PoE-in** | Passive PoE, 18-28 V |
| **DC jack input voltage** | 12-28 V |
| **Max power consumption** | 25 W |
| **Max power consumption without attachments** | 12 W |
| **Cooling type** | Passive |
| **Dimensions** | 143 × 247 × 48 mm |
| **Operating temperature** | -40 °C to +70 °C |
| **MTBF** | Approximately 200,000 hours at 25 °C |
| **Certification** | CE, FCC, IC, EAC, ROHS |
| **IP rating** | IP66 |

For more information about this product, specifications, pictures, downloads and test results please visit our web page: https://mikrotik.com/product/netmetal_ax

## Operating system support

The device supports RouterOS v7 and above. The specific factory-installed version is listed in `/system resource`. Other operating systems have not been tested.
