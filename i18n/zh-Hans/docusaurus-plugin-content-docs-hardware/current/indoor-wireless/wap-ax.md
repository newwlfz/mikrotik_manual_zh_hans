---
title: "wAP ax"
slug: /wap-ax
source: https://manual.mikrotik.com/hardware/wap-ax
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T17:30:54.211Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/wap-ax-518f9d27fdccdfca622786615b06097b.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![wAP ax](/img/54d372412bde265a.jpg)

## [wAP ax](https://mikrotik.com/product/wap_ax) (wAPG-5HaxD2HaxD)

wAP ax 为您的乡村度假屋或任何其他严苛环境（例如乡村加油站或公交站）带来快速可靠的 Wi-Fi 6。完整规格和宣传册请参阅 [wAP ax 产品页面](https://mikrotik.com/product/wap_ax)。

## 安全警告 {#safety-warnings}

- 在操作任何 MikroTik 设备之前，请了解电路相关的危险，并熟悉预防事故的常规做法。安装人员应熟悉网络结构、术语和概念。
- 仅使用制造商批准且可在本产品原包装中找到的电源和配件。
- 本设备应由经过培训且合格的人员按照本安装说明进行安装。安装人员负责确保设备安装符合当地和国家电气规范。请勿尝试拆卸、维修或改装设备。
- 本产品设计用于室外杆上安装，但也可在室内安装。开始安装前请仔细阅读安装说明。未使用正确的硬件和配置或未遵循正确的操作步骤，可能导致人员危险和系统损坏。
- 因设备使用不当，无法保证不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 电源插座应安装在设备附近，且应便于触及。
- 设备故障时，请断开其电源。最快的方法是从电源插座上拔下电源适配器。
- 为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如放入指定区域。请熟悉将设备正确运送至当地指定收集点的相关流程。
- 本产品为 A 类产品。在家庭环境中，本产品可能产生无线电干扰，此时用户可能需要采取适当措施。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

- 确保你的 ISP 允许更换硬件并自动分配 IP 地址；
- 打开底部盖板；
- 使用以太网线将设备连接到随附 PoE 注入器的 *“data+power”* 端；
- 将 PoE 注入器的数据端连接到计算机；
- 将电源适配器连接到 PoE 注入器；
- 打开计算机上的网络连接部分，找到名为“*MikroTik-...*”的无线网络，然后连接到该网络（查看标签上的无线密码）；
- 应通过无线网络使用移动应用进行配置，也可以使用 **WinBox** 配置工具 https://mt.lv/winbox。下载并打开 **WinBox**，然后选择 **Neighbors** 选项卡查找设备；
- 选择 MAC 地址。用户名为“**admin**”，无密码（某些型号请查看标签上的用户名和无线密码）；
- 要手动更新设备，请访问 mikrotik.com，选择你的型号，并在“Downloads”部分查找所需的软件包；
- 将下载的软件包上传到 **WinBox** 的 **Files** 菜单，然后重启设备。将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 在 **QuickSet** 菜单中设置以下内容：选择所在国家/地区，以应用国家/地区法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## 安装 {#mounting}

该设备可以安装在墙壁、天花板或立杆上，也可以放置在包装内附带的 MikroTik 支架中。包装内包含带说明的钻孔模板，用于协助安装以太网线缆并将其固定到天花板或墙壁上。包装内还包含一个用于放在吊顶天花板另一侧的钢制支架，以及两颗螺钉和墙锚。可以使用尼龙扎带或钢制卡箍将设备固定到立杆上。
安全螺钉可防止底盖被打开。随附一颗 Torx T20 安全螺钉供选择使用，并附带一把 L 形扳手。更换螺钉的详细说明在包装内。

安装和使用该设备时，辐射器与身体之间应保持至少 31 cm 的距离。

**安装到桅杆或立杆上：**

![RBFTC11 pole mounting diagram with numbered steps 1 to 6 for bracket, clamps and lid](/img/b21639053eb61552.webp)

**使用电工胶带增大材料之间的摩擦力。**

- Mount plastic tie straps to steel brackets guiding them through holes.
- Mount bracket to the device.
- Secure them with a screw.
- Mount and align the device on the pole or mast.
- Guide Ethernet cable through the opening and connect to the Ethernet port.
- Close bottom latch and secure with a screw.
- It's recommended to secure the Ethernet cable to the pole using zip ties, with a distance from the device of approximately 30 cm.

![wAP 60G wall mounting diagram with numbered steps 1 to 8 for bracket, screws, cable and lid](/img/42ebcb18fdb0e686.webp)

**Mounting unit on the wall:**

- Use included a template to mark spots for drilling holes. And if needed for Ethernet cable. Align accordingly, it will depend on how the device will be mounted finally.
- Insert dowels if needed, depends on wall structure and material.
- Place included a steel bracket on the wall.
- Use screws to secure it in the place.
- Extend your Ethernet cable through the opening and connect to the Ethernet port.
- Mount the device on the steel bracket
- Secure it in place with the screw.
- Close bottom latch.

## Mounting on the ceiling

![wAP 60G ceiling mounting diagram with numbered steps for the bracket and screws](/img/35cd19164cabfd89.webp)

A Special bracket is included in the package to mount on the drop ceiling. As it consists of two parts, to be attached on both sides of the ceiling tile.

- Use the template to mark spots for holes.
- Place both mounting brackets on the spot.
- Secure them together using screws.
- Continue assembling in the same manner if mounting on the wall.

- Extend your Ethernet cable through the opening and connect to the Ethernet port.
- Mount the device on the steel bracket.
- Secure it in place with the screw.
- Close bottom latch.

## Bottom Lid

- The bottom lid is secured in place with the captive screw.
- Use the Philips PH2 screwdriver to unscrew it, but do not remove the screw completely.

![Bottom lid of the device with the retaining screw](/img/b67c9df3c35b1165.webp)

- Pull the cover in the opposite direction from the device to remove it.

![wAP ac with a red arrow showing the bottom lid sliding off the case](/img/23a475b4789e443e.webp)

- Reassemble.

## Powering

The device accepts power from the power jack or from the Ethernet port, both provided in the package:

- Direct-input power jack (5.5 mm outside and 2 mm inside, female, pin positive plug) accepts 12-57 V ⎓ DC;
- Ethernet port accepts 802.3af/at PoE 18-57 V ⎓ DC.

The power consumption under maximum load can reach 9 W. Please attach ground (earth) wire to the screw under the bottom lid.

### Connecting to a PoE Adapter

- Connect the Ethernet cable from the device to the PoE+DATA port of the PoE adapter;
- Connect an Ethernet cable from your local network (LAN) to the PoE adapter;
- Connect the power cord to the adapter, and then plug the power cord into a power outlet.
The grounding screw is located under the bottom lid:

![wAP ac grounding screw and washer above the grounding point under the bottom lid](/img/e459e23d5228cdb3.webp)

## Extension slots and ports

- 2 individual 10/100/1000 Gigabit Ethernet ports, supporting automatic cross/straight cable correction (Auto MDI/X), so you can use either straight or cross-over cables for connecting to other network devices.

## Configuration

Select the "Check for updates" button and update RouterOS to the latest version to ensure the best performance and stability.

- Internet connection configuration https://mt.lv/configuration;
- Upgrade options for the RouterOS software https://mt.lv/upgrade;
RouterOS includes many configuration options in addition to what is described in this document. We suggest visiting the RouterOS documentation page to get yourself accustomed to the possibilities: https://mt.lv/help In case IP connection is not available, the WinBox tool (https://mt.lv/winbox) can be used to connect to the MAC address of the device from the LAN side (all access is blocked from the internet port by default). It is possible to boot the device from a network, for reinstalling RouterOS using the Netinstall utility for recovery purposes. This can be done from the first Ethernet port.

## Buttons and jumpers

The reset button has three functions:

- Hold this button during boot time until the green LED light starts flashing, release the button to reset RouterOS configuration.
- Keep holding the reset button until the LED turns solid, then release it to enable CAP mode. The device will then start searching for a CAPsMAN server.
- To reinstall RouterOS using the [Netinstall](./docs/tags/netinstall/) utility, enter the device into BOOTP mode. Two booter options are available: the **Regular Booter** and the **Backup Booter**. It is recommended to verify both options in case one does not work.
  - **Regular Booter:** To enter etherboot mode, press the **Reset** button after powering on the device and waiting 1–2 seconds.
  - **Backup Booter:** Power off the device. Press and hold the **Reset** button, then power on the device. Wait for the **LED** sequence (blinking → steady → off), then release the button. The device will boot into **BOOTP** mode, ready for RouterOS reinstallation with **Netinstall**. Depending on the model, this may be indicated by the **USR, USER, System**, or **ACT** LED, or by the SFP port LED.

Regardless of the above option used, the system will load the backup RouterBOOT loader if the button is pressed before power is applied to the device. Useful for RouterBOOT debugging and recovery.

## Specifications

| Parameter | Value |
| --- | --- |
| **Product code** | wAPG-5HaxD2HaxD |
| **Architecture** | ARM 32bit |
| **CPU** | IPQ-5010, 2 cores, 800 MHz |
| **Operating system** | RouterOS, license 4 |
| **RAM** | 256 MB |
| **Storage** | 128 MB NAND |
| **MTBF** | Approximately 100'000 hours at 25 °C |
| **Wi-Fi speed** | AX3000 |
| **Wireless 2.4 GHz** | 802.11b/g/n/ax, 2x2, 6.9 dBi, Wi-Fi 6, 574 Mbit/s |
| **Wireless 5 GHz** | 802.11a/n/ac/ax, 2x2, 7 dBi, Wi-Fi 6, 2400 Mbit/s |
| **Ethernet** | 2 × 1G |
| **DC inputs** | 2 (DC jack, PoE-IN) |
| **DC jack input voltage** | 12-57 V |
| **PoE in** | 802.3af/at |
| **PoE in voltage** | 18-57 V |
| **Max power consumption** | 9 W |
| **Max power consumption without attachments** | 9 W |
| **Cooling type** | Passive |
| **Operating temperature** | -40 °C to +70 °C |
| **IP rating** | IP54 |
| **CPU temperature monitor** | Yes |
| **PCB temperature monitor** | Yes |
| **Voltage monitor** | Yes |
| **Certification** | CE, FCC, IC, EAC, ROHS |

For more information about this product, specifications and pictures please visit our web page: https://mikrotik.com/product/wap_ax

## Operating system support

The device supports RouterOS v7 and above. The specific factory-installed version is listed in `/system resource`. Other operating systems have not been tested.

## Safety notice

To avoid pollution of the environment, please separate the device from household waste and dispose of it in a safe manner, such as in designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.

## MikroTik mobile app

Use the MikroTik smartphone app to configure your router in the field, or to apply the most basic initial settings for your MikroTik home access point.

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- Scan the QR code and choose your preferred OS.
- Install and open the application.
- Select **Connect** to establish a connection to your device through a wireless network. Check the wireless passwords on the sticker.
- The username is "**admin**" and there is no password (or, for some models, check user and wireless passwords on the sticker).
- Choose Quick Setup and the application will guide you through all basic configuration settings in a couple of easy steps.
- An advanced menu is available to fully configure all necessary settings.

## Accessories

The package includes the following accessories that come with the device:

![wAP ax accessories: power adapter, Gigabit PoE injector, desktop stand, K-52 fastening set, ceiling mount bracket, wAP mount, hose clamp](/img/a4537cde5d551f97.webp)
