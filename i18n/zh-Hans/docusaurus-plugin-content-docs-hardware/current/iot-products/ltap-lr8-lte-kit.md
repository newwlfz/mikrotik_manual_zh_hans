---
title: "LtAP LR8 LTE kit"
slug: /ltap-lr8-lte-kit
source: https://manual.mikrotik.com/hardware/ltap-lr8-lte-kit
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T19:58:53.778Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/ltap-lr8-lte-kit-eeb73bd200953b5a8ca3fc070627ae4b.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![LtAP LR8 LTE kit](/img/30e4f8523c74a8b6.jpg)

## [LtAP LR8 LTE kit](https://mikrotik.com/product/ltap_lr8_lte_kit) (RBLtAP-2HnD&R11e-LTE&LR8)

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，应了解电路相关危险，并熟悉防止事故的标准操作规范。
- 本产品的最终处置应按照所有国家法律法规执行。
- 在任何墙面上安装接入点的所有安装方法均须获得当地主管部门认可。
- 设备安装必须符合当地和国家电气规范。
- 本产品设计用于室外立杆安装，也可在室内安装。开始安装前，请仔细阅读安装说明。未使用正确的硬件和配置，或未遵循正确的操作规程，可能导致人员危险和系统损坏。
- 仅使用制造商认可且可在本产品原包装中找到的电源和配件。
- 将系统连接至电源前，请阅读安装说明。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家法规，包括在合法频率信道内运行、满足发射功率和布线要求，以及遵守动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。
- 本设备为 A 类设备。在家庭环境中，本产品可能造成无线电干扰，此时用户可能需要采取适当措施。

**射频辐射暴露：** 本 MikroTik 设备符合欧盟针对非受控环境规定的辐射暴露限值。安装和操作本 MikroTik 设备时，与您的身体、职业用户或公众的距离不得小于 30 厘米。

## 快速入门 {#quickstart}

按照以下简要步骤设置设备：

- 打开底部盖板；
- 将 SIM 卡插入 SIM 2 卡槽（中间）；
- 将设备连接到电源；
- 使用计算机连接到 MikroTik 无线网络；
- 在 Web 浏览器中打开 http://`192.168.88.1` 以开始配置；
- 用户名：**admin**，默认未设置密码（对于某些型号，请查看贴纸上的用户和无线密码）；
- 连接后，在 QuickSet LTE AP 菜单中输入 PIN 码 https://mt.lv/configuration；
- 将 RouterOS 软件升级到最新版本 https://mt.lv/upgrade；
- 再次连接，并在 *QuickSet LTE AP* 菜单中设置无线网络密码；
- 在屏幕左侧选择所在国家/地区，以应用国家/地区法规设置；
- 保护设备并设置强密码。
- 在产品标签上找到 *LR Gateway ID*，并在 Network Server 中注册。
- *产品的核心功能需要以下 RouterOS “npk” 软件包：gps、lora、system。*

## 扩展槽和端口 {#extension-slots-and-ports}

![LtAP LR8 LTE kit connectors: DC jack, USB, Gigabit Ethernet, 3 MiniSIM slots, SMA for LoRa, RS232, automotive, GPS antenna SMA](/img/7b3321c1cbf665d8.webp)

- 内置 2 GHz 无线接入点模块，支持 AP/station/bridge/p2p 模式。板载内置 PIF 天线，并提供用于外接天线的 MMCX 连接器（可通过软件选择）。
- 两个 miniPCIe 插槽和三个 SIM 插槽。
- 内置 GPS 模块，带一个外置 SMA 连接器。
- 千兆以太网端口，支持自动纠正直连/交叉网线（Auto MDI/X）。连接其他网络设备时，可使用直通线或交叉线。以太网端口支持从无源 PoE 供电器接收 12-30 V DC 供电。
- 一个 DB9 RS232 串口，用于串口控制台访问。配置为 115200 bit/s、8 个数据位、1 个停止位、无奇偶校验。
- 一个 USB 2.0 端口。
- R11e-LR8，带外置 SMA 连接器的 miniPCIe 卡。

## 安装 {#mounting}

- 可以使用随附的四颗螺钉和本机上的四个预留孔，将设备安装在墙面上。
- 端口由一个小门保护，该门由两颗螺钉固定。拆下小门即可接触以太网端口、天线接头、SIM 卡槽等。
- 小门为所有可用端口预留了开口，因此可以穿引所有必要的线缆，但请仅打开实际需要使用的开口。
- 机壳上预留了多个外接天线位置，请使用合适尺寸的钻头将其打开。操作时请小心并测量所选天线，确保安装后不会碰到内部 PCB 板。

![LtAP LR8 LTE kit bottom lid and mounting plate with numbered screw positions](/img/dc0a3d4ff60b80cb.webp)

该设备可在室内和室外使用。防护等级为 IP54。

如果打算在室外安装，请确保所有线缆开口朝下。设备上用向上箭头标示了安装方向。使用 PoE 注入器和适当的接地。建议使用 Cat6 屏蔽线缆。
警告！本设备的安装和运行应保证设备与人体之间至少保持 30 cm 的距离。在住宅环境中运行本设备可能会造成无线电干扰。
设备外壳上预留了可钻孔的位置，用于安装外接 LTE 和 GPS 天线。请使用钻头钻出与所用天线线缆尺寸相符的孔。

## 配置 {#configuration}

建议点击“检查更新”按钮，并将 RouterOS 软件更新到最新版本，以确保最佳性能和稳定性。RouterOS 除本文档所述内容外还包含许多配置选项。建议从这里开始熟悉各项功能：https://mt.lv/help 如果无法通过 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自 Internet 端口的所有访问均被阻止）。出于恢复目的，可以从网络启动设备，请参阅（链接）部分。

## GPS

内置 GPS 模块需要使用外置天线（SMA 接口已安装在设备门后方）。有关如何拆下设备门的说明，请参阅 (link) 章节。
**注意**：GPS 使用有源天线，仅可在设备关闭时连接和断开天线！

**支持 - GPS、GLONASS、BeiDou、Galileo）。**
确保设备上已安装 GPS 软件包。使用以下命令检查：/system package print。如未安装，请根据 RouterOS 版本在下载页面下载 extra packages，并将 GPS 软件包拖入 Files 菜单进行安装。启用 GPS 即可开始使用：

- 启用 - /system gps set enable=yes;
- 将天线设置为 external - /system gps set gps-antenna-select=external;
- 检查配置 - /system gps print。
详情请参阅 [GPS 手册](./docs/mobile-networking/gps/)。

## LR usage

接口配置请参阅 [LoRa 手册](./docs/internet-of-things/lora/)。

建议使用我们的天线套件：https://mikrotik.com/product/lora_antenna_kit

## USB usage

使用 LR 卡时，CPU 会关闭 USB 端口供电。该端口不能与 LR 卡一起使用。

## 汽车连接器用法 {#automotive-connector-usage}

![LtAP LR8 LTE kit automotive connector pinout: GND black, power in red, AUX OUT orange, AUX IN blue](/img/b82bafca5c454664.webp)

## 供电 {#powering}

- 直接输入电源插孔（外径 5.5 mm、内径 2 mm，母头，中心正极插头）接受 12-30 V DC ⎓，使用随附的 24 V、1.2 A 适配器。
- 以太网端口接受无源 PoE 12-30 V DC ⎓（需补偿线缆损耗，因此建议高于 12 V）。
- 汽车连接器可用于通过汽车和巴士中的常规 12/24 V ⎓ 连接为设备供电。插头有四个引脚：左下（黑色）为接地，右下为电源输入（红色）。上方两个（AUX）预留供将来使用。
最大负载下的功耗在无附加组件时可达 12 W。请将接地（大地）线连接到门下方的螺丝上。

### 连接到 PoE 适配器：（不包含） {#connecting-to-a-poe-adapter-not-included}

- 将以太网线缆从设备连接到 PoE 适配器的 POE out 端口。
- 将以太网线缆从 LAN 连接到 PoE 适配器。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 正面状态 LED 行为 {#front-status-led-behavior}

- 蓝色常亮 – 设备已通电。
- 绿色常亮 – 用户自定义 LED，可在系统设置中配置。
- 绿色常亮 – GPS 模块的状态。
- 绿色常亮 – 五个绿色 LED 的组合，显示蜂窝网络的信号强度。

![LtAP LR8 LTE kit front LEDs: numbered power, user and location icons and signal strength LEDs 4](/img/1015646a55daf823.webp)

## miniPCIe slot

### SIM 卡连接 {#sim-card-connectivity}

- MiniPCIe 1 **LR**（顶部插槽）支持 PCIe 和 USB 2.0 卡，但与 USB 2.0 type A 端口共用（USB 端口与 miniPCIe 插槽不可同时使用）。该插槽只能用于 SIM 插槽 #1。
- MiniPCIe 2 **LTE**（底部插槽）仅支持 USB（2.0 和 3.0）miniPCIe 调制解调器（不支持 PCIe）。使用 SIM 插槽 #2 和 SIM 插槽 #3。默认使用 SIM 插槽 #2。可在 ROS 中切换 SIM 卡。
- USB 2.0 type A 端口（仅在未使用 miniPCIe 1 时可用）。如果使用 LR，USB 将被关闭。
- 要将顶部 miniPCIe 插槽与 USB 类型的 miniPCIe 卡配合使用，请将 USB 连接切换到 miniPCIe 插槽：/system routerboard usb set type=mini-PCIe 这将禁用设备前面的 USB 2.0 端口。
**插入 SIM 卡时，顶部插槽的 SIM 卡芯片朝下；底部插槽的 SIM 卡芯片朝上。**

**默认情况下，LR 卡连接至 SIM 插槽 #1，该插槽不能用于其他用途。**

请检查是否使用了正确的 SIM 插槽。对于插入底部 mini-pcie 插槽的调制解调器，需要使用 SIM 插槽 2 或 SIM 插槽 3。并且需要在 RouterOS 中选择所使用的 SIM 插槽。
选择 SIM 插槽的 CLI 命令：*/system routerboard modem set sim-slot=2*

### 调制解调器安装 {#modem-installation}

此 LtAP 版本的调制解调器安装在底部插槽中。安装额外的调制解调器时，请使用上部插槽。在这种情况下，内部天线连接到下部调制解调器。
安装 miniPCIe 模块应由具备资质的人员进行，处理电气设备时请遵循安全预防措施：

- 拆包和操作电气组件时，请使用防静电手腕带，以避免静电放电（ESD）损坏；
- 卸下外壳底部的六颗螺钉，并取下外壳的上部。请注意，天线线缆连接到下部调制解调器；
- 找到 miniPCIe 插槽，并卸下两颗工厂预装的螺钉；
- 将随附的厚导热垫贴到卡上，并将卡安装到 miniPCIe 插槽中，使导热垫位于 PCB 和卡之间；
- 使用先前拆下的两颗螺钉将卡固定到位；
- 将天线线缆穿过 GPS 连接器附近的开口，并连接到调制解调器。建议使用硅橡胶将连接器固定到位。
- 将较薄的导热垫贴到卡的顶部；
- 使用外部天线时，可将连接器安装在外壳侧面；制作开口时请使用 6.5 mm 钻头，请参阅 (link) 第 4 部分；
- 有关如何放置橡胶密封件以实现最佳防水效果，请参阅下图；
- 按相反顺序重新组装。PCB 螺钉的拧紧扭矩为 0.3 Nm，外壳盖/外壳的螺钉为 0.5 Nm。

![Antenna connector with red rubber seal and white washer fitted through the case wall](/img/03bc306812c7acce.webp)

将设备重新装入外壳并用之前拆下的螺钉固定后，将移动运营商的 SIM 卡滑入 SIM 卡槽，芯片朝向按端口标签所示。卡槽支持 miniSIM（2FF）。SIM 卡槽 2 和 3 对应底部的 miniPCIe 插槽，可在 RouterOS 的“/system routerboard sim”菜单中切换。

## Reset 按钮 {#reset-button}

- 在启动期间按住此按钮，直到 LED 开始闪烁，然后松开按钮以重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开即可开启 CAP 模式。设备将开始查找 CAPsMAN 服务器（共 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（共 15 秒）。
无论使用上述哪种方式，如果在设备通电之前按下按钮，系统都将加载备份的 RouterBOOT 引导程序。这适用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装内包含随设备附带的配件：

- K-67 紧固套件。包含四颗 4x25 mm 螺丝、四个 6x30 mm 膨胀管。
- DC ⎓ 线缆（H4130-04PDB000R 3 mm 2x2P Housing）至（StripJacket 5 cm+WireEnd Strip/Tin 1 cm）24 AWG（黑/红/蓝/橙）0.35 m。
- EU/US 开关电源 24 V、1.2 A、28.8 W、86.8%、VI、DC ⎓ 线缆：220 cm RA DC 插头 mod Hor CMC 短插头。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 扫描二维码并选择所需操作系统。
- 安装并打开应用程序。
- 默认情况下，IP 地址和用户名已预先填入。
- 点击 Connect 通过无线网络建立与设备的连接。
- 选择 Quick setup，应用程序将在几个简单步骤中引导你完成所有基本配置设置。

## 注意 {#notice}

- 5.470-5.725 GHz 频段不允许用于商业用途。
- 如果 WLAN 设备的工作范围超出上述规定，则必须向最终用户设备应用来自制造商/供应商的定制固件版本，同时防止最终用户重新配置。
- 室外使用：最终用户需要获得 NTRA 的批准/许可。
- 任何设备的数据表均可在制造商官方网站上获取。
- 序列号末尾带有字母“EG”的产品，其无线频率范围限制为 2.400 – 2.4835 GHz，TX 功率限制为 20dBm（EIRP）。
- 序列号末尾带有字母“EG”的产品，其无线频率范围限制为 5.150 – 5.250 GHz，TX 功率限制为 23dBm（EIRP）。
- 序列号末尾带有字母“EG”的产品，其无线频率范围限制为 5.250 – 5.350 GHz，TX 功率限制为 20dBm（EIRP）。

请确保设备具有锁定包（来自制造商的固件版本），必须将其应用于最终用户设备以防止最终用户重新配置。产品将标有国家代码“-EG”。该设备需要升级到最新版本，以确保符合当地主管部门的规定！最终用户有责任遵守当地国家/地区的规定，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## UKCA marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

| Частотный диапазон | Мощность передатчика |
| --- | --- |
| 2400-2483.5 МГц | ≤100 мВт |

*Доступные частотные каналы могут различаться в зависимости от модели продукта и сертификации.

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

频率范围（最大输出功率）：2400-2483.5 MHz（30 dBm）。可用频率信道可能因型号和产品认证而异。

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

本设备的运行须满足以下两个条件：

- 该设备可能不会产生有害干扰，并且
- 该设备必须接受任何干扰，包括可能导致其非预期运行的干扰。
制造商：MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## 乌克兰国家通信与信息化监管委员会{#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

制造商：MikroTikls SIA，Brivibas gatve 214i，里加，拉脱维亚，LV1039。

Робоча частота (Максимальна вихідна потужність): 2480-2483.5 МГц (20 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Mikrotīkls SIA 特此声明，无线电设备类型 RBLtAP-2HnD&R11e-LTE&LR8 符合 2014/53/EU 指令。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products

### GSM / WCDMA / LTE / WLAN / LR

| E-GSM-900 | Operating Frequency / Maximum output power Betriebsfrequenz / maximale Ausgangsleistung Fréquence de fonctionnement / puissance de sortie maximale Frequenza operativa / massima potenza di uscita Frecuencia de funcionamiento / potencia de salida máxima Рабочая частота / максимальная выходная мощность | 900 MHz /33 dBm |
| --- | --- | --- |
| DCS-1800 | 1800 MHz / 300 dBm | |
| WCDMA Band I | 1922.4 MHz / 2.4 dBm ± 2.7 dB | |
| WCDMA Band VIII | 882.4 MHz / 2.4 dBm ± 2.7 dB | |
| WLAN | 2400-2483.5 MHz / 20 dBm | |
| LTE BAND 1 | 2100 MHz / 23dBm ± 2.7 dB | |
| LTE BAND 3 | 1800 MHz / 23dBm ± 2.7 dB | |
| LTE BAND 7 | 2600 MHz / 23dBm ± 2.7 dB | |
| LTE BAND 8 | 900 MHz / 23dBm ± 2.7 dB | |
| LTE BAND 20 | 800 MHz / 23dBm ± 2.7 dB | |
| LTE BAND 38 | 3600 MHz / 23dBm ± 2.7 dB | |
| LTE BAND 40 | 2300 MHz / 23dBm ± 2.7 dB | |
| LR (SRD) | 863-870 MHz / 14 dBm | |

*客户有责任遵守当地国家/地区法规，包括在法定频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装！*

本 MikroTik 设备符合 ETSI 法规规定的 WLAN 和 LTE 最大发射功率限制。有关详细信息，请参阅上方的符合性声明。 This MikroTik device meets Maximum WLAN and LTE transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen WLAN- und LTE-Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN et LTE conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN e LTE in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN y LTE de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN и LTE в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.
