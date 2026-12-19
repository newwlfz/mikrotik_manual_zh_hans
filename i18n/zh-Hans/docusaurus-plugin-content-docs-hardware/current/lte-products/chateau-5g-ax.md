---
title: "Chateau 5G ax"
slug: /chateau-5g-ax
source: https://manual.mikrotik.com/hardware/chateau-5g-ax
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T19:58:53.778Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![Chateau 5G ax](/img/3b205728dd9cd451.webp)

## [Chateau 5G ax](https://mikrotik.com/product/chateau_5g_ax) (S53UG+M-5HaxD2HaxD-TC&RG502Q-EA)

## 安全警告 {#safety-warnings}

- 操作任何设备前，需了解电路相关危险，并熟悉防止事故的标准操作规范。完整规格和宣传册请参阅 [Chateau 5G ax 产品页面](https://mikrotik.com/product/chateau_5g_ax)。
- 本产品的最终处置应按照所有国家法律法规执行。
- 设备安装必须符合当地和国家电气规范。
- 本产品设计用于室内安装。请将本产品远离水、火、潮湿或高温环境。
- 仅使用制造商认可的电源和配件，这些可在本产品的原包装中找到。
- 将系统连接到电源前，请阅读安装说明。
- 无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备故障时，请断开电源。最快的方法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

按照以下快速步骤设置设备：

![Chateau 5G ax rear ports connected to a power adapter and a computer](/img/cbc5361d4144eab4.webp)

- 将外接天线连接到 SMA 连接器（天线随包装提供，请参阅“(link)”）；
- 将 micro SIM 卡插入设备下方的插槽；

![Chateau 5G ax inserting a micro SIM card into the slot, arrow showing direction](/img/9619076cdc698366.webp)

- 将计算机连接到其中一个以太网端口；
- 将电源适配器连接到 DC 插孔；
- 设备通电且 PC 已连接到设备后，在 Web 浏览器中打开 http://192.168.88.1 开始配置（对于某些型号，请查看贴纸上的用户密码和无线密码）；
- 用户名：a*dmin，**在贴纸上查找密码**；*
- 选择右侧的“Check for updates”按钮，将 RouterOS 软件更新到最新版本，以确保最佳性能和稳定性；必须插入有效的 SIM 卡；
- 如需手动更新设备，请访问 mikrotik.com，选择型号，并在“Downloads”部分找到所需软件包；
- 在（**WebFig**）（**Files**）菜单中上传已下载的软件包，然后重启设备；
- 将 RouterOS 软件更新到最新版本可确保最佳性能、稳定性和安全更新；
- 要自定义无线网络，可在“Network Name”字段中更改 SSID；
- 在屏幕左侧的“Country”字段中选择所在国家，以应用国家法规设置；
- 在“WiFi Password”字段中设置无线网络密码，密码长度至少为 8 个字符；
- 在右下方的“Password”字段中设置路由器密码，并在“Confirm Password”字段中再次输入，下次登录时将使用该密码；
- 选择“Apply Configuration”以保存更改。

## 使用移动应用程序连接 {#connecting-with-a-mobile-app}

使用智能手机通过 WiFi 访问路由器。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 插入 SIM 卡并开启设备电源。
- 扫描二维码并选择所需操作系统。
- 安装并打开应用程序。
- 选择 Connect，通过无线网络建立与设备的连接（请查看贴纸上的无线密码）。
- 用户名为“**admin**”，无密码（对于部分型号，请查看贴纸上的用户名和无线密码）。
- 选择 Quick Setup，应用程序将通过几个简单步骤引导完成所有基本配置设置。
- 可以使用高级菜单完整配置所有必要设置。

## 扩展槽和端口 {#extension-slots-and-ports}

![Chateau 5G ax rear view with numbered ports and parts, 1 to 8](/img/448fe884f3fe7820.webp)

- (link)DC 插孔 2.0 mm。
- 五个千兆端口，支持自动交叉/直通线缆校正（Auto MDI/X）。可使用直通线或交叉线连接其他网络设备。
- USB type-A。
- (link) 用于 Micro SIM 卡。
- 模式按钮。
- 带天线的型号不提供外置 (link) 的盖板。
- WPS (link)
- 产品代码 S53UG+M-5HaxD2HaxD-TC&RG502Q-EA。
- CPU 四核 IPQ-6010 1.8 GHz。
- CPU 架构 ARM 64bit。
- RAM 容量 1 GB。
- RAM 类型 DDR3L。
- 存储 128 MB，NAND。
- 1G 以太网端口数量 4。
- 2.5G 以太网端口数量 1。
- Micro SIM 卡槽 1。
- USB 1 个 USB 3.0 type A。
- M.2 插槽数量 1。
- 交换芯片型号 IPQ-6010。
- 无线接口型号 QCN-5022（2.4 GHz）、QCN-5052（5 GHz）。
- 无线 2.4 GHz 802.11ax 双链路，5 GHz 802.11ax 双链路。
- LTE 类别 20（下行 2.0 Gbps，上行 200 Mbps）。
- LTE 调制解调器 R11mL-RG502Q-EA。
- TAC 86073604。
- 5G SA 类别：下行 4.2 Gbps，上行 900 Mbps。
- 5G NSA 类别：下行 5.0 Gbps，上行 650 Mbps。
- 3G 类别 R8（下行 42.2Mbps，上行 5.76Mbps）。
- MIMO 下行 4x4（5G SA FDD）、4x4（5G NSA FDD）、4x4（LTE FDD）。
- MIMO 上行 2x2（5G SA FDD）、1x1（5G NSA FDD）、1x1（LTE FDD）。
- 5G SA FDD 频段 1（2100MHz）/ 3（1800MHz）/ 5（850MHz）/ 7（2600MHz）/ 8（900 MHz）/ 20（800 MHz）/ 28（700 MHz）。
- 5G SA TDD 频段 38（2600MHz）/ 40（2300MHz）/ 41（2500MHz）/ 77（3700 MHz）/ 78（3500 MHz）/ 79（4700 MHz）。
- 5G NSA FDD 频段 1（2100MHz）/ 3（1800MHz）/ 5（850MHz）/ 7（2600MHz）/ 8（900 MHz）/ 20（800 MHz）/ 28（700 MHz）。
- 5G NSA TDD 频段 38（2600MHz）/ 40（2300MHz）/ 41（2500MHz）/ 77（3700 MHz）/ 78（3500 MHz）/ 79（4700 MHz）。
- LTE FDD 频段 1（2100MHz）/ 3（1800MHz）/ 5（850MHz）/ 7（2600MHz）/ 8（900 MHz）/ 18（800 MHz）/ 19（800 MHz）/ 20（800 MHz）/ 26（850MHz）/ 28（700 MHz）/ 32（1500 MHz）。
- LTE TDD 频段 34（2000 MHz）/ 38（2600MHz）/ 39（1900MHz）/ 40（2300MHz）/ 41（2500MHz）/ 42（3500MHz）/ 43（3700MHz）。
- 3G 频段 1（2100MHz）/ 3（1800MHz）/ 5（850MHz）/ 6（850 MHz）/ 8（900MHz）/ 19（800 MHz）。
- 尺寸 240 x 156 x 44 mm。
- 操作系统 RouterOS v7，许可证级别 4。
- 工作温度 -40°C 至 +70°C。

## 安装 {#mounting}

该设备设计用于室内，可放置在桌面上使用。

应使用 CAT5 屏蔽网线。使用和安装此设备时，请注意最大允许暴露量（MPE）安全距离，辐射体与身体之间的距离至少为 20 cm。

## 供电 {#powering}

- DC 输入数量 1。
- DC 插孔输入电压 12-28 V。
- 电源适配器标称电压 24 V。
- 电源适配器标称电流 1.2 A。
- 不带附件时最大功耗为 16 W。
- 最大功耗 19 W。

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
- 系统 LED。
- 信号强度。
根据系统 LED 颜色表示的蜂窝连接技术：
红色：GSM
黄色：3G
蓝色：LTE
绿色：5G NSA
紫色：5G SA

当 LTE 未连接到网络时，系统 LED 将闪烁红色，表示 LTE 连接存在问题。如果 LTE 接口被有意禁用（未使用），系统 LED 将常亮蓝色。

## SIM 卡槽使用 {#sim-slot-usage}

![Three SIM cards: small card in an adapter, micro SIM with a check mark, large card with a cross](/img/a0db691ac4861274.webp)

SIM 卡槽设计用于 Micro SIM 卡。
Nano SIM 卡的厚度不同，不建议配合适配器使用。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 在启动期间按住此按钮，直到绿色 LED 指示灯开始闪烁，然后松开按钮以重置 RouterOS 配置（总计 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开即可开启 CAP 模式。设备现在将查找 CAPsMAN 服务器（总计 10 秒）。
- 要使用 Netinstall 实用程序重新安装 RouterOS，请使设备进入 BOOTP 模式。有两种类型的引导程序可用：常规引导程序和备份引导程序。常规引导程序——开启设备电源，等待 1-2 秒，然后按住 Reset 按钮。等待系统 LED 呈绿色闪烁，然后变为常亮“On”。当绿色 LED 变为“Off”时，松开 Reset 按钮，设备将进入 BOOTP 模式。
- 备份引导程序——关闭设备电源，按住 Reset 按钮，然后开启电源。等待系统 LED 呈绿色闪烁，然后变为常亮“On”。当绿色 LED 变为“Off”时，松开 Reset 按钮，设备将使用备份引导程序进入 BOOTP 模式。
无论使用上述哪种选项，如果在向设备通电前按下按钮，系统将加载备份 RouterBOOT 加载程序。这对于 RouterBOOT 调试和恢复很有用。

NetinstallWhen 执行 Netinstall 时，请确保 ROS 文件和 Netinstall 软件均使用最新的 v7 版本。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

- ADAPT1_ EU/US 开关电源 24V，1.2A。
- CAB3_ CAT5E UTP 扁平网线，8P8C，AWG32，1.5m。

## 天线使用 {#antenna-usage}

SMA 接头用于随附且已连接的 LTE 天线。

连接天线前请先关闭设备，否则可能损坏设备！

外部天线插座位于设备背面。

- 将两根天线拧到 SMA 插座上（按照图示中的说明操作）。

![Chateau 5G ax tightening an external antenna onto an SMA connector](/img/7230db2d2f966b3d.webp)

## 拆下后盖以接触 PCB {#removing-back-cover-to-access-pcb}

如需接触 PCB，可拆下后盖。

- Remove center screw;
![Chateau 5G ax rear with red arrows at the screw and the edges to pry the back cover](/img/3c40f644b6453592.webp)
- Use a small screwdriver to pry open backplate in marked spots;
- Continue to pry it open by going up;
![Chateau 5G ax side view with red arrows at the back cover edge](/img/ef5c2817560d190a.webp)
- At the end lift off the whole backplate.

## Operating system support

The device supports RouterOS v7 and above. The specific factory-installed version is listed in `/system resource`. Other operating systems have not been tested.

To avoid pollution of the environment, separate the device from household waste and dispose of it in a safe manner, such as at designated waste disposal sites. Familiarize yourself with the procedures for the proper transportation of the equipment to the designated disposal sites in your area.

### UKCA marking

![UKCA mark](/img/387853c20d5a4c82.gif)

### CE Declaration of Conformity

| BG | С настоящото Mikrotīkls SIA декларира, че този тип радиосъоръжение S53UG+M-5HaxD2HaxD-TC&RG502Q-EA е в съответствие с Директива 2014/53/ЕС. Цялостният текст на ЕС декларацията за съответствие може да се намери на следния интернет адрес: https://mikrotik.com/products |
| --- | --- |
| CS | Tímto Mikrotīkls SIA prohlašuje, že typ rádiového zařízení S53UG+M-5HaxD2HaxD-TC&RG502Q-EA je v souladu se směrnicí 2014/53/EU. Úplné znění EU prohlášení o shodě je k dispozici na této internetové adrese: https://mikrotik.com/products |
| DA | Hermed erklærer Mikrotīkls SIA, at radioudstyrstypen S53UG+M-5HaxD2HaxD-TC&RG502Q-EA er i overensstemmelse med direktiv 2014/53/EU. EU-overensstemmelseserklæringens fulde tekst kan findes på følgende internetadresse: https://mikrotik.com/products |
| DE | Hiermit erklärt Mikrotīkls SIA, dass der Funkanlagentyp S53UG+M-5HaxD2HaxD-TC&RG502Q-EA der Richtlinie 2014/53/EU entspricht. Der vollständige Text der EU-Konformitätserklärung ist unter der folgenden Internetadresse verfügbar: https://mikrotik.com/products |
| EL | Με την παρούσα ο/η Mikrotīkls SIA, δηλώνει ότι ο ραδιοεξοπλισμός S53UG+M-5HaxD2HaxD-TC&RG502Q-EA πληροί την οδηγία 2014/53/ΕΕ. Το πλήρες κείμενο της δήλωσης συμμόρφωσης ΕΕ διατίθεται στην ακόλουθη ιστοσελίδα στο διαδίκτυο: https://mikrotik.com/products |
| EN | Hereby, Mikrotīkls SIA declares that the radio equipment type S53UG+M-5HaxD2HaxD-TC&RG502Q-EA is in compliance with Directive 2014/53/EU. The full text of the EU declaration of conformity is available at the following internet address: https://mikrotik.com/products |
| ES | Por la presente, Mikrotīkls SIA declara que el tipo de equipo radioeléctrico S53UG+M-5HaxD2HaxD-TC&RG502Q-EA es conforme con la Directiva 2014/53/UE. El texto completo de la declaración UE de conformidad está disponible en la dirección Internet siguiente: https://mikrotik.com/products |
| ET | Käesolevaga deklareerib Mikrotīkls SIA, et käesolev raadioseadme tüüp S53UG+M-5HaxD2HaxD-TC&RG502Q-EA vastab direktiivi 2014/53/EL nõuetele. ELi vastavusdeklaratsiooni täielik tekst on kättesaadav järgmisel internetiaadressil: https://mikrotik.com/products |
| FI | Mikrotīkls SIA vakuuttaa, että radiolaitetyyppi S53UG+M-5HaxD2HaxD-TC&RG502Q-EA on direktiivin 2014/53/EU mukainen. EU-vaatimustenmukaisuusvakuutuksen täysimittainen teksti on saatavilla seuraavassa internetosoitteessa: https://mikrotik.com/products |
| FR | Le soussigné, Mikrotīkls SIA, déclare que l'équipement radioélectrique du type S53UG+M-5HaxD2HaxD-TC&RG502Q-EA est conforme à la directive 2014/53/UE. Le texte complet de la déclaration UE de conformité est disponible à l'adresse internet suivante: https://mikrotik.com/products |
| HR | Mikrotīkls SIA ovime izjavljuje da je radijska oprema tipa S53UG+M-5HaxD2HaxD-TC&RG502Q-EA u skladu s Direktivom 2014/53/EU. Cjeloviti tekst EU izjave o sukladnosti dostupan je na sljedećoj internetskoj adresi: https://mikrotik.com/products |
| HU | Mikrotīkls SIA igazolja, hogy a S53UG+M-5HaxD2HaxD-TC&RG502Q-EA típusú rádióberendezés megfelel a 2014/53/EU irányelvnek. Az EU-megfelelőségi nyilatkozat teljes szövege elérhető a következő internetes címen: https://mikrotik.com/products |
| IT | Il fabbricante, Mikrotīkls SIA, dichiara che il tipo di apparecchiatura radio S53UG+M-5HaxD2HaxD-TC&RG502Q-EA è conforme alla direttiva 2014/53/UE. Il testo completo della dichiarazione di conformità UE è disponibile al seguente indirizzo Internet: https://mikrotik.com/products |
| IS | Hér með lýsir Mikrotīkls SIA því yfir að S53UG+M-5HaxD2HaxD-TC&RG502Q-EA er í samræmi við grunnkröfur og aðrar kröfur, sem gerðar eru í tilskipun 2014/53/EU. Fullur texti ESB samræmisyfirlýsingar er að finna á eftirfarandi veffangi: https://mikrotik.com/products |
| LT | Aš, Mikrotīkls SIA, patvirtinu, kad radijo įrenginių tipas S53UG+M-5HaxD2HaxD-TC&RG502Q-EA atitinka Direktyvą 2014/53/ES. Visas ES atitikties deklaracijos tekstas prieinamas šiuo interneto adresu: https://mikrotik.com/products |
| LV | Ar šo Mikrotīkls SIA deklarē, ka radioiekārta S53UG+M-5HaxD2HaxD-TC&RG502Q-EA atbilst Direktīvai 2014/53/ES. Pilns ES atbilstības deklarācijas teksts ir pieejams šādā interneta vietnē: https://mikrotik.com/products |
| MT | B'dan, Mikrotīkls SIA, niddikjara li dan it-tip ta' tagħmir tar-radju S53UG+M-5HaxD2HaxD-TC&RG502Q-EA huwa konformi mad-Direttiva 2014/53/UE. It-test kollu tad-dikjarazzjoni ta' konformità tal-UE huwa disponibbli f'dan l-indirizz tal-Internet li ġej: https://mikrotik.com/products |
| NL | Hierbij verklaar ik, Mikrotīkls SIA, dat het type radioapparatuur S53UG+M-5HaxD2HaxD-TC&RG502Q-EA conform is met Richtlijn 2014/53/EU. De volledige tekst van de EU-conformiteitsverklaring kan worden geraadpleegd op het volgende internetadres: https://mikrotik.com/products |
| NO | Mikrotīkls SIA erklærer herved at utstyret S53UG+M-5HaxD2HaxD-TC&RG502Q-EA er i samsvar med de grunnleggende krav og øvrige relevante krav i direktiv 2014/53/EU. Den fulle teksten til EU-samsvarserklæringen er tilgjengelig på følgende internettadresse: https://mikrotik.com/products |
| PL | Mikrotīkls SIA niniejszym oświadcza, że typ urządzenia radiowego S53UG+M-5HaxD2HaxD-TC&RG502Q-EA jest zgodny z dyrektywą 2014/53/UE. Pełny tekst deklaracji zgodności UE jest dostępny pod następującym adresem internetowym: https://mikrotik.com/products |
| PT | O(a) abaixo assinado(a) Mikrotīkls SIA declara que o presente tipo de equipamento de rádio S53UG+M-5HaxD2HaxD-TC&RG502Q-EA está em conformidade com a Diretiva 2014/53/UE. O texto integral da declaração de conformidade está disponível no seguinte endereço de Internet: https://mikrotik.com/products |
| RO | Prin prezenta, Mikrotīkls SIA declară că tipul de echipamente radio S53UG+M-5HaxD2HaxD-TC&RG502Q-EA este în conformitate cu Directiva 2014/53/UE. Textul integral al declarației UE de conformitate este disponibil la următoarea adresă internet: https://mikrotik.com/products |
| SK | Mikrotīkls SIA týmto vyhlasuje, že rádiové zariadenie typu S53UG+M-5HaxD2HaxD-TC&RG502Q-EA je v súlade so smernicou 2014/53/EÚ. Úplné EÚ vyhlásenie o zhode je k dispozícii na tejto internetovej adrese: https://mikrotik.com/products |
| SL | Mikrotīkls SIA potrjuje, da je tip radijske opreme S53UG+M-5HaxD2HaxD-TC&RG502Q-EA skladen z Direktivo 2014/53/EU. Celotno besedilo izjave EU o skladnosti je na voljo na naslednjem spletnem naslovu: https://mikrotik.com/products |
| SV | Härmed försäkrar Mikrotīkls SIA att denna typ av radioutrustning S53UG+M-5HaxD2HaxD-TC&RG502Q-EA överensstämmer med direktiv 2014/53/EU. Den fullständiga texten till EU-försäkran om överensstämmelse finns på följande webbadress: https://mikrotik.com/products |

## WLAN/WCDMA/LTE

| Operating Frequency / Maximum output power Betriebsfrequenz / maximale Ausgangsleistung Fréquence de fonctionnement / puissance de sortie maximale Frequenza operativa / massima potenza di uscita Frecuencia de funcionamiento / potencia de salida máxima Рабочая частота / максимальная выходная мощность | WCDMA I | 1922.4 MHz / 23dBm ± 2.7 dB |
| --- | --- | --- |
| WCDMA III | 1712.4 MHz / 23dBm ± 2.7 dB | |
| WCDMA V | 826.4 MHz / 23dBm ± 2.7 dB | |
| WCDMA VIII | 882.4 MHz / 23dBm ± 2.7 dB | |
| WLAN | 2400-2483.5 MHz / 20dBm | |
| WLAN | 5150-5250 MHz / 23 dBm | |
| WLAN | 5250-5350 MHz / 20 dBm | |
| WLAN | 5470-5725 MHz / 27 dBm | |
| WLAN | 5725-5825 MHz / 30 dBm | |
| LTE Band 1 | 2100 MHz / 23dBm ± 2.7 dB | |
| LTE Band 3 | 1800 MHz / 23dBm ± 2.7 dB | |
| LTE Band 5 | 850 MHz / 23dBm ± 2.7 dB | |
| LTE Band 7 | 2600 MHz / 23dBm ± 2.7 dB | |
| LTE Band 8 | 900 MHz / 23dBm ± 2.7 dB | |
| LTE Band 20 | 800 MHz / 23dBm ± 2.7 dB | |
| LTE Band 28 | 700 MHz / 23dBm ± 2.7 dB | |
| LTE Band 32 | 1500 MHz / 23dBm ± 2.7 dB | |
| LTE Band 34 | 2000 MHz / 23dBm ± 2.7 dB | |
| LTE Band 38 | 2600 MHz / 23dBm ± 2.7 dB | |
| LTE Band 40 | 2300 MHz / 23dBm ± 2.7 dB | |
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

This MikroTik device meets Maximum TX power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen Sendeleistungsgrenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben in der Konformitätserklärung. Nähere Informationen finden Sie oben in der Konformitätserklärung / Cet appareil MikroTik respecte les limites de puissance TX maximale via les réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik soddisfa i limiti di potenza massima TX tramite le normative ETSI. Per informazioni più dettagliate consultare la Dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia TX a través de las normas ETSI. Para obtener información más detallada, consulte la Declaración de conformidad anterior / Это устройство MikroTik соответствует ограничениям максимальной мощности передачи согласно правилам ETSI. Для получения более подробной информации см. Декларацию соответствия выше.

The WLAN function for this device is restricted to indoor use only when operating in the 5150 to 5350 MHz frequency range. / Die WLAN-Funktion dieses Geräts ist nur für die Verwendung in Innenräumen im Frequenzbereich 5150 bis 5350 MHz beschränkt. / La fonction WLAN de cet appareil est limitée à une utilisation en intérieur uniquement lorsqu'il fonctionne dans la gamme de fréquences 5150 à 5350 MHz. / La funzione WLAN per questo dispositivo è limitata all'uso interno solo quando si opera nella gamma di frequenza da 5150 a 5350 MHz. / La función WLAN para este dispositivo está restringida al uso en interiores solo cuando se opera en el rango de frecuencia de 5150 a 5350 MHz. / Функция WLAN для этого устройства ограничена использованием внутри помещения только при работе в диапазоне частот от 5150 до 5350 МГц.

![Table of country codes with a book icon marked with an exclamation mark](/img/6250b391e18aff84.webp)

| **(EN) Technical Specifications / (DE) Technische Spezifikationen / (FR) Spécifications techniques /(IT) Specifiche tecniche / (ES) Especificaciones técnicas / (RU) Технические характеристики:** | | | | |
| --- | --- | --- | --- | --- |
| (EN) Product Power Input Options(DE) Produkt Stromquellen Optionen(FR) Options d'entrée d'alimentation du produit(IT) Opzioni di ingresso alimentazione del prodotto(ES) Opciones de entrada de energía del producto(RU) Параметры входной мощности продукта | (EN) DC Adapter Output Specification(DE) Ausgangsspezifikationen des Gleichstromadapters(FR) Spécifications de sortie de l'adaptateur de courant continu(IT) Specifiche di uscita dell'adattatore di corrente continua(ES) Especificaciones de salida del adaptador de corriente continua(RU) Выходные характеристики адаптера постоянного тока | (EN) IP class of the enclosure(DE) IP-Klasse des Gehäuses(FR) Classe IP du boîtier(IT) Classe IP della custodia(ES) Clase de IP del recinto(RU) Класс защиты корпуса IP | (EN) Operating Temperature(DE)Betriebstemperatur (FR) température de fonctionnement (IT) temperatura di esercizio (ES) Temperatura de funcionamiento (RU) Рабочая Температура | |
| Voltage, V | Current, A | | | |
| DC Jack (12 - 28 V DC) | 24 | 1.5 | IP20 | ±0°..+70°C |
