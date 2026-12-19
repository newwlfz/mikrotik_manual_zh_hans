---
title: "LHG XL 5 ax"
slug: /lhg-xl-5-ax
source: https://manual.mikrotik.com/hardware/lhg-xl-5-ax
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T23:23:26.495Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![LHG XL 5 ax](/img/6f0f13a806cfc6a7.jpg)

## [LHG XL 5 ax](https://mikrotik.com/product/lhg_5_ax_xl) (LHG-5axD-XL)

具有现代 Wi-Fi 6 性能、坚固设计和极具竞争力的价格的长距离室外 CPE。提供两种型号（24.5 或 27 dBi），非常适合远距离点对点链路。此为 XL 27 dBi 版本。完整规格和宣传册请参阅 [LHG XL 5 ax 产品页面](https://mikrotik.com/product/lhg_5_ax_xl)。

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，应了解电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应按照所有国家法律法规进行处理。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计用于在室外立杆上安装。开始安装前，请仔细阅读安装说明。未使用正确的硬件和配置，或未遵循正确的操作步骤，可能对人员造成危险并损坏系统。
- 仅使用制造商认可且可在本产品原包装中找到的电源和附件。
- 将系统连接到电源之前，请阅读安装说明。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家的法规，包括在合法的频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

- To avoid pollution of the environment, please separate the device from household waste and dispose of it in a safe manner, such as in designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.

## Assembly and Mounting

- Attach the two legs to the LHG case.
![LHG-5axD front with numbered arrows at the legs and the case](/img/d58c3d73abedbf96.webp)
- Snap the assembled LHG unit to the grid in the appropriate locations.
- Fix the legs in place with two self-thread screws (Use Phillips screwdriver PH2).
![LHG-5axD leg socket with a red arrow at the attachment point](/img/4333f6bb76f982d7.webp)

The device is designed to be mounted on the pole using zip ties or steel clamps as shown in the picture. The clamping diameter with provided steel clamps is 35 – 70 mm.

![LHG-5axD on a pole with two clamps, numbered arrows at the device, the pole and the clamps](/img/e29801f908debc24.webp)

- Guide provided steel clamps through the unit.
- Attach the device to the pole.
- Align and tighten the clamps to secure the device.Optional: If required, before mounting the unit, you can insert the included 5-degree adjustment adapter into the top or bottom slot where the mounting ring is inserted. This will create an additional upward or downward angle when the unit is tightened to a vertical pole.

![LHG-5axD mounting ring slot where the adapter is inserted, top or bottom](/img/0aaffeda7585ef66.webp)

The device includes a grounding connection (marked ⏚) which you should connect to the grounding installation of the tower or building where the device will be used. This is to substantially reduce the risk of ESD and lightning damage.
Warning! This equipment should be installed and operated with a minimum distance of 40 cm between the device and your body. The operation of this equipment in the residential environment could cause radio interference.

Connect the Ethernet cable to the Ethernet port located under the door and guide through the leg as shown in the picture:

![LHG-5axD rear with the cable running under the door and through the leg](/img/6a72f386ce5fdaa5.webp)

Additional mounting brackets can be purchased separately:

LHG mount

![LHG mount bracket with U bolt, nuts and screws](/img/89ac01f14397f7f4.webp)

solidMOUNT

![solidMOUNT bracket with U bolt, screws and hex key](/img/5b3e2f6bc7ad89e2.webp)

## Quickstart

- Connect the device to the included PoE injector with an Ethernet cable to the data+power end;
- Connect the data end of the PoE injector to the computer;
- Connect the power adapter to the PoE injector;
- Configure your device using a web browser through **WebFig** or the **WinBox** tool at https://mt.lv/winbox. **Multiple configuration methods are available to ensure accessibility;**
- Access **WebFig** by opening http://192.168.88.1, and for **WinBox**, download the tool, navigate to the **Neighbors** tab, and click on the MAC address. The username is "**admin**" with no password (or, for some models, check user and wireless passwords on the sticker);
- For a manual update of the device, visit mikrotik.com, select your model, and locate the required packages in the "Downloads" section;
- Upload downloaded packages to the **WebFig** or **WinBox** "**Files**" menu and reboot the device;
- Updating your RouterOS software to the latest version will ensure the best performance, stability, and security updates;
- In the "Quick Set" menu set up the following: Choose your country, to apply country regulation settings;
- Set up your wireless network password in the left field;
- Set up your router password in the bottom field.

## Powering

The device accepts powering only from Passive PoE injectors.
PoE in input Voltage: 12-28 V.

## Extension slots and ports

- One Ethernet port, supporting automatic cross/straight cable correction (Auto MDI/X), so you can use either straight or cross-over cables for connecting to other network devices.
- One integrated wireless device with a built-in grid antenna.

## Buttons and jumpers

The reset button has three functions:

- Reset RouterOS configuration - Hold the button during boot until the USR LED light starts flashing, then release it to reset the configuration (about 5 seconds).
- Enable CAP mode. Keep holding for 5 more seconds (total 10 seconds) until the USR LED turns solid, then release to turn on CAP mode. The device will now search for a CAPsMAN server.
- Reinstall RouterOS using Netinstall (BOOTP mode). Two types of booters are available:Regular booter - Power on the device, wait 1-2 seconds, then press and hold the Reset button. Wait until the USR LED is blinking and then turns solid ON. When the USR LED turns OFF, release the Reset button - the device will enter BOOTP mode.
- Backup booter - Power off the device, press and hold the Reset button, then power it on. Wait until the USR LED is blinking and then turns solid ON. When the USR LED turns OFF, release the Reset button - the device will enter BOOTP mode using the backup booter.
Regardless of the above option used, the system will load the backup RouterBOOT loader if the button is pressed before power is applied to the device. Useful for RouterBOOT debugging and recovery.

## Operating system support

The device supports RouterOS v7 and above. The specific factory-installed version is listed in `/system resource`. Other operating systems have not been tested.
