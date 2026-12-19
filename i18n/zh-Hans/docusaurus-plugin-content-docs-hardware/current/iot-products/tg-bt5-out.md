---
title: "TG-BT5-OUT"
slug: /tg-bt5-out
source: https://manual.mikrotik.com/hardware/tg-bt5-out
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T19:30:20.324Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/tg-bt5-out-f8723a4bad0b47c3a7e7d2a6701c48df.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![TG-BT5-OUT](/img/92ad3dbf8b19a420.jpg)

TG-BT5-OUT 是预装电池的即用型 Bluetooth Tag。软件手册可在“支持与下载”部分的各个产品下找到：https://mikrotik.com/products。完整规格和宣传册请参阅 [TG-BT5-OUT 产品页面](https://mikrotik.com/product/tg_bt5_out)。

## Software-related links

有关如何使用 Android 应用配置该标签的指南，请参见以下链接：

适用于 Android 设备的 MikroTik Beacon Manager

有关如何使用 iOS 应用配置该标签的指南，请参见以下链接：

用于 iOS 设备的 MikroTik Beacon Manager

有关标签广播格式的更多信息，请参阅以下链接：

MikroTik Tag 广播格式

## 户外防水 IP69k - TG-BT5-OUT {#outdoor-water-proof-ip69k---tg-bt5-out}

![TG-BT5-OUT waterproof grey tag](/img/ad1ba1134725ff37.webp)

- 完全密封，IP69k 防护等级。
- 温度范围 -20..+85°C。
- 防震外壳。
- 内置 550mAh LiMnO2 电池。
- 适合绑扎佩戴。
- 内置温度传感器。
- 内置加速度计。
- 磁激活。
- NFC [序列号]。
- CryptoAuthentication [ATECC608A]。
- 尺寸 38x32x15mm。
- BLE 5.2，搭配 Silabs BG22。

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，请了解电路相关的危险，并熟悉防止事故的标准操作规范。
- 本产品的最终处置应按照所有国家和地方法律法规执行。
- 在任何墙面上安装接入点的所有安装方法均须经当地主管部门认可。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品用于户外立杆安装。未使用正确的硬件和配置，或未遵循正确的操作流程，可能对人员造成危险并损坏系统。
- 仅使用制造商批准的电源和附件，这些均可从本产品的原包装中获取。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 设备发生故障时，请断开其电源。最快的方法是从电源插座上拔下电源插头。
- 客户有责任遵守当地国家的法规，包括在合法频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 概述 {#overview}

TG-BT5-OUT is a new addition to our MikroTik equipment. It is a Bluetooth tag (a very small gadget) that can be attached to other equipment or other belonging. Bluetooth tags play a big role in IoT topologies, where Bluetooth is used to broadcast the data over short distances. Once installed and configured, the tag will broadcast advertising packets in iBeacon, Eddystone, or MikroTik telemetry (default packet format) to the gateway (for example, KNOT). Gateway, on the other hand, pushes the advertising packet payload to the remote server utilizing MQTT or HTTP protocols.

## Tag modes

When the product arrives from manufacturing it is set into factory sleep mode. In this mode, all components are shut-down as much as possible and MCU is put into the deepest sleep state. The current draw is reduced to a minimum, so this is the preferred mode to use when the tag is stored and/or not in use. To exit this mode put a magnet to the tag's edge (where the switch icon is) and hold it for 3-10 seconds until LED turns off. After that, the tags exits sleep mode and enters advertising mode.

In the Advertising mode, the tag will broadcast Bluetooth advertising packets. By default, MikroTik's advertisement packets are sent once every 5 seconds. This can be changed in the Configuration mode.

Configuration mode can be entered only from advertising mode by applying a magnet to the same switch icon as in the exiting factory sleep procedure. After applying a magnet for 5-10 seconds LED will turn off and the tag enters configuration mode. If you apply a magnet for longer than 15 seconds or won't connect to the tag with the configuration app, it will go back into advertising mode.

When the device wakes from the factory sleep for the first time, it has this default configuration:

| Configuration parameter | Setting/value |
| --- | --- |
| Advertising packet format | MikroTik |
| Advertising interval | 5.0 seconds |
| Angle Threshold/Tilt trigger | 60° |
| Freefall Threshold/Accelerometer trigger | 156.25 mg |
| Wakeup Threshold/Wakeup trigger | 1.0 mg |
| Bandwith Filter | 0.8 Hz |
| Low noise filter | disabled |
| Tx Power | 4 dBm |

The magnet is used on the reed switch to change the tag's operating modes as described above. As soon as the magnet is detected (the reed switch is activated), the LED will start flashing for the next 5 seconds (first 5 seconds) and, then, stop. It can help you identify that 5 seconds have passed and that you can remove the magnet to enter configuration mode.

![TG-BT5-OUT label with model, FCC ID, IC, serial number and regulatory marks](/img/e71c2361c897d91f.webp)

![TG-BT5-OUT tag with a magnet held on the case and the LED lit](/img/82b5a659ee237862.webp)

![TG-BT5-OUT tag with its green LED lit](/img/317ecb51aa2c59ad.webp)

## Initial steps

Install the "MikroTik Beacon Manager" application and run the app.

For Android devices, you can find it following the link.

- Upon the first login, you will see the list of the nearby devices (devices in either advertising mode or configuration mode):

![MikroTik Beacon Manager app main screen](/img/75cd45d644b39f1a.webp)

To "wake up" the tag from the factory sleep mode, the reed switch should be activated for 3-10 seconds.

- As soon as the device "wakes up", it will show up in the "MikroTik Beacon Manager" list. Select the tag and you can begin configuring it by pressing the "CONFIG ONLY" button:

![MikroTik Beacon Manager app list of detected tags](/img/ced59977c5443fe5.webp)

![MikroTik Beacon Manager app asking to save the device, with CONFIG ONLY, CANCEL and SAVE buttons](/img/46257b517e9bdd48.webp)

- Right after that, you will need to put a magnet over the device for 10 seconds (this is the step where the device is set to the configuration mode):

![MikroTik Beacon Manager app Connecting screen asking to hold a magnet next to the tag](/img/9e85d34e72af9de5.webp)

- After a short wind up time, the device should be ready to be configured:

![MikroTik Beacon Manager app device info and status of a TG-BT5-IN tag](/img/4c13d17f4a24770a.webp)

The app will show general information about the tag in the "Status" tab and will allow you to alter the tag's setting using the "Settings" tab (as shown in the screenshot above).

To avoid pollution of the environment, please separate the device from household waste and dispose of it in a safe manner, such as in designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.

## Federal Communication Commission Interference Statement

| Model | FCC ID |
| --- | --- |
| TG-BT5-OUT | TV7-TB5O |

This equipment has been tested and found to comply with the limits for a Class B digital device, pursuant to Part 15 of the FCC Rules. These limits are designed to provide reasonable protection against harmful interference in a residential installation.

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

This equipment generates, uses, and can radiate radio frequency energy and, if not installed and used in accordance with the instructions, may cause harmful interference to radio communications. However, there is no guarantee that interference will not occur in a particular installation. If this equipment does cause harmful interference to radio or television reception, which can be determined by turning the equipment off and on, the user is encouraged to try to correct the interference by one or more of the following measures:

- Reorient or relocate the receiving antenna.
- Increase the separation between the equipment and receiver.
- Connect the equipment into an outlet on a circuit different from that to which the receiver is connected.
- Consult the dealer or an experienced radio/TV technician for help.
**FCC Caution:** Any changes or modifications not expressly approved by the party responsible for compliance could void the user’s authority to operate this equipment.

This device complies with Part 15 of the FCC Rules. Operation is subject to the following two conditions: (1) This device may not cause harmful interference, and (2) this device must accept any interference received, including interference that may cause undesired operation.

*Note: This unit was tested with shielded cables on the peripheral devices. Shielded cables must be used with the unit to ensure compliance.*

## Innovation, Science and Economic Development Canada

| Model | IC |
| --- | --- |
| TG-BT5-OUT | 7442A-TB5O |

This device contains license-exempt transmitter(s)/receiver(s) that comply with Innovation, Science, and Economic Development Canada’s license-exempt RSS(s). Operation is subject to the following two conditions: (1) This device may not cause interference. (2) This device must accept any interference, including interference that may cause undesired operation of the device.

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes: 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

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

## The National Commission for the State Regulation of Communications and Informatization by Ukraine

Виробник: MikroTikls SIA, Brivibas gatve 214i Рига, Латвія, LV1039.

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

Manufacturer: MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039.

Hereby, Mikrotīkls SIA declares that the radio equipment type TG-BT5-OUT is in compliance with Directive 2014/53/EU. The full text of the EU declaration of conformity is available at the following internet address: https://mikrotik.com/products

## WLAN / Bluetooth / LTE

| (EN) Operating Frequency / Maximum output power (DE) Betriebsfrequenz / maximale Ausgangsleistung (FR) Fréquence de fonctionnement / puissance de sortie maximale (IT) Frequenza operativa / massima potenza di uscita (ES) Frecuencia de funcionamiento / potencia de salida máxima (RU) Рабочая частота / максимальная выходная мощность | Bluetooth | 2400-2483.5 MHz / 3.5 dBm |
| --- | --- | --- |

**Bluetooth Qualified Product

![Bluetooth logo](/img/cf3c8d2919f980e2.webp)

This product has successfully completed Bluetooth Qualification Process. For more information on Bluetooth Qualified products please use the following link: https://launchstudio.bluetooth.com/Listings/Search
