---
title: "RB3011UiAS-RM"
slug: /rb3011uias-rm
source: https://manual.mikrotik.com/hardware/rb3011uias-rm
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T15:06:23.892Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/rb3011uias-rm-3552713c3adc44e39488b4b929de7427.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![RB3011UiAS-RM](/img/47e62aa56e12a2f1.webp)

## [RB3011UiAS-RM](https://mikrotik.com/product/RB3011UiAS-RM)

RB3011UiAS-RM 是一款机架式有线路由器，配备 10 个千兆以太网端口、1 个 SFP 插槽、USB 3.0、LCD 面板，并在 Ether10 上支持 PoE-out。完整规格和宣传册请参阅 [RB3011UiAS-RM 产品页面](https://mikrotik.com/product/RB3011UiAS-RM)。

## 安全警告 {#safety-warnings}

- 在处理任何设备之前，应了解电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家和地区的法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本设备设计用于机架安装。开始安装前请仔细阅读安装说明。使用错误的硬件或未遵循正确的操作步骤，可能导致人员处于危险境地并损坏系统。
- 本产品设计用于室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商认可的电源和配件，这些可在本产品的原包装中找到。
- 将系统连接到电源之前，请阅读安装说明。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的方法是拔下电源插座上的电源插头。
- 客户有责任遵守当地国家和地区的法规，包括在合法频率信道内运行、输出功率、线缆要求以及动态频率选择（DFS）要求。所有 MikroTik 设备必须由专业人员安装。

## 快速入门 {#quickstart}

- 将互联网网线连接到端口 1，将本地网络计算机连接到端口 2-10；
- 选择供电方案，请参阅 [供电](./hardware/rb3011uias-rm/#powering)；
- 将设备连接到电源；
- 配置网卡设置，使用 DHCP 自动获取 IP 地址；
- 可在网页浏览器中使用 **WebFig** 或使用 **WinBox** 配置工具 https://mt.lv/winbox 进行配置。**提供多种配置方式以确保设备可访问；**
- 在网页浏览器中打开 `http://192.168.88.1` 开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡以查找设备。然后使用 MAC 地址进行连接。用户名为“**admin**”，无密码（部分型号请查看标签上的用户名和无线密码）；
- 要手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件更新到最新版本可确保最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 供电 {#powering}

设备可通过电源插孔或 LAN1 以太网端口供电：

- 直输入电源插孔（外径 5.5 mm、内径 2 mm，母头，中心针为正极）接受 10-30 V DC ⎓（过压保护在 30 V 时启动）。
- Eth1 端口接受来自非标准（被动式）Power over Ethernet 供电器的 10-30 V DC ⎓ 输入（在板端测量；长线缆需更高电压以补偿功率损耗）。该板不支持符合 IEEE802.3af 的 48 V 供电器。

最大负载下的功耗可达 30 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 PoE 端口；
- 将来自 LAN 的以太网线连接到 PoE 适配器的 LAN 端口，注意数据流和供电方向的箭头；
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 扩展槽和端口 {#extension-slots-and-ports}

- 10 个 10/100/1000（千兆）以太网端口（Auto MDI/X）。
- USB 3.0 type A。
- LCD 面板。
- 用于 SFP 模块的 SFP 端口。
- Ether10 端口支持带自动检测的 PoE 输出，因此可连接非 PoE 设备而不会造成损坏。Ether10 上的 PoE-out 输出电压比输入电压低约 2 V，最大支持 0.7 A，因此随附的 24 V PSU 会在 Ether10 PoE 端口上以 0.7 A 提供 22 V。

## 安装 {#mounting}

![Rackmount ear attached to the side of the device with four screws](/img/27bf22aa32ecbced.webp)

该设备专为室内使用而设计，可使用随附的机架安装件安装在机架式机柜中，也可放置在桌面上。如果希望放置在平坦表面上，请在路由器底部粘贴橡胶脚垫；如果指定用于机架式机柜，请使用十字螺丝刀在设备两侧安装机架耳：

- 将机架耳安装到设备两侧并拧紧四颗螺钉以固定到位，如右图所示；
- 将设备放入机架式机柜，对准孔位，使设备顺利装入；
- 拧紧螺钉将其固定到位。

本设备的 IP 等级为 IPX0。该设备不具备防水的保护能力。请将其安装在干燥且通风的环境中。
使用 Cat5/6 线缆。
*本设备的安装和配置应由具备资质的人员完成。*

工作湿度范围为 5% 至 95%，无冷凝。

## 配置 {#configuration}

RouterOS 除了本文档所述内容外，还包含许多配置选项。建议先参阅 [RouterOS 文档](https://mt.lv/help)，以熟悉各项功能。如果无法建立 IP 连接，可使用 **WinBox** 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自 Internet 端口的所有访问均被阻断）。如需恢复，可从网络引导设备，详情请参阅[复位按钮](./hardware/rb3011uias-rm/#reset-button)。

## Reset 按钮 {#reset-button}

要使用复位按钮，先按住该按钮，然后接通设备电源，期间保持按住。

- 当绿色 LED 开始闪烁时松开按钮，以重置 RouterOS 配置。若要不加载备份引导程序，可以在设备已通电后再开始按住按钮。
- 当 LED 不再闪烁（约 20 秒）后松开按钮，使设备查找 Netinstall 服务器（通过网络重新安装 RouterOS 时需要）。也可以在设备出现在 Netinstall 实用工具设备列表中时松开按钮。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

- EU/US 开关电源 DC ⎓ 24 V，1.2 A，28.8 W，86.8%，VI，线缆：220 cm。
- 1U 机架安装支架，黑色。
- 用于 RB2011 机架式机箱 K-19 v3 的紧固件套装。

![Included parts: 24V 1.2A power adapter](/img/2ca97fab837580cb.webp)

请参阅 [MikroTik SFP 模块兼容性表](./docs/wired-connections/mikrotik-wired-interface-compatibility/)。

## 规格 {#specifications}

For more information about this product, specifications and pictures please visit our web page: https://mikrotik.com/product/RB3011UiAS-RM

## Operating system support

The device supports RouterOS v7 and above. The specific factory-installed version is listed in `/system resource`. Other operating systems have not been tested.

## Safety notice

To avoid pollution of the environment, please separate the device from household waste and dispose of it in a safe manner, such as in designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.

## Federal Communication Commission Interference Statement

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

This equipment has been tested and found to comply with the limits for a Class B digital device, pursuant to Part 15 of the FCC Rules. These limits are designed to provide reasonable protection against harmful interference in a residential installation.

This equipment generates, uses, and can radiate radio frequency energy and, if not installed and used in accordance with the instructions, may cause harmful interference to radio communications. However, there is no guarantee that interference will not occur in a particular installation. If this equipment does cause harmful interference to radio or television reception, which can be determined by turning the equipment off and on, the user is encouraged to try to correct the interference by one or more of the following measures:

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

The full text of the EU Declaration of Conformity is available at the following internet address: https://mikrotik.com/products
