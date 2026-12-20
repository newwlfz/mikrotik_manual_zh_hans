---
title: "NetMetal ac²"
slug: /netmetal-ac
source: https://manual.mikrotik.com/hardware/netmetal-ac
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T23:52:51.719Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![NetMetal ac²](/img/0d9b97cbb07a1832.webp)

## [NetMetal ac²](https://mikrotik.com/product/netmetal_ac2) (RBD23UGS-5HPacD2HnD-NM)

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

配置与 AP 模式下的 PTP Bridge 相同，区别在于 PTMP 部署时无线模式设置为 `ap_bridge`。可直接使用该地址访问路由器。如果设备连接到已启用 DHCP Server 的网络，在网桥接口上配置的 DHCP Client 将获取 IP 地址，该地址可用于访问路由器。

按照以下简要步骤设置设备：

- 打开上盖；
- 使用以太网线将设备连接到随附 PoE 供电器上标有 data+power 的一端；
- 将 PoE 供电器的 data 端连接到计算机；
- 将电源适配器连接到 PoE 供电器；
- 通过 **WebFig** 或 **WinBox** 工具（https://mt.lv/winbox）使用网页浏览器配置设备。**提供多种配置方式以确保可访问性；**
- 打开 http://192.168.88.1 访问 **WebFig**；如需使用 **WinBox**，请下载该工具，进入 **Neighbors** 标签页，然后单击 MAC 地址。用户名为“**admin**”，密码为空（部分型号的用户名和无线密码请查看贴纸）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分查找所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件更新到最新版本可确保获得最佳性能、稳定性以及安全更新；
- 在“Quick Set”菜单中进行以下设置：选择您所在的国家/地区，以应用该国家/地区的法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## 扩展槽和端口 {#extension-slots-and-ports}

- 千兆以太网端口，支持自动交叉/直通线缆校正（Auto MDI/X）。可使用直通或交叉线缆连接其他网络设备。

- SFP 端口。
- 外置 SMA 天线连接器。
- MiniPCIe 插槽。
- 集成无线模块，工作频率 2.4 GHz，支持 802.11b/g/n 协议。
- 集成无线模块，工作频率 5 GHz，支持 802.11a/n/ac 协议。
- USB type-A。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 启动期间按住此按钮，直到 LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开即可开启 CAP 模式。设备随后将查找 CAPsMAN 服务器（共 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（共 15 秒）。
无论使用上述哪种方式，如果在给设备通电之前按下按钮，系统将加载备份 RouterBOOT 加载器。适用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装包含随设备附带的以下配件：

- EU 开关电源 48 V ⎓ 0.95 A 45.6 W。
- 千兆 PoE 供电器。
- K-27 DIN 导轨支架安装套件。
- 软管卡箍 40/60 w2 A2 9 mm。
支持的 SFP 模块请参阅 [MikroTik 有线接口兼容性](./docs/wired-connections/mikrotik-wired-interface-compatibility/) 表。

## MiniPCIe 插槽使用 {#minipcie-slot-usage}

该 NetMetal 版本未安装调制解调器。安装模块需要取下上盖并打开底盖。安装 miniPCIe 模块应由具备资质的人员操作，处理电气设备时请遵循安全预防措施：

1. 拆包和操作电子元件时使用腕部接地带，以免发生静电放电（ESD）损坏。
2. 使用 HEX3 螺丝刀卸下四颗螺丝。

![NetMetal ac² with the top cover lifted and arrows at the four screws to remove](/img/3d63a4287bb06b8b.webp)

1. 向上抬起顶盖将其取下。
2. 找到 PCB 上的 miniPCIe 插槽，并卸下两颗出厂时固定的螺丝。

![NetMetal ac² board with the miniPCIe slot marked by an arrow](/img/d6c2929801f06cb6.webp)

1. 将随附的厚导热垫贴到卡上，然后将卡装入 miniPCIe 插槽，使导热垫位于 PCB 与卡之间。
2. 使用之前卸下的两颗螺丝将卡固定到位。
3. 将灰色 uFL 接头连接到调制解调器的 MAIN 天线接头，将黑色线缆连接到辅助（AUX）接头。
4. 将较薄的导热垫贴到卡的顶部。

![NetMetal ac² housing with two cable holes marked for SMA connectors](/img/5c2c2beff2ec1921.webp)

1. 为 SMA 连接器钻孔。
2. 穿引网卡线缆。
3. 重新组装。

组装时，确保橡胶密封圈牢固地贴合机壳周围并均匀展开，以防进水。机壳螺钉扭矩 2,5 Nm。
为已安装的网卡安装天线时，请确保天线之间相互分开，并与无线天线保持足够的距离。

## 天线使用 {#antenna-usage}

天线安装。警告：安装人员有责任确保在美国（或适用 FCC 规则的地方）使用经授权的天线时，仅使用经该产品认证的天线。根据 FCC 规则 CFR47 第 15.204 部分，明确禁止使用未经该产品认证的任何其他天线。安装人员应根据国家法规和天线类型配置天线的输出功率级别。带接头的设备需要由专业人员安装，以确保符合健康与安全要求。
经批准的 2GHz 天线列表：

- 5 dBi Dipole ACOMNIRPSMA
LIST OF APPROVED 5GHz ANTENNAS:

- 30 dBi 抛物面天线 MTAD-5G-30D3
- 19 dBi 扇区天线 MTAS-5G-19D120
可使用与上述类型相同且增益更低的天线，以符合认证要求。
有关无线接口的详细信息：[无线接口](./docs/wireless/abgn/wireless-interface/)

## 规格 {#specifications}

For more information about this product, specifications, pictures, downloads and test results please visit our web page: https://mikrotik.com/product/netmetal_ax

## Operating system support

The device supports RouterOS v7 and above. The specific factory-installed version is listed in `/system resource`. Other operating systems have not been tested.

To avoid pollution of the environment, please separate the device from household waste and dispose of it in a safe manner, such as in designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.

## Federal Communication Commission Interference Statement

FCC ID: TV7RB922-5HPACT, TV7RB921-5SHPACT, TV7A21GS-5HPACD.

This equipment has been tested and found to comply with the limits for a Class A digital device, pursuant to Part 15 of the FCC Rules. These limits are designed to provide reasonable protection against harmful interference in a commercial installation.

This equipment generates, uses, and can radiate radio frequency energy and, if not installed and used in accordance with the instruction manual, may cause harmful interference to radio communications. Operation of this equipment in a residential area is likely to cause harmful interference in which case the user will be required to correct the interference at his own expense.

FCC Caution: Any changes or modifications not expressly approved by the party responsible for compliance could void the user's authority to operate this equipment.
This device complies with Part 15 of the FCC Rules. Operation is subject to the following two conditions: (1) This device may not cause harmful interference, and (2) this device must accept any interference received, including interference that may cause undesired operation.
This device and its antenna must not be co-located or operation in conjunction with any other antenna or transmitter.

**IMPORTANT: Exposure to Radio Frequency Radiation.**

This equipment complies with the FCC RF radiation exposure limits set forth for an uncontrolled environment. This equipment should be installed and operated with a minimum distance of 20cm between the radiator and any part of your body.

**Antenna Installation. WARNING:** It is the installer's responsibility to ensure that when using the authorized antennas in the United States (or where FCC rules apply); only those antennas certified with the product are used. The use of any antenna other than those certified with the product is expressly forbidden in accordance to FCC rules CFR47 part 15.204. The installer should configure the output power level of antennas, according to country regulations and per antenna type. Professional installation is required for equipment with connectors to ensure compliance with health and safety issues.

LIST OF APPROVED 2GHz ANTENNAS:
• 24 dBi Dish DC 24-HD-PFIP
• 20 dBi Panel WLP-2450-20
• 17 dBi Sector SA 24-90-17-WB
• 15 dBi Omni Directional (pole) WL0-2450-15
• 13 dBi Omni Directional (hor. Polarization) HP, 0DH 24-13
LIST OF APPROVED 5GHz ANTENNAS:
• 8.5 dBi Omni MTI Wireless MT-482016NA
• 24 dBi Panel Pacific Wireless PA58-24
• 32 dBi Dish Pacific Wireless HDDA5W-32-DP
Antennas of the same type and lower gain than those listed above may be used in compliance with certification.

## Innovation, Science and Economic Development Canada

IC: 7442A-D2352AC

This device complies with Industry Canada's license-exempt RSS standard(s). Operation is subject to the following two conditions: (1) this device may not cause interference, and (2) this device must accept any interference, including interference that may cause undesired operation of the device.
Le présent appareil est conforme aux CNR d'Industrie Canada applicables aux appareils radio exempts de licence. L'exploitation est autorisée aux deux conditions suivantes: (1) l'appareil ne doit pas produire de brouillage, et (2) l'utilisateur de l'appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d'en compromettre le fonctionnement.

This Class A digital apparatus complies with Canadian ICES-003.

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

The device for operation in the band 5150–5250 MHz is only for indoor use to reduce the potential for harmful interference to co-channel mobile satellite systems.

Les dispositifs fonctionnant dans la bande de 5 150 à 5 250 MHz sont réservés uniquement pour une utilisation à l'intérieur afin de réduire les risques de brouillage préjudiciable aux systèmes de satellites mobiles utilisant les mêmes canaux

**IMPORTANT: Exposure to Radio Frequency Radiation.**

This equipment complies with the FCC RF radiation exposure limits set forth for an uncontrolled environment. This equipment should be installed and operated with a minimum distance of 20 cm between the radiator and any part of your body.

## UKCA marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## Eurasian Conformity Mark

| Частотный диапазон | Мощность передатчика |
| --- | --- |
| 5150-5350 МГц, 5650-5850 МГц | ≤100 мВт |

*Доступные частотные каналы могут различаться в зависимости от модели продукта и сертификации.

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

Изготовитель: MikroTikls SIA, Aizkraukles iela 23, Riga, LV-1006, Латвия, support@mikrotik.com. Сделано в Китае, Латвии или Литве. Cм. на упаковке.

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

Rango de frecuencia (potencia de salida máxima): 5725-5850 MHz (30 dBm). Los canales de frecuencia disponibles pueden variar según el modelo y la certificación del producto.

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

La operacion de este equipo esta sujeta a las siguientes dos condiciones:

- Es posible que este equipo o dispositivo no cause interferencia perjudicial y.
- Este equipo debe aceptar cualquier interferencia, incluyendo la que pueda causar su operacion no deseada.
Fabricante: MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia.

País De Origen: Letonia; Lituania; China (Republica Popular); Estados Unidos De America; Mexico.

Por favor contacte a su distribuidor local para preguntas regionales específicas. La lista de importadores se puede encontrar en nuestra página de inicio – https://mikrotik.com/buy/latinamerica/mexico.

## The National Commission for the State Regulation of Communications and Informatization by Ukraine

Виробник: MikroTikls SIA, Brivibas gatve 214i Рига, Латвія, LV1039.

Робоча частота (Максимальна вихідна потужність): 5150-5250 МГц (23 дБм), 5250-5350 МГц (20 дБм), 5470-5725 МГц (27 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

Manufacturer: MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039.

Hereby, Mikrotīkls SIA declares that the radio equipment type RouterBOARD is in compliance with Directive 2014/53/EU. The full text of the EU declaration of conformity is available at the following internet address: https://mikrotik.com/products

### Frequency bands terms of use

| **Frequency range (for applicable models)** | **Channels used** | **Maximum Output Power (EIRP)** | **Restriction** |
| --- | --- | --- | --- |
| 2412-2472 MHz | 1 - 13 | 20 dBm | Without any restriction to use in all EU Member States |
| 5150-5250 MHz | 26 - 48 | 23 dBm | Restricted to indoor use only* |
| 5250-5350 MHz | 52 - 64 | 20 dBm | Restricted to indoor use only* |
| 5470-5725 MHz | 100 - 140 | 27 dBm | Without any restriction to use in all EU Member States |

**It is the customer's responsibility to follow local country regulations, including operation within legal frequency channels, output power, cabling requirements, and Dynamic Frequency Selection (DFS) requirements. All MikroTik radio devices must be professionally installed!**

This MikroTik device meets Maximum WLAN transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen WLAN- Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.

![Read the instructions pictogram](/img/0561b3ba8c95a35c.webp)

The WLAN function for this device is restricted to indoor use only when operating in the 5150 to 5350 MHz frequency range. / Die WLAN-Funktion dieses Geräts ist nur für die Verwendung in Innenräumen im Frequenzbereich 5150 bis 5350 MHz beschränkt. / La fonction WLAN de cet appareil est limitée à une utilisation en intérieur uniquement lorsqu'il fonctionne dans la gamme de fréquences 5150 à 5350 MHz. / La funzione WLAN per questo dispositivo è limitata all'uso interno solo quando si opera nella gamma di frequenza da 5150 a 5350 MHz. / La función WLAN para este dispositivo está restringida al uso en interiores solo cuando se opera en el rango de frecuencia de 5150 a 5350 MHz. / Функция WLAN для этого устройства ограничена использованием внутри помещения только при работе в диапазоне частот от 5150 до 5350 МГц.
