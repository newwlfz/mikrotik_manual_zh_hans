---
title: "netPower Lite 7R"
slug: /netpower-lite-7r
source: https://manual.mikrotik.com/hardware/netpower-lite-7r
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T22:55:06.597Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![netPower Lite 7R](/img/1945924a38e9ce30.jpg)

一款带有千兆以太网和 10G SFP+ 端口的室外反向 PoE 交换机。完整规格和宣传册请参阅 [netPower Lite 7R 产品页面](https://mikrotik.com/product/netpower_lite_7r)。

## netPower Lite 7R (CSS610-1Gi-7R-2S+OUT)

## 安全警告 {#safety-warnings}

在进行任何设备操作之前，应了解电路相关的危险，并熟悉防止事故的标准做法。
本产品的最终处置应遵循所有国家法律和法规。
设备的安装必须符合当地和国家的电气规范。
本产品设计用于安装在户外的杆上。开始安装前，请仔细阅读安装说明。未使用正确的硬件和配置或未遵循正确的操作流程，可能导致人员处于危险境地并损坏系统。
仅使用制造商批准且可在本产品原包装中找到的电源和附件。
将系统连接到电源之前，请阅读安装说明。
我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，风险自负！
如果设备发生故障，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
客户有责任遵守当地国家的法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 设备必须由专业人员安装。

## 快速入门 {#quickstart}

- 从 https://mikrotik.com/download 下载最新版本的 SwitchOS 软件；
- 将计算机连接到其中一个以太网端口；
- 将设备连接到电源；
- 将计算机的 IP 地址设置为 192.168.88.2；
- 打开 Web 浏览器，默认管理 IP 地址为 192.168.88.1，用户名为 **admin**，无密码（或对于某些型号，请查看贴纸上的用户密码和无线密码）；
- 在 Upgrade 选项卡中通过 Web 浏览器上传文件，设备将在升级后重启；
- 设置密码以保护设备安全。

## 扩展槽和端口 {#extension-slots-and-ports}

- 千兆以太网，1 个 PoE-out 端口。
- 千兆以太网，8 个端口。
- 千兆以太网，7 个端口，Reverse PoE（PoE in）。
- 2 个 - 10G SFP+ 端口。

## 配置 {#configuration}

可通过 WinBox 工具发现设备：点击 Neighbors 列表即可。默认管理地址为 192.168.88.1。
SwOS 是专为交换机设计的简易软件。建议从这里开始，了解其各项功能：https://mt.lv/help 为便于恢复，可引导设备重新安装，详情请参阅 .
恢复：如出于恢复目的，可以引导设备进行重新安装，请参阅 .

## 供电 {#powering}

该设备可通过以下两种方式供电：

- 直接输入电源插孔（外径 5.5 mm、内径 2 mm，母头，正极插针）接受 12-57 V DC⎓。
- 直接输入接线端子，12-57 V DC ⎓。
- PoE 输入，12-57 V DC ⎓。
最大负载下的功耗可达 7 W，连接附件时可达 29 W。

## 电源输出 {#power-output}

The device supports passive PoE from Ethernet port eight. You can power MikroTik devices which supports powering through Ethernet. The power delivered through the PoE port will depend on the incoming to the device.

### Connecting to a PoE Adapter, only to deliver power to other devices

- Connect the Ethernet cable from the device to the PoE+DATA port of the PoE adapter.
- Connect an Ethernet cable from your local network (LAN) to the PoE adapter.
- Connect the power cord to the adapter, and then plug the power cord into a power outlet.

## Bottom Lid

- The bottom lid is secured in place with the captive screw, it can be unscrewed by hand, but do not remove the screw completely.
- Pull the cover towards.
![Device bottom lid with numbered arrows 1 to 3 at the captive screw, the lid and the upward direction](/img/83986dcc2a63ee82.webp)
- Lift to access Ethernet ports.

## Mounting

The device can be mounted in several ways: pole, wall, or ceiling. The package also includes a drill hole template with detailed mounting instructions, to help you with the drill hole marking. The device has eight mounting points for versatility use zip ties or steel clamps for mounting on the pole.
 The IP rating scale for this device is IP54. When mounting outdoors, please ensure that any cable openings are directed downwards. We recommend using the POE injector and proper grounding with Cat6 shielded cable.
**Mounting points:**

- There are eight mounting points on the back of this device. Choose the most relevant ones.
- Middle points are designed for mounting on the mast, there are curves on the case for slim fitment.
 It's recommended to secure Ethernet cable to the pole using zip ties. With the distance from the device approximately 30 cm.

The device must be mounted by UP arrow facing upwards.

 The installation infrastructure (towers and masts), as well as the router itself, must be properly grounded. The device includes a grounding wire attachment screw on the backside.

- Attach your grounding wire to the grounding screw.
- Attach the other end of the grounding wire to the grounded mast.
Mounting and configuration of this device should be performed by a qualified person. **Mounting on the mast or pole:**

![Device mounted on a pole with a steel clamp, UP arrow marked a and an enlarged strap detail marked b](/img/e33f5b41272d3d15.webp)

- Insert provided steel clamps into mounting spots.
- Attach the unit to the mast.
- Align the device and secure it by tightening steel clamps with a PH2 screwdriver.
- Guide Ethernet cables through the opening and connect to the Ethernet ports.
- Close bottom latch and secure with a screw.
**A – Always make sure to place the unit in an upwards position.** ***B - It's recommended to use electrical tape to increase friction between materials.*** **Mounting unit on the wall:**

- Use included a template to mark spots for drilling holes. Align accordingly, it will depend on how the device will be mounted finally.
![netFiber 9 wall mounting with numbered callouts for drill holes, dowels, screws and the open cover](/img/354cbf4b00970aa0.webp)

![netPower Lite 7R dimensioned drawings: front, rear and side views](/img/40b5c3b2675dba69.webp)

- Insert dowels if needed, depends on wall structure and material.
- Insert screws and screw them by leaving approximately 1 cm out.
- Attach the unit to the position.
- Use screw holes under the bottom cover and tighten to secure in place. Extend your Ethernet cables through the openings and connect to Ethernet ports.
- Close bottom latch.

Carefully check the wall for electric cables before drilling mounting holes.

## Buttons and jumpers

The RouterBOOT reset button has the following functions. Press the button and apply the power, then:

- Release the button when the green LED starts flashing, to reset the SwOS configuration to defaults.
- Release the button when the LED turns solid green to clear all configuration and bridge all interfaces.
Regardless of the above option used, the system will load the backup RouterBOOT loader if the button is pressed before power is applied to the device. Useful for RouterBOOT debugging and recovery.

## Accessories

The package includes the following accessories that come with the device:

- Hose Clamp SUS304.
- K-66 fastening set.
- OED-drill-template, paper brochure.

## Operating system support

The device supports SwOS software. Other operating systems have not been tested.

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

![EAC conformity mark](/img/984ad54320693690.webp)

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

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
