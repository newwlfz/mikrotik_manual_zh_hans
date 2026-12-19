---
title: "Chateau LTE12"
slug: /chateau-lte12
source: https://manual.mikrotik.com/hardware/chateau-lte12
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T20:27:22.131Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![Chateau LTE12](/img/917e5b584a337097.jpg)

## [Chateau LTE12](https://mikrotik.com/product/chateau_lte12) (RBD53G-5HacD2HnD-TC&EG12-EA)

Chateau 是一款家用路由器，用于配合蜂窝网络运营商的 SIM 卡使用。

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，请了解与电路相关的危险，并熟悉防止事故的常规做法。
- 本产品的最终处置应遵循所有国家和地区的法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品仅适合室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商认可的电源和附件，这些可在本产品的原包装中找到。
- 在将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 如果设备发生故障，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 用户有责任遵守当地国家的法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择 (DFS) 要求。所有 MikroTik 无线电设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合欧盟针对非受控环境规定的辐射暴露限制。无论职业用户还是公众，本 MikroTik 设备在安装和操作时，与身体的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

按照以下快速步骤设置设备：

![Chateau 5G ax rear ports connected to a power adapter and a computer](/img/cbc5361d4144eab4.webp)

- 将计算机连接到其中一个以太网端口；
- 可选 - 将外部天线连接到 SMA 接头（包装中不提供天线，请参阅“(link)”了解 Micro SIM 卡。）
- 模式按钮。
- 外置盖板 (link)
- WPS (link)
- 集成无线模块，工作于 2.4 GHz，采用 802.11b/g/n 协议。
- 集成无线模块，工作于 5 GHz，采用 802.11a/n/ac 协议。

## 安装 {#mounting}

该设备设计用于室内，可放置在桌面上使用。

应使用 CAT5 屏蔽网线。使用和安装此设备时，请注意最大允许暴露量（MPE）安全距离，辐射体与身体之间的距离至少为 20 cm。

## 供电 {#powering}

设备可通过适配器供电：

直连输入电源插孔（外径 5.5 mm、内径 2 mm，母头，正极插针插头），12-28 V DC⎓。
最大负载下功耗可达 17 W，带附件时可达 23 W。

## 配置 {#configuration}

可通过 WebFig（使用网页浏览器）、WinBox 工具 https://mt.lv/winbox 或 (link) 完成配置。提供多种方法以确保可访问性。

- 要访问 WebFig，请在浏览器中打开 http://192.168.88.1。
- 对于 WinBox，请下载该工具，转到 Neighbors 选项卡，然后选择 MAC 地址。默认用户名为“admin”，**密码请查看设备贴纸**。
应经常检查更新，以确保 RouterOS 软件保持最新状态，从而获得最佳性能和稳定性。在 WinBox 或 WebFig 中选择“Check for updates”按钮即可更新到最新版本。

必须插入有效的 SIM 卡或设置 eSIM，并保持互联网连接处于活动状态，更新才能生效。

RouterOS 提供了本文档所述内容之外的广泛配置选项。建议访问 https://mt.lv/help 了解这些功能。

如需恢复，可启动设备以重新安装，请参阅 节。

## 模式按钮 {#mode-button}

Mode 按钮位于设备背面右侧（参见“”）
Mode 按钮的默认配置为暗模式 - 关闭所有 LED。可在 RouterOS 中配置该按钮，使其运行任何用户指定的脚本。

## 同步按钮 {#sync-button}

sync 按钮位于设备顶部。如果已在无线接口上配置 WPS Sync 按钮，则可使用该按钮连接新客户端。

![WPS button symbol](/img/c76f6511aa4e14f0.webp)

按住 WPS 按钮 1 – 5 秒，为无线接口启用 WPS。

## 前面板 LED 状态 {#front-led-status}

![Front LED symbols: wireless, Ethernet, system and signal strength indicators numbered 1 to 4](/img/9ba5b3e5c27a0830.webp)

- 无线网络活动。
- 以太网端口活动。
- 系统 LED，带用于指示蜂窝调制解调器状态的备用模式。
- 调制解调器信号强度指示符。

### 系统 LED 备用调制解调器模式指示 {#system-led-alternate-modem-mode-indications}

红灯闪烁：未插入 SIM 卡

Yellow: 3G

Blue: LTE

闪烁：正在建立连接，调制解调器已注册到蜂窝网络，APN 尚未激活

当 LTE 未连接到网络时，系统 LED 将闪烁红色，表示 LTE 连接存在问题。如果 LTE 接口被有意禁用（未使用），系统 LED 将常亮蓝色。

## SIM 卡槽使用 {#sim-slot-usage}

![Three SIM cards: small card in an adapter, micro SIM with a check mark, large card with a cross](/img/a0db691ac4861274.webp)

SIM 卡槽设计用于 Micro SIM 卡。
Nano SIM 卡的厚度不同，不建议配合卡套使用。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 启动时按住此按钮，直至绿色 LED 指示灯开始闪烁，然后松开按钮以重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开即可开启 CAP 模式。设备随后会查找 CAPsMAN 服务器（共 10 秒）。
- 要使用 Netinstall 工具重新安装 RouterOS，请使设备进入 BOOTP 模式。有两种可用的引导程序：常规引导程序和备用引导程序。常规引导程序：打开设备电源，等待 1-2 秒，然后按住 Reset 按钮。等待系统 LED 闪烁绿色，然后变为常亮“On”。当绿色 LED 变为“Off”时，松开 Reset 按钮，设备将进入 BOOTP 模式。
- 备用引导程序：关闭设备电源，按住 Reset 按钮，然后打开设备电源。等待系统 LED 闪烁绿色，然后变为常亮“On”。当绿色 LED 变为“Off”时，松开 Reset 按钮，设备将使用备用引导程序进入 BOOTP 模式。
无论使用上述哪个选项，如果在设备通电前按下按钮，系统将加载备用 RouterBOOT 加载程序。可用于 RouterBOOT 调试和恢复。

NetinstallWhen执行 Netinstall 时，确保 ROS 文件和 Netinstall 软件均使用最新的 v7 版本。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

- EU/US 开关电源 24 V ⎓，1.2 A，28.8 W，86.8 %，VI，线缆：150 cm。
- CAT5E UTP 扁平电缆，8P8C，AWG32，1.5 m，白色。

## LTE 天线使用 {#lte-antenna-usage}

SMA 连接器用于 LTE 天线。

设备背面的舱门后有两个外部天线连接器。

- 向上拉动以打开门。
- 将 LTE 天线拧到位于左侧的 SMA 连接器上。所用天线连接器或任何其他适配器的最大直径为 13 mm。

![Chateau LTE12 tightening an antenna onto an SMA connector](/img/b70ac6f60339b714.webp)

使用一根天线时，连接到左侧的 SMA 连接器（ANT1）。
仅在使用两根天线时，才能连接到右侧的 SMA 连接器（ANT4）。

![Chateau LTE12 with one antenna on the left connector, and with two antennas](/img/d3359d36ecb577c0.webp)

在设备关闭时连接和断开天线！
设备上的 SMA 连接器为母头。

应使用我们的天线 https://mikrotik.com/product/mant_lte_5o

## 拆卸前盖以接触 PCB {#removing-front-cover-to-access-pcb}

如需接触 PCB，可以拆卸前盖。

- 拆下中心螺丝；
![Chateau 5G ax 背面，红色箭头标示螺丝和撬开后盖的边缘位置](/img/3c40f644b6453592.webp)
- 使用小螺丝刀在标记位置撬开盖子；
- 继续向上撬开；
![Chateau 5G ax 侧视图，红色箭头标示后盖边缘](/img/ef5c2817560d190a.webp)
- 最后将整个盖子取下。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废物处置场。请熟悉将设备正确运输至所在地区指定处置场的程序。

## UKCA marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

| Частотный диапазон | Мощность передатчика |
| --- | --- |
| 2400-2483.5 МГц, 5150-5350 МГц, 5650-5850 МГц | ≤100 мВт |

*Доступные частотные каналы могут различаться в зависимости от модели продукта и сертификации.

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

频率范围（最大输出功率）：2400-2483.5 MHz（30 dBm），5725-5850 MHz（30 dBm）。可用频道可能因型号和产品认证而异。

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

本设备的运行须满足以下两个条件：

- 该设备可能不会产生有害干扰，并且
- 该设备必须接受任何干扰，包括可能导致其非预期运行的干扰。
制造商：MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## 乌克兰国家通信与信息化监管委员会{#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

制造商：MikroTikls SIA，Brivibas gatve 214i，里加，拉脱维亚，LV1039。

Робоча частота (Максимальна вихідна потужність): 2480-2483.5 МГц (20 дБм), 5150-5250 МГц (23 дБм), 5250-5350 МГц (20 дБм), 5470-5725 МГц (27 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

### CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Mikrotīkls SIA 特此声明，无线电设备类型 RBD53G-5HacD2HnD-TC&EG12-EA 符合指令 2014/53/EU。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products

## WLAN / WCDMA / LTE

| Operating Frequency / Maximum output power Betriebsfrequenz / maximale Ausgangsleistung Fréquence de fonctionnement / puissance de sortie maximale Frequenza operativa / massima potenza di uscita Frecuencia de funcionamiento / potencia de salida máxima Рабочая частота / максимальная выходная мощность | |
| --- | --- |
| WLAN 2.4 Ghz | 2400-2483.5 MHz / 20 dBm |
| WLAN 5Ghz | 5150-5250 MHz / 23 dBm |
| WLAN 5Ghz | 5250-5350 MHz / 20 dBm |
| WLAN 5Ghz | 5470-5725 MHz / 27 dBm |
| WCDMA Band I | 1922.4 MHz / 24dB ± 2.7 dB |
| WCDMA Band III | 1712.4 MHz / 24dB ± 2.7 dB |
| WCDMA Band V | 826.4 MHz / 24dB ± 2.7 dB |
| WCDMA Band VIII | 882.4 MHz / 24dB ± 2.7 dB |
| LTE Band 1 | 2100 MHz / 23dB ± 2.7 dB |
| LTE Band 3 | 1700 MHz / 23dB ± 2.7 dB |
| LTE Band 5 | 850 MHz / 23dB ± 2.7 dB |
| LTE Band 7 | 2600 MHz / 23dB ± 2.7 dB |
| LTE Band 8 | 900 MHz / 23dB ± 2.7 dB |
| LTE Band 20 | 800 MHz / 23dB ± 2.7 dB |
| LTE Band 28 | 700 MHz / 23dB ± 2.7 dB |
| LTE Band 38 | 2600 MHz / 23dB ± 2.7 dB |
| LTE Band 40 | 2300 MHz / 23dB ± 2.7 dB |

本 MikroTik 设备符合 ETSI 法规规定的 WLAN 和 LTE 最大发射功率限制。有关详细信息，请参阅上方的符合性声明。 This MikroTik device meets Maximum WLAN and LTE transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen WLAN- und LTE-Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN et LTE conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN e LTE in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN y LTE de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN и LTE в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.

![Read the instructions pictogram](/img/0561b3ba8c95a35c.webp)

本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。
