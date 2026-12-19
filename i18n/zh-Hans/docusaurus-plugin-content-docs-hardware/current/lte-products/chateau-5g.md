---
title: "Chateau 5G"
slug: /chateau-5g
source: https://manual.mikrotik.com/hardware/chateau-5g
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T20:27:22.131Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![Chateau 5G](/img/58927a682e31d536.jpg)

## [Chateau 5G](https://mikrotik.com/product/chateau_5g) (D53G-5HacD2HnD-TC&RG502Q-EA)

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，应了解电路相关的危险，并熟悉防止事故的标准做法。有关完整规格和宣传册，请参阅 [Chateau 5G 产品页面](https://mikrotik.com/product/chateau_5g)。
- 本产品的最终处置应按照所有国家法律法规处理。
- 设备的安装必须符合当地和国家电气规范。
- 本产品设计用于室内安装。使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商批准且可在本产品原包装中找到的电源和附件。
- 在将系统连接到电源之前，请阅读安装说明。
- 无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的方法是从电源插座上拔下电源插头。
- 客户有责任遵守当地国家法规，包括合法频率信道内的运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

按照以下快速步骤设置设备：

![Chateau 5G ax rear ports connected to a power adapter and a computer](/img/cbc5361d4144eab4.webp)

- 将外接天线连接到 SMA 连接器（天线随包装提供，见“(link)”）；
- 将 micro SIM 卡插入设备下方的插槽；

![Chateau 5G ax inserting a micro SIM card into the slot, arrow showing direction](/img/9619076cdc698366.webp)

- 将计算机连接到其中一个以太网端口；
- 将电源适配器连接到 DC 插孔；
- 设备通电且 PC 连接到设备后，在 Web 浏览器中打开 http://192.168.88.1 开始配置（对于某些型号，请查看贴纸上的用户和无线密码）；
- 用户名：a*dmin*，默认没有密码，系统将自动登录到 Quick Set 屏幕；
- 应选择右侧的“Check for updates”按钮，并将 RouterOS 软件更新到最新版本，以确保最佳性能和稳定性；必须插入有效的 SIM 卡；
- 要手动更新设备，请访问 https://mikrotik.com/download
- 为此设备选择 ARM 软件包并将其下载到 PC。
- 将下载的软件包上传到 WebFig 的“Files”菜单并重启设备。
- 将 RouterOS 软件更新到最新版本可确保最佳性能、稳定性和安全更新。
- 要个性化无线网络，可在“Network Name”字段中更改 SSID；
- 在屏幕左侧的“Country”字段中选择国家，以应用国家法规设置；
- 在“WiFi Password”字段中设置无线网络密码，密码必须至少包含 8 个字符；
- 在右下方“Password”字段中设置路由器密码，并在“Confirm Password”字段中重复输入，该密码将在下次登录时使用；
- 选择“Apply Configuration”以保存更改。

## 使用移动应用程序连接 {#connecting-with-a-mobile-app}

使用智能手机通过 WiFi 访问路由器。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 插入 SIM 卡并为设备通电。
- 使用智能手机扫描二维码，然后选择所需操作系统。
- 连接到无线网络。SSID 以 MikroTik 开头，并包含设备 MAC 地址的最后几位数字。
- 打开应用程序。
- 默认情况下，IP 地址和用户名已预先填写。
- 选择 Connect 以通过无线网络建立与设备的连接。
- 选择 Quick setup，应用程序将通过几个简单步骤引导你完成所有基本配置设置。
- 可使用高级菜单完整配置所有必要的设置。

## 扩展槽和端口 {#extension-slots-and-ports}

![Chateau 5G ax rear view with numbered ports and parts, 1 to 8](/img/448fe884f3fe7820.webp)

- (link)。
- 2.0 mm DC 插孔。
- 五个千兆端口，支持自动交叉/直通线缆纠正（Auto MDI/X）。直通或交叉线缆均可用于连接其他网络设备。
- USB Type-A。
- 用于 Micro SIM 卡的 (link)。
- Mode 按钮。
- 带天线的型号不提供外部 (link) 的盖板。
- WPS (link)
- 集成无线模块，工作于 2.4 GHz，采用 802.11b/g/n 协议。天线增益 3（dBi）。
- 集成无线模块，工作于 5 GHz，采用 802.11a/n/ac 协议。天线增益 4（dBi）。

## 安装 {#mounting}

该设备设计用于室内，可放置在桌面上使用。

应使用 Cat5 屏蔽线缆。使用和安装此设备时，请注意最大允许暴露（MPE）安全距离，辐射源与身体之间至少保持 20 cm 距离。

## 供电 {#powering}

设备可通过适配器供电：

- 直接输入电源插孔（外径 5.5 mm、内径 2 mm，母头，中心正极插头）12-28 V DC⎓。
最大负载下的功耗可达 17 W，连接附件时可达 23 W。

## 配置 {#configuration}

应经常检查更新，以获取 RouterOS 软件的最新更新，确保最佳性能和稳定性。
RouterOS 除本文档所述内容外，还包含许多配置选项。建议从这里开始熟悉各种可用功能：https://mt.lv/help 如果无法建立 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，所有来自 Internet 端口的访问均被阻止）。
出于恢复目的，可以引导设备以重新安装，请参阅章节（链接）。

## 模式按钮 {#mode-button}

模式按钮位于设备背面右侧。
模式按钮的默认配置为 dark mode，即关闭所有 LED。可在 RouterOS 中配置该按钮，使其运行任意用户指定的脚本。

## 同步按钮 {#sync-button}

同步按钮位于设备顶部。WPS Sync 按钮若已在无线接口上配置，可用于连接新客户端。

![WPS button symbol](/img/c76f6511aa4e14f0.webp)

按住 WPS 按钮 1 – 5 秒，为无线接口启用 WPS。

## 前面板 LED 状态 {#front-led-status}

![Front LED symbols: wireless, Ethernet, system and signal strength indicators numbered 1 to 4](/img/9ba5b3e5c27a0830.webp)

- 无线网络活动。
- 以太网端口活动。
- 系统 LED，带用于指示蜂窝调制解调器状态的备用模式。
- 信号强度。

### 系统 LED 备用调制解调器模式指示 {#system-led-alternate-modem-mode-indications}

启用蜂窝调制解调器接口后，系统 LED 具有备用指示：

红色闪烁 - 未插入 SIM 卡

黄色 - 已建立 3G 模式连接

蓝色 - 已建立 LTE 模式连接

绿色 - 已建立 5G NSA 模式连接

紫色 - 已建立 5G SA 模式连接

blinking - 正在建立连接，调制解调器已注册到蜂窝网络，APN 尚未激活

## SIM 卡槽使用 {#sim-slot-usage}

![Three SIM cards: small card in an adapter, micro SIM with a check mark, large card with a cross](/img/a0db691ac4861274.webp)

SIM 卡槽设计用于 Micro SIM 卡。
Nano SIM 卡的厚度不同，不建议配合适配器使用。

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

- ADAPT1_ EU/US 开关电源，24V，1.2A。
- CAB3_ CAT5E UTP 扁平线缆，8P8C，AWG32，1.5m。
- ANT8-9_ 外置 LTE 天线。

## 天线使用 {#antenna-usage}

SMA 接口用于连接随附的 LTE 天线。

连接或断开外置天线时，必须关闭设备电源，否则可能损坏设备！

外部天线插座位于设备背面。

- 将两根天线拧到 SMA 插座上（按照图示中的说明操作）。

![Chateau 5G tightening an antenna onto an SMA connector, and the device with two antennas](/img/b135503a374e2302.webp)

## 拆下后盖以接触 PCB {#removing-back-cover-to-access-pcb}

如需接触 PCB，可拆下后盖。

- 拆下中心螺丝；
![Chateau 5G ax 背面，红色箭头指示螺丝和撬开后盖的边缘位置](/img/3c40f644b6453592.webp)
- 使用小螺丝刀在标记位置撬开后盖板；
- 沿上方继续撬开；
![Chateau 5G ax 侧视图，红色箭头指示后盖边缘](/img/ef5c2817560d190a.webp)
- 最后取下整个后盖板。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉所在地区将设备妥善运输至指定处置场所的相关流程。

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

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Mikrotīkls SIA 特此声明，无线电设备类型 D53G-5HacD2HnD-TC&RG502Q-EA 符合指令 2014/53/EU。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products

## WLAN / WCDMA / LTE / 5G

| Operating Frequency / Maximum output power Betriebsfrequenz / maximale Ausgangsleistung Fréquence de fonctionnement / puissance de sortie maximale Frequenza operativa / massima potenza di uscita Frecuencia de funcionamiento / potencia de salida máxima Рабочая частота / максимальная выходная мощность | WLAN 2.4 Ghz | 2400-2483.5 MHz / 20 dBm |
| --- | --- | --- |
| WLAN 5Ghz | 5150-5250 MHz / 23 dBm | |
| WLAN 5Ghz | 5250-5350 MHz / 20 dBm | |
| WLAN 5Ghz | 5470-5725 MHz / 27 dBm | |
| WCDMA Band I | 1922.4 MHz / 23dBm ± 2.7 dB | |
| WCDMA Band III | 1712.4 MHz / 23dBm ± 2.7 dB | |
| WCDMA Band V | 826.4 MHz / 23dBm ± 2.7 dB | |
| WCDMA Band VIII | 882.4 MHz / 23dBm ± 2.7 dB | |
| LTE Band 1 | 2100 MHz / 23dBm ± 2.7 dB | |
| LTE Band 3 | 1700 MHz / 23dBm ± 2.7 dB | |
| LTE Band 5 | 850 MHz / 23dBm ± 2.7 dB | |
| LTE Band 7 | 2600 MHz / 23dBm ± 2.7 dB | |
| LTE Band 8 | 900 MHz / 23dBm ± 2.7 dB | |
| LTE Band 20 | 800 MHz / 23dBm ± 2.7 dB | |
| LTE Band 28 | 700 MHz / 23dBm ± 2.7 dB | |
| LTE Band 32 | 1500 MHz / 23dBm ± 2.7 dB | |
| LTE Band 34 | 2000 MHz / 23dBm ± 2.7 dB | |
| LTE Band 38 | 2600 MHz / 23, 26dBm ± 2.7 dB | |
| LTE Band 40 | 2300 MHz / 23, 26dBm ± 2.7 dB | |
| LTE Band 41 | 2500 MHz / 23, 26dBm ± 2.7 dB | |
| LTE Band 42 | 3500 MHz / 23, 26dBm ± 3 dB | |
| LTE Band 43 | 3700 MHz / 23dBm ± 3 dB | |
| 5G NR Band n1 | 2100 MHz / 23dBm ± 2 dB | |
| 5G NR Band n3 | 1800 MHz / 23dBm ± 2 dB | |
| 5G NR Band n7 | 2600 MHz / 23dBm ± 2 dB | |
| 5G NR Band n8 | 900 MHz / 23dBm ± 2 dB | |
| 5G NR Band n20 | 800 MHz / 23dBm ± 2 dB | |
| 5G NR Band n28 | 700 MHz / 23dBm ± 2 dB | |
| 5G NR Band n38 | 2600 MHz / 23dBm ± 2 dB | |
| 5G NR Band n40 | 2300 MHz / 23dBm ± 2 dB | |
| 5G NR Band n41 | 2500 MHz / 26dBm ± 2 dB | |
| 5G NR Band n77 | 3700 MHz / 26dBm ± 2 dB | |
| 5G NR Band n78 | 3500 MHz / 26dBm ± 2 dB | |

本 MikroTik 设备符合 ETSI 法规规定的最大发射功率限值。详情请参阅上文的符合性声明 / Dieses MikroTik-Gerät erfüllt die maximalen Sendeleistung Grenzwerte gemäß ETSI-Vorschriften. Weitere Informationen finden Sie oben in der Konformitätserklärung / Cet appareil MikroTik respecte les limites de puissance de transmission maximale conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti di potenza massima di trasmissione in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los valores límite de potencia máxima de transmisión de acuerdo con la normativa ETSI. Para obtener información más detallada, consulte la Declaración de conformidad anterior / Это устройство MikroTik соответствует предельным значениям максимальной мощности передачи в соответствии с правилами ETSI. Для получения более подробной информации см. Декларацию соответствия выше.

![Read the instructions pictogram](/img/0561b3ba8c95a35c.webp)

本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。
