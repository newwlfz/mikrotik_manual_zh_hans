---
title: "RBM33G"
slug: /rbm33g
source: https://manual.mikrotik.com/hardware/rbm33g
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T21:27:17.997Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![RBM33G](/img/c3cd190322c3d0c9.jpg)

## [RBM33G](https://mikrotik.com/product/rbm33g)

功能强大的 OEM 板，配备三个千兆 LAN 和两个 miniPCIe 插槽。完整规格和宣传册请参阅 [RBM33G 产品页面](https://mikrotik.com/product/rbm33g)。

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，请了解电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应按照所有国家法律法规进行处理。
- 在墙面上安装接入点的所有安装方法均须获得当地管辖部门的认可。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品预期安装在室外杆上，但也可在室内安装。请在开始安装前仔细阅读安装说明。未使用正确的硬件和配置或未遵循正确的步骤，可能导致人员处于危险境地并损坏系统。
- 仅使用制造商认可的电源和附件，这些均可在本产品的原始包装中找到。
- 在将系统连接到电源之前，请阅读安装说明。
- 无法保证因不当使用设备而不会发生事故或损坏。请小心使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的做法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家的法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。

## 首次使用 {#first-use}

- （可选）将设备安装到外壳中。
- 将线缆连接到无线网卡和以太网端口。
- 插入电源线（直接连接或通过 PoE 注入器）以开启设备。
- 初始连接必须使用以太网线完成，并使用 MikroTik WinBox 工具。应使用 WinBox 连接到默认 IP 地址 192.168.88.1，用户名为 `admin`，密码为空（或者对于某些型号，查看贴纸上的用户密码和无线密码）。
- 建议点击“检查更新”按钮，将 RouterOS 软件更新至最新版本，以确保最佳性能和稳定性。
- 选择所在国家以应用国家法规设置（如适用），并在随后加载的屏幕上设置密码。

## 组装 {#assembly}

M33G 适用于专业用途。每台设备均采用 ESD 防护包装。处理电气设备时，请遵守以下安全注意事项：

- 拆包和处理电气组件时，请使用接地腕带，以避免静电放电（ESD）损坏。
- 拆包后，将路由器放置在防静电垫上。
- 安装设备时，请确保没有任何可能损坏或接触 PCB 板的物体。
- 请注意，ETH、USB 和其他端口延伸超出 PCB 板的周边。
使用出厂提供的 PCB 板上的四个孔，可将设备安装在所需位置，这些孔位于设备两侧。

## 安装 {#mounting}

本设备的安装和配置应由具备资质的人员执行。

安装基础设施（塔架和桅杆）以及路由器本身必须正确接地。

## 供电 {#powering}

设备支持以下供电方式：

- 通过 J1 以太网端口接入无源 11-28 V DC ⎓ PoE。长线缆会产生功率损耗，因此需要更高电压；建议至少使用 18 V。
- 通过电源插孔直接输入 DC ⎓ 11-28 V。
所有接口满载时的最大总功耗为 24 W。每张扩展卡的最大供电为 3 A。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- Connect the Ethernet cable from the device to the PoE port of the PoE adapter.
- Connect an Ethernet cable from your LAN to the LAN port of the PoE adapter, mind the arrows for data and power flow.
- Connect the power cord to the adapter, and then plug the power cord into a power outlet.

## Booting process

RouterOS is the operating system of all RouterBOARD routers. Please see documentation: https://mt.lv/help This device is not preconfigured other than an IP address on the Ethernet port. Other configurations have to be applied according to the documentation manual linked above.
In case you wish to boot the device from the network, for example, to use MikroTik Netinstall, hold the reset button of the device when starting it until the LED light turns off, and the device will start to look for Netinstall servers.
In case the IP connection is not available, the WinBox utility can also be used to connect to the MAC address of the device. More information in the documentation.

## Extension slots and ports

- Three Gigabit Ethernet ports (with Auto MDI/X, so you can use either straight or crossover cables for connecting to other network devices). The J1 (first from the left) Ethernet port accepts 11-30 V DC powering from a passive PoE injector.
- Two miniPCIe slots for either an 802.11 wireless card or a 3G/LTE modem. Mini-SIM 2FF slots are available for miniPCIe 3G/LTE modems and have no functionality when a modem is not installed.
- One M.2 (M key) slot for a PCIe SSD disk. The mounting hole is for 2242 size cards; for other sizes an extender is suggested. Any M.2 card will operate at 1x PCIe speed.
- One microSD slot for a storage card.
- One DB9 RS232 serial port for serial console access. Configured as 115200 bit/s, 8 data bits, 1 stop bit, no parity.

## Specifications

| Parameters | Description |
| --- | --- |
| **Product Code** | RBM33G |
| **Architecture** | MMIPS |
| **CPU** | MT7621A, 2 core, 880 MHz |
| **RAM** | 256 MB |
| **Storage** | 16 MB, FLASH |
| **Operating System** | RouterOS (license level 4) |
| **10/100/1000 Ethernet ports** | 3 |
| **USB port** | 1 × USB 3.0 type-A |
| **SIM slots** | 2 × Mini SIM |
| **M.2 slots** | 1 |
| **miniPCIe slots** | 2 |
| **Serial console port** | RS232 + GPIO header |
| **Number of DC inputs** | 2 (DC jack, PoE-in) |
| **PoE-in** | Passive PoE, 11-28 V |
| **DC jack input voltage** | 11-28 V |
| **Max power consumption** | 24 W |
| **Max power consumption without attachments** | 5 W |
| **Cooling type** | Passive |
| **Operating temperature** | -40 °C to +70 °C |
| **MTBF** | Approximately 100,000 hours at 25 °C |
| **Certification** | CE, EAC, ROHS |

For more information about this product, specification and pictures please visit our web page: https://mikrotik.com/product/rbm33g

## USB jumper

Located right next to the USB 3.0 port. When loaded, the jumper enables the USB 3.0 port. Remove the jumper to switch the USB 2.0 lines to the J10 (central) miniPCIe slot (USB 3.0 lines remain enabled to the USB port). This is required if you need to use two cellular modems in the device. Normally you can use the LTE modem in the J8 (left-hand side) slot and use an 802.11 wireless card in the J10 slot. In this case, you can leave the jumper on, as most wireless cards operate on a PCI express. Removing the jumper enables the use of a secondary cellular modem in the central J10 slot, but disables the USB 2.0 functionality of the USB port, while USB 3.0 can still be used on the USB port. Refer to the diagram below:

![Block diagram of the RBM33G USB lines: CPU to miniPCIe0 and, through a jumper, to miniPCIe1 and the USB Type A connector](/img/7de67a6d3dcc15ef.webp)

## Boot configuration jumpers

Default jumper configuration for MikroTik RouterOS boot:

![RBM33G board with a red arrow at the default boot jumper position and a jumper layout diagram](/img/1bd58303e71cd179.webp)

## MiniPCIe, SIM slot usage

Installing a miniPCIe module should be done by a qualified person, please follow safety precautions when handling electrical equipment:

- Use a wrist grounding strap when unpacking and working with electrical components to avoid electrical discharge (ESD) damage.
- Place the PCB board on the anti-static mat.
- Locate the miniPCIe slot on the PCB and remove the two factory attached screws.
- Install the card into the miniPCIe slot.
- Secure the card in place using the previously removed two screws.
- Attach the grey uFL connector to the MAIN antenna connector of the modem, attach the black cable to the secondary (or AUX) connector.
Slide in the SIM cards from your mobile operator into the SIM slots. Each miniPCIe slot corresponds to the SIM slot located under it. The SIM slots cannot be switched in RouterOS.

## GPIO pinout

M33 pinout is shown below:

![RBM33G board photo next to the GPIO pinout table](/img/5ec065a7d1c7b3ec.webp)

All output pins are open drain.

Digital input voltage is 0 to 3.63 V max.

To receive a logical "0" on the pin, the voltage should be between 0 to 1.4 V.

To receive a logical "1" on the pin, the voltage should be between 1.41 to 3.63 V.

By default pins 12, 13, 15, 16 are configured for the second `serial1` port usage:

```ros
/system/routerboard/settings/set gpio-function=serial1
```

They can be reassigned for GPIO usage in the `/iot/gpio/digital` menu with the following commands:

```ros
/system/routerboard/settings/set gpio-function=""
/system/reboot
```

## Reset button

The reset button has three functions:

- Hold this button during boot time until the LED light starts flashing, release the button to reset RouterOS configuration (total 5 seconds).
- Keep holding for 5 more seconds, LED turns solid, release now to turn on CAP mode (total 10 seconds).
- Keep holding the button for 5 more seconds until the LED turns off, then release it to make the RouterBOARD look for Netinstall servers (total 15 seconds).
Regardless of the above option used, the system will load the backup RouterBOOT loader if the button is pressed before power is applied to the device. Useful for RouterBOOT debugging and recovery.

## Accessories

Package includes the following accessories that come with the device:

- K-25 set.

## Operating system support

The device supports RouterOS v7 and above. The specific factory-installed version is listed in `/system resource`. Other operating systems have not been tested.

## MikroTik mobile app

Use the MikroTik smartphone app to configure your router in the field, or to apply the most basic initial settings for your MikroTik home access point.

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- Scan QR code and choose your preferred OS.
- Install and open the application.
- By default, the IP address and user name will be already entered.
- Click Connect to establish a connection to your device through a wireless network.
- Choose Quick setup and the application will guide you through all basic configuration settings in a couple of easy steps.
- An advanced menu is available to fully configure all necessary settings.

To avoid pollution of the environment, please separate the device from household waste and dispose of it in a safe manner, such as in designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.

## Federal Communication Commission Interference Statement

This equipment has been tested and found to comply with the limits for a Class B digital device, pursuant to Part 15 of the FCC Rules. These limits are designed to provide reasonable protection against harmful interference in a residential installation.

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

This equipment generates, uses and can radiate radio frequency energy and, if not installed and used in accordance with the instructions, may cause harmful interference to radio communications. However, there is no guarantee that interference will not occur in a particular installation. If this equipment does cause harmful interference to radio or television reception, which can be determined by turning the equipment off and on, the user is encouraged to try to correct the interference by one of the following measures:

- Reorient or relocate the receiving antenna.
- Increase the separation between the equipment and receiver.
- Connect the equipment into an outlet on a circuit different from that to which the receiver is connected.
- Consult the dealer or an experienced radio/TV technician for help.
FCC Caution: Any changes or modifications not expressly approved by the party responsible for compliance could void the user's authority to operate this equipment.
This device complies with Part 15 of the FCC Rules. Operation is subject to the following two conditions: (1) This device may not cause harmful interference, and (2) this device must accept any interference received, including interference that may cause undesired operation.
Note: This unit was tested with shielded cables on the peripheral devices. Shielded cables must be used with the unit to ensure compliance.

## Innovation, Science and Economic Development Canada

This device complies with Industry Canada's license-exempt RSS standard(s). Operation is subject to the following two conditions: (1) this device may not cause interference, and (2) this device must accept any interference, including interference that may cause undesired operation of the device.
Le présent appareil est conforme aux CNR d'Industrie Canada applicables aux appareils radio exempts de licence. L'exploitation est autorisée aux deux conditions suivantes: (1) l'appareil ne doit pas produire de brouillage, et (2) l'utilisateur de l'appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d'en compromettre le fonctionnement.

This Class B digital apparatus complies with Canadian ICES-003.

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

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

The full text of the EU declaration of conformity is available at the following internet address: https://mikrotik.com/products
