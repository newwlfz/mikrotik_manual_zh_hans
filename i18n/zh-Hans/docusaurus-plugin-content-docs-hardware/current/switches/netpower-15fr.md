---
title: "netPower 15FR"
slug: /netpower-15fr
source: https://manual.mikrotik.com/hardware/netpower-15fr
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T22:55:06.597Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![netPower 15FR](/img/03a37f2706750d4a.jpg)

## netPower 15FR (CRS318-1Fi-15Fr-2S-OUT)

NetPower 是一款防风雨交换机，可使用来自所连接设备的备份 PoE。完整规格和宣传册请参阅 [netPower 15FR 产品页面](https://mikrotik.com/product/crs318_1fi_15fr_2s_out)。

## 安全警告 {#safety-warnings}

在操作任何设备之前，请了解与电路相关的危险，并熟悉防止事故的标准做法。
本产品报废后的最终处置应遵守所有国家法律法规。
设备的安装必须符合当地和国家电气规范。
本产品设计为安装在户外的立杆上。开始安装前，请仔细阅读安装说明。如果未使用正确的硬件和配置，或未遵循正确的操作步骤，可能会对人员造成危险并损坏系统。
仅使用制造商批准且可在本产品原包装中找到的电源和附件。
在将系统连接到电源之前，请阅读安装说明。
无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，并自行承担操作风险！
如果设备发生故障，请断开其电源。最快的方法是从电源插座中拔出电源插头。
客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 设备必须由专业人员安装。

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

![Front panel of the netPower 15FR with numbered callouts at the power, Ethernet and SFP+ ports](/img/813863389dee2096.webp)

- 直流电源接口 18 – 57 V。
- 指示设备电源状态的 LED。
- 复位按钮。
- 快速以太网 100Mbit/s，15 个以太网端口，支持 PoE 输入。
- 快速以太网 100Mbit/s，1 个以太网端口，提供 PoE 输出。
- PoE 输出以太网端口的 LED 指示灯。
- 2 个 1G SFP 端口。
- 指示 SFP 端口活动的 LED。
- 指示 SFP 端口速率的 LED。

## 配置 {#configuration}

RouterOS 和 SwOS 的完整文档位于：https://mt.lv/help。可以在网页浏览器中使用 WebFig，或使用“WinBox”配置工具（https://mt.lv/winbox）配置设备。**提供多种配置方式，以确保可访问性。**
**要开始设置，请在网页浏览器中打开 http://192.168.88.1。如果 IP 地址不可用，请使用 WinBox，并选择“Neighbors”选项卡以查找设备。然后使用 MAC 地址连接。用户名为“admin”，没有密码（或者，对于某些型号，请查看标签上的用户密码和无线密码）。**
设备配备 RS-232 串口，默认设置为 115200 bit/s、8 个数据位、1 个停止位、无校验。为恢复目的，可以从网络重新安装设备，请参阅 Reset 按钮。

Marvell Prestera 交换芯片功能用户手册

该设备支持启动 RouterOS（用于完整的路由和交换功能）或 SwOS（仅用于交换操作）。设备默认启动进入 RouterOS，但可以按如下方式切换到另一操作系统：

- 从 SwOS：进入 System 菜单，然后单击页面底部的 Boot RouterOS 按钮。
- 从 RouterOS：打开 System → RouterBOARD → Settings 并选择 Boot OS。
也可以使用串口控制台菜单选择操作系统并配置其他启动选项。

## 供电 {#powering}

设备可通过以下方式供电：

以太网端口支持无源 PoE 36-57 V DC ⎓。
直连电源插孔（外径 5.5 mm、内径 2 mm，母头，中心正极插头）支持 18-57 V DC⎓。
使用随附的 DC 插头连接电源：

![netPower 15FR DC plug with numbered callouts at the screw terminals and the plug barrel](/img/8a9e0f35a932a131.webp)

- DC 插头 2.1x5.5x12 mm 转 2 针螺钉接线端子。
- 将电源线连接到两个引脚，并拧紧螺钉将其固定。
- 将 DC 插头连接到设备。
最大负载下功耗可达 10 W，带附件时为 28 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 PoE+DATA 端口。
- 将本地网络 (LAN) 的以太网线连接到 PoE 适配器。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 电源输出 {#power-output}

设备支持通过一个以琥珀色标记的以太网端口提供被动式 PoE。可以为支持通过以太网供电的 MikroTik 设备供电。PoE 端口输出的功率取决于输入到该设备的电源。

## 底部盖板 {#bottom-lid}

- 底盖由防脱螺钉固定到位，可用手拧松，但不要将螺钉完全拆下。
- 朝箭头方向拉动盖板。
![netPower 15FR 底盖，带有标注锁定螺钉和盖板方向的编号箭头](/img/d760379f396d47bd.webp)
- 提起盖板以露出以太网端口。

## 安装 {#mounting}

The device can be mounted in several ways: pole, wall, or ceiling. The package also includes a drill hole template with detailed mounting instructions, to help you with the drill hole marking. The device has eight mounting points for versatility use zip ties or steel clamps for mounting on the pole.

![netFiber 9 back with arrows at the mounting points and an UP marking](/img/de8b99d10b70fea7.webp)

When mounting outdoors, please ensure that any cable openings are directed downwards. We recommend using the POE injector and proper grounding with Cat6 shielded cable. **Mounting points:**

- There are eight mounting points on the back of this device. Choose the most relevant ones.
- Middle points are designed for mounting on the mast, there are curves on the case for slim fitment.
 It's recommended to secure Ethernet cable to the pole using zip ties. With the distance from the device approximately 30 cm. The device must be mounted by UP arrow facing upwards. The installation infrastructure (towers and masts), as well as the router itself, must be properly grounded. The device includes a grounding wire attachment screw on the backside.

- Attach your grounding wire to the grounding screw.
- Attach the other end of the grounding wire to the grounded mast.
Mounting and configuration of this device should be performed by a qualified person.

**Mounting on the mast or pole:**

![Device mounted on a pole with a steel clamp, UP arrow marked a and an enlarged strap detail marked b](/img/e33f5b41272d3d15.webp)

- Insert provided steel clamps into mounting spots.
- Attach the unit to the mast.
- Align the device and secure it by tightening steel clamps with a PH2 screwdriver.
- Guide Ethernet cables through the opening and connect to the Ethernet ports.
- Close bottom latch and secure with a screw.

**A – Always make sure to place the unit in an upwards position.** ***B - It's recommended to use electrical tape to increase friction between materials.*** **Mounting unit on the wall:**

- Use included a template to mark spots for drilling holes. Align accordingly, it will depend on how the device will be mounted finally.
- Insert dowels if needed, depends on wall structure and material.
![netFiber 9 wall mounting with numbered callouts for drill holes, dowels, screws and the open cover](/img/354cbf4b00970aa0.webp)
- Insert screws and screw them by leaving approximately 1 cm out.
- Attach the unit to the position.
- Use screw holes under the bottom cover and tighten to secure in place. Extend your Ethernet cables through the openings and connect to Ethernet ports.
- Close bottom latch.

Carefully check the wall for electric cables before drilling mounting holes.

## Buttons and jumpers

The RouterBOOT reset button has the following functions. Press the button and apply the power, then:

- Release the button when green LED starts flashing, to reset RouterOS configuration to defaults.
- Release the button when the LED turns solid green to clear all configuration and defaults.
- Release the button after LED is no longer lit (~20 seconds) to cause the device to look for Netinstall servers (required for reinstalling RouterOS over the network).
Regardless of the above option used, the system will load the backup RouterBOOT loader if the button is pressed before power is applied to the device. Useful for RouterBOOT debugging and recovery.

## Accessories

The package includes the following accessories that come with the device:

![netPower 15FR accessories: Hose clamp 1, Hose clamp 2, K-66 fastening set and DC to Terminal block adapter](/img/b83a1fe38e611a2b.webp)

## Operating system support

The device supports RouterOS v7 and above. The specific factory-installed version is listed in `/system resource`. Other operating systems have not been tested.

To avoid pollution of the environment, please separate the device from household waste and dispose of it in a safe manner, such as in designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.

## Federal Communication Commission Interference Statement

This equipment has been tested and found to comply with the limits for a Class A digital device, pursuant to Part 15 of the FCC Rules. These limits are designed to provide reasonable protection against harmful interference in a commercial installation.

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

This equipment generates, uses, and can radiate radio frequency energy and, if not installed and used in accordance with the instruction manual, may cause harmful interference to radio communications. Operation of this equipment in a residential area is likely to cause harmful interference in which case the user will be required to correct the interference at his own expense

FCC Caution: Any changes or modifications not expressly approved by the party responsible for compliance could void the user’s authority to operate this equipment.

This device complies with Part 15 of the FCC Rules. Operation is subject to the following two conditions: (1) This device may not cause harmful interference, and (2) this device must accept any interference received, including interference that may cause undesired operation.

Note: This unit was tested with shielded cables on the peripheral devices. Shielded cables must be used with the unit to ensure compliance.

## Innovation, Science and Economic Development Canada

This device contains license-exempt transmitter(s)/receiver(s) that comply with Innovation, Science, and Economic Development Canada’s license-exempt RSS(s). Operation is subject to the following two conditions: (1) This device may not cause interference. (2) This device must accept any interference, including interference that may cause undesired operation of the device.

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes : 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

This Class A digital apparatus complies with Canadian ICES-003.

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

## UKCA marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## Eurasian Conformity Mark

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

Изготовитель: MikroTikls SIA, Aizkraukles iela 23, Riga, LV-1006, Латвия, support@mikrotik.com. Сделано в Китае, Латвии или Литве. Cм. на упаковке.

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

La operacion de este equipo esta sujeta a las siguientes dos condiciones:

- Es posible que este equipo o dispositivo no cause interferencia perjudicial y.
- Este equipo debe aceptar cualquier interferencia, incluyendo la que pueda causar su operacion no deseada.
Fabricante: MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia.

País De Origen: Letonia; Lituania; China (Republica Popular); Estados Unidos De America; Mexico.

Por favor contacte a su distribuidor local para preguntas regionales específicas. La lista de importadores se puede encontrar en nuestra página de inicio – https://mikrotik.com/buy/latinamerica/mexico.

## CE Declaration of Conformity

Manufacturer: MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039.

The full text of the EU Declaration of Conformity is available at the following internet address: https://mikrotik.com/products
