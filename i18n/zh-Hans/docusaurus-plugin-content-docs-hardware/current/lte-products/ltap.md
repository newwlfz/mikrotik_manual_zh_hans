---
title: "LtAP"
slug: /ltap
source: https://manual.mikrotik.com/hardware/ltap
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T20:57:25.311Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

## [LtAP](https://mikrotik.com/product/ltap) (RBLtAP-2HnD)

LtAP 是一款无线接入点，配备三个 SIM 卡槽，用于蜂窝数据调制解调器。

## 安全警告 {#safety-warnings}

- 在处理任何设备之前，请了解电路相关的危险，并熟悉预防事故的标准规范。
- 在将系统连接到电源之前，请阅读安装说明。
- 本设备应由经过培训的合格人员按照这些安装说明进行安装。安装人员负责向当地主管部门/检查部门取得安装结构完整性所需的任何当地或国家安全检查。
- 在任何墙面上安装接入点的所有安装方式均须获得当地管辖部门的认可。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品适用于户外杆上安装，也可在室内安装。开始安装前，请仔细阅读安装说明。未使用正确的硬件和配置，或未遵循正确的操作步骤，可能导致人员危险和系统损坏。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，风险自负。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。该 MikroTik 设备的安装和操作位置与人体、职业用户或公众的距离不得小于 120 厘米。

## 快速入门 {#quickstart}

按照以下快速步骤设置设备：

- 拧下两颗螺钉并取下挡板，以便访问所有端口。有关插槽的使用方法，请参阅（链接）（可选）。
- 将 SIM 卡插入插槽（可选）（请参阅（链接））。
- 连接 GPS 天线（可选）。
- 将设备安装到所需位置，请参阅相应段落。
- 选择供电方案，可能的选项请参阅相关章节。
- 下载 WinBox 配置工具 https://mt.lv/winbox。未设置默认 IP 地址，用户名为 **admin**，没有密码（某些型号请查看贴纸上的用户密码和无线密码），使用 Neighbors 选项卡并通过 MAC 地址连接；
- 应点击“Check for updates”按钮，将 RouterOS 软件更新到最新版本，以确保最佳性能和稳定性。
- 在随后加载的屏幕中选择所在国家/地区以应用国家法规设置，并设置密码。
- 根据使用类型，将 *Installation* 设置为室内或室外。
- *产品的核心功能需要以下 RouterOS “npk” 软件包：gps、system。

## 扩展槽和端口 {#extension-slots-and-ports}

![LtAP kit with the connector panel open, showing DC jack, USB, Ethernet, serial and SIM slots](/img/30e4f8523c74a8b6.jpg)

- 内置 2 GHz 无线接入点模块，支持 AP/station/bridge/p2p 模式。板载内置 PIF 天线，并提供用于外接天线的 MMCX 接口（可通过软件选择）。
- 两个 miniPCIe 插槽和三个 SIM 插槽。
- 内置 GPS 模块，配有外部 SMA 接口。支持 GPS、GLONASS、BeiDou、Galileo。
- 千兆以太网端口，支持自动纠正交叉线/直通线（Auto MDI/X）。连接其他网络设备时，可使用直通线或交叉线。以太网端口接受来自无源 PoE 注入器的 12-30 V DC 供电。
- 一个 DB9 RS232 串口，用于串口控制台访问。配置为 115200 bit/s、8 个数据位、1 个停止位、无校验。
- 一个 USB 2.0 端口，用于存储设备或蜂窝调制解调器。

## 安装 {#mounting}

- 可以使用提供的四颗螺钉和机身上的四个孔位将设备固定在墙上。
- 端口由一个小门保护，该门通过两颗螺钉固定。移开该门即可访问以太网端口、天线连接器、SIM 插槽等。
- 该门为所有可用端口预留了可敲落开口，因此可以引导所有必要的线缆通过，但只需敲开实际使用的开口。
- 机身上提供了多个外置天线位置，请使用合适尺寸的钻头将其打开。操作时务必小心，并测量所选天线的尺寸，确保安装后不会接触内部 PCB 板。

![LtAP LR8 LTE kit bottom lid and mounting plate with numbered screw positions](/img/dc0a3d4ff60b80cb.webp)

该设备可在室内和室外使用。防护等级为 IP54。
如果打算在室外安装，请确保所有线缆开口朝下。设备的安装方向由机身上向上的箭头标示。使用 PoE 注入器并做好正确接地。建议使用 Cat6 屏蔽线缆。
警告！本设备安装和操作时，设备与人体之间应保持至少 30 cm 的距离。在住宅环境中操作本设备可能会造成无线电干扰。

## 配置 {#configuration}

选择 “Check for updates” 按钮，将 RouterOS 软件更新至最新版本，以确保最佳性能和稳定性。除本文档所述内容外，RouterOS 还包含许多配置选项。建议从此处开始熟悉各种功能：https://mt.lv/help 如果无法进行 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自 Internet 端口的所有访问均被阻止）。出于恢复目的，可以从网络引导设备，请参阅相关章节。

## GPS

 内置 GPS 模块需要使用外置天线（SMA 接头已安装在设备门后方）。有关如何拆卸设备门，请参阅相应章节。
**注意**：GPS 使用有源天线，仅可在设备关闭时连接或断开天线！

**支持 - GPS、GLONASS、BeiDou、Galileo）。**
确保设备上已安装 GPS 软件包。使用以下命令检查：/system package print。如果尚未安装，请根据 RouterOS 版本从下载页面下载额外软件包，并将 GPS 软件包拖入 Files 菜单进行安装。启用 GPS 后即可开始使用：

- 启用：`/system gps set enable=yes`；
- 将天线设置为 external：`/system gps set gps-antenna-select=external`；
- 检查配置：`/system gps print`。
配置信息：[GPS 手册，基本示例](./docs/mobile-networking/gps/#basic-examples)

## 供电 {#powering}

- Direct-input power jack (5.5 mm outside and 2 mm inside, female, pin positive plug) accepts 12-30 V DC ⎓ with provided 24 V, 1.2 A adapter.
- Ethernet port accepts passive Power over Ethernet 12-30 V DC ⎓ (compensate for the loss on cable, so more than 12 V recommended).
- The automotive connector can be used to power the device from regular 12/24 V ⎓ connections in automobiles and buses. The plug has four pins: bottom left (black) is the ground, bottom right is power in (red). The upper two (AUX) are reserved for future use.
The power consumption under maximum load can reach 12 W without attachments. Attach ground (earth) wire to the screw under the door.

### Connecting to a PoE Adapter: (Not included)

- Connect the Ethernet cable from the device to the POE out port of the POE adapter.
- Connect an Ethernet cable from your LAN to the POE adapter.
- Connect the power cord to the adapter, and then plug the power cord into a power outlet.

## Front status LED behavior

- Solid Blue – the device is powered on.
- Solid Green – user-defined LED, can be configured in system settings.
- Solid Green – state of GPS module.
- Solid Green– the set of five green LED, shows the signal strength of the cellular network.

![LtAP LR8 LTE kit front LEDs: numbered power, user and location icons and signal strength LEDs 4](/img/1015646a55daf823.webp)

## miniPCIe slot

### SIM card connectivity

- MiniPCIe 1 (top slot) supports PCIe and USB 2.0 cards but is shared with the USB 2.0 type A port (can use either the USB port or miniPCIe slot at the same time). It can be used only for SIM slot #1.
- MiniPCIe 2 (bottom slot) supports only USB (2.0 and 3.0) miniPCIe modems (no PCIe support). Uses SIM slot #2 and SIM slot #3. By default uses SIM slot #2.
- USB 2.0 type A port (can only be used if miniPCIe 1 is not used).
- To use the top miniPCIe slot with a USB type miniPCIe card, switch the USB connections to the miniPCIe slot: /system routerboard usb set type=mini-PCIe This will disable the USB 2.0 port on the front of the unit.
- Insert the SIM card into the top slot by a chip on the SIM card facing down. Bottom slots – with the chip facing up.
 check if you are using the correct SIM slot. For the modem inserted in the bottom mini-pcie slot, you need to use either sim slot 2 or sim slot 3. And the used sim slot needs to be selected in RouterOS.
CLI command to select the sim slot: */system routerboard modem set sim-slot=2*

### Modem installation

This LtAP version is without a modem installed. In this case, an internal antenna is not connected.
Installing a miniPCIe module should be done by a qualified person, follow safety precautions when handling electrical equipment, the device supports two LR cards:

- Use a wrist grounding strap when unpacking and working with electrical components to avoid electrical discharge (ESD) damage;
- Remove six screws on the bottom of the case and lift off the top part of the case.
- Locate the miniPCIe slot and remove two factory attached screws;
- Attach provided a thick thermal pad to the card, and install the card into miniPCIe slot so that thermal pad is between PCB and card;
- The secure card in place using previously removed two screws;
- Connect internal antenna cables to your modem. Or guide your antenna cables through openings near the GPS connector and connect to the modem. Recommended using silicone rubber to secure connectors in place.
- Attach a thinner thermal pad to the top of the card;
- When using external antennas, connectors can be attached on the case sides, to make openings use a 6.5 mm drill bit, see section part 4;
- see the picture below for reference on how to place rubber seals for best water protection;
![Antenna connector with red rubber seal and white washer fitted through the case wall](/img/03bc306812c7acce.webp)
- Reassembly in backorder. Tightening torque for PCB screws 0.3 Nm, case cover/enclosure screws 0.5 Nm.
After you have reinserted the device into the case and secured it with the screws that were removed earlier, slide in the SIM cards from your mobile operator into the SIM slots, with the chips facing as shown on the port label. The slot accepts miniSIM (2FF). SIM slots 2 and 3 apply to the bottom miniPCIe slot and can be switched in RouterOS "/system routerboard sim" menu.

## Reset button

- Hold this button during boot time until LED light starts flashing, release the button to reset RouterOS configuration (total 5 seconds).
- Keep holding for 5 more seconds, LED turns solid, release now to turn on CAP mode. The device will now look for a CAPsMAN server (total 10 seconds).
- Or keep holding the button for 5 more seconds until LED turns off, then release it to make the RouterBOARD look for Netinstall servers (total 15 seconds).
Regardless of the above option used, the system will load the backup RouterBOOT loader if the button is pressed before power is applied to the device. Useful for RouterBOOT debugging and recovery.

## Accessories

Package includes accessories that come with the device:

- K-67 fastening set. Includes four screws 4x25 mm, four dowels 6x30 mm.
- Cable DC ⎓ (H4130-04PDB000R 3 mm 2x2P Housing) to (StripJacket 5 cm+WireEnd Strip/Tin 1 cm) 24 AWG (Black/Red/Blue/Orange) 0.35 m.
- EU/US Switching Power Supply 24 V, 1.2 A, 28.8 W, 86.8%, VI, DC ⎓ cable: 220 cm RA DC plug mod Hor CMC shorter plug.
- Elastic thermal pads - 25x40x3.5mm +30x45x1mm in Ziplock bag.

## Operating system support

The device supports RouterOS v7 and above. The specific factory-installed version is listed in `/system resource`. Other operating systems have not been tested.

## Specifications

For more information about this product, specifications, pictures, downloads, and test results visit our web page: https://mikrotik.com/product/ltap

## MikroTik mobile app

Use the MikroTik smartphone app to configure your router in the field, or to apply the most basic initial settings for your MikroTik home access point.

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- Scan QR code and choose your preferred OS.
- Install and open application.
- By default, the IP address and user name will be already entered.
- Select Connect to establish a connection to your device through a wireless network.
- Choose Quick setup and the application will guide you through all basic configuration settings in a couple of easy steps.
- An advanced menu is available to fully configure all necessary settings.

## Notice

- The Frequency band 5.470-5.725 GHz isn’t allowed for commercial use.
- In case WLAN devices work with different ranges than the above regulations, then a customized firmware version from the manufacturer/supplier is required to be applied to the end-user equipment and also prevent the end-user from reconfiguration.
- For Outdoor Usage: End-user requires approval/license from the NTRA.
- Datasheet for any device is available on the official manufacturer website.
- Products with the letters “EG” at the end of their serial number have their wireless frequency range limited to 2.400 – 2.4835 GHz, the TX power is limited to 20dBm (EIRP).
- Products with the letters “EG” at the end of their serial number have their wireless frequency range limited to 5.150 – 5.250 GHz, the TX power is limited to 23dBm (EIRP).
- Products with the letters “EG” at the end of their serial number have their wireless frequency range limited to 5.250 – 5.350 GHz, the TX power is limited to 20dBm (EIRP).

make sure the device has a lock package (firmware version from the manufacturer) which is required to be applied to the end-user equipment to prevent the end-user from reconfiguration. The product will be marked with country code “-EG”. This device needs to be upgraded to the latest version to ensure compliance with local authority regulations! It is the end users responsibility to follow local country regulations, including operation within legal frequency channels, output power, cabling requirements, and Dynamic Frequency Selection (DFS) requirements. All MikroTik radio devices must be professionally installed.

To avoid pollution of the environment, separate the device from household waste and dispose of it in a safe manner, such as in designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.

## Federal Communication Commission Interference Statement

| Model | FCCID |
| --- | --- |
| RBLtAP-2HnD | TV7LTAP2HND |

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

This equipment has been tested and found to comply with the limits for a Class B digital device, pursuant to Part 15 of the FCC Rules. These limits are designed to provide reasonable protection against harmful interference in a residential installation.
This equipment generates, uses, and can radiate radio frequency energy and, if not installed and used in accordance with the instructions, may cause harmful interference to radio communications. However, there is no guarantee that interference will not occur in a particular installation. If this equipment does cause harmful interference to radio or television reception, which can be determined by turning the equipment off and on, the user is encouraged to try to correct the interference by one of the following measures:

- Reorient or relocate the receiving antenna.
- Increase the separation between the equipment and receiver.
- Connect the equipment into an outlet on a circuit different from that to which the receiver is connected.
- Consult the dealer or an experienced radio/TV technician for help.
**FCC Caution:** Any changes or modifications not expressly approved by the party responsible for compliance could void the user's authority to operate this equipment.
This device complies with Part 15 of the FCC Rules. Operation is subject to the following two conditions: (1) This device may not cause harmful interference, and (2) this device must accept any interference received, including interference that may cause undesired operation. This device and its antenna must not be co-located or operation in conjunction with any other antenna or transmitter.

**IMPORTANT: Exposure to Radio Frequency Radiation.**
This equipment complies with the FCC RF radiation exposure limits set forth for an uncontrolled environment. This equipment should be installed and operated with a minimum distance of 30 cm between the radiator and any part of your body.
This enclosed device complies with 47CFR paragraph 15 C of the FCC rules and regulations. Operation is subject to the following two conditions: (1) this device may not cause harmful interference, and (2) this device must accept any interference received, including interference that may cause undesired operation.

*For use of CBRS bands, the CBSD Category of the final Host equipment will be dependent on the power settings and antenna gain used.*

## Innovation, Science and Economic Development Canada

| Model | FCCID |
| --- | --- |
| RBLtAP-2HnD | 7442A-LTAP2HND |

This device complies with Industry Canada's license-exempt RSS standard(s). Operation is subject to the following two conditions: (1) this device may not cause interference, and (2) this device must accept any interference, including interference that may cause undesired operation of the device.
Le présent appareil est conforme aux CNR d'Industrie Canada applicables aux appareils radio exempts de licence. L'exploitation est autorisée aux deux conditions suivantes: (1) l'appareil ne doit pas produire de brouillage, et (2) l'utilisateur de l'appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d'en compromettre le fonctionnement.

This Class B digital apparatus complies with Canadian ICES-003.

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

**IMPORTANT: Exposure to Radio Frequency Radiation.**
This equipment complies with the IC radiation exposure limits set forth for an uncontrolled environment. This equipment should be installed and operated with a minimum distance of 20 cm between the radiator and any part of your body.

## UKCA marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## Eurasian Conformity Mark

| Частотный диапазон | Мощность передатчика |
| --- | --- |
| 2412-2472 МГц | ≤100 мВт |

*Доступные частотные каналы могут различаться в зависимости от модели продукта и сертификации.

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

Изготовитель: MikroTikls SIA, Aizkraukles iela 23, Riga, LV-1006, Латвия, support@mikrotik.com. Сделано в Китае, Латвии или Литве. Cм. на упаковке.

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

Rango de frecuencia (potencia de salida máxima): 2412-2472 MHz (30 dBm). Los canales de frecuencia disponibles pueden variar según el modelo y la certificación del producto.

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

La operacion de este equipo esta sujeta a las siguientes dos condiciones:

- Es posible que este equipo o dispositivo no cause interferencia perjudicial y.
- Este equipo debe aceptar cualquier interferencia, incluyendo la que pueda causar su operacion no deseada.
Fabricante: MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia.

País De Origen: Letonia; Lituania; China (Republica Popular); Estados Unidos De America; Mexico.

Por favor contacte a su distribuidor local para preguntas regionales específicas. La lista de importadores se puede encontrar en nuestra página de inicio – https://mikrotik.com/buy/latinamerica/mexico.

## The National Commission for the State Regulation of Communications and Informatization by Ukraine

Виробник: MikroTikls SIA, Brivibas gatve 214i Рига, Латвія, LV1039.

Робоча частота (Максимальна вихідна потужність): 2412-2472 МГц (20 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

Manufacturer: MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039.

Hereby, Mikrotīkls SIA declares that the radio equipment type RBLtAP-2HnD is in compliance with Directive 2014/53/EU. The full text of the EU declaration of conformity is available at the following internet address: https://mikrotik.com/products

### Frequency bands terms of use

| Frequency range (for applicable models) | Channels used | Maximum Output Power (EIRP) | Restriction |
| --- | --- | --- | --- |
| 2412-2472 MHz | 1 - 13 | 20 dBm | Without any restriction to use in all EU Member States |

** It is the customer's responsibility to follow local country regulations, including operation within legal frequency channels, output power, cabling requirements, and Dynamic Frequency Selection (DFS) requirements. All MikroTik radio devices must be professionally installed!*
