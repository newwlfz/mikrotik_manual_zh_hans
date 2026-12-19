---
title: "ATLGM&EG18-EA"
slug: /atlgm-and-eg18-ea
source: https://manual.mikrotik.com/hardware/atlgm-and-eg18-ea
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T20:27:22.131Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![ATLGM&EG18-EA](/img/f01d893fcf663533.jpg)

## [ATL LTE18 kit](https://mikrotik.com/product/atl18) (ATLGM&EG18-EA)

先进的 ATL LTE 解决方案，配备广覆盖 MIMO 4x4 天线，可在农村和城市地区实现快速、稳定的连接。充分利用您的移动网络覆盖！完整规格和宣传册请参阅 [ATL LTE18 kit 产品页面](https://mikrotik.com/product/atl18)。

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，请了解电气电路的相关危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应按照所有国家法律法规进行。
- 在任何墙面上安装接入点的所有安装方式，均须获得当地管辖机构的认可。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计用于安装在户外的立杆上。开始安装前，请仔细阅读安装说明。未使用正确的硬件和配置，或未遵循正确的操作步骤，可能对人员造成危险并损坏系统。
- 仅使用制造商认可的电源和附件，这些物品可在本产品的原包装中找到。
- 将系统连接到电源之前，请阅读安装说明。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家的法规，包括在合法频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。
- 本设备为 A 类设备。在家庭环境中，本产品可能产生无线电干扰，此时用户可能需要采取适当措施。

**射频辐射暴露：** 本 MikroTik 设备符合欧盟针对非受控环境规定的辐射暴露限制。无论职业用户还是公众，本 MikroTik 设备在安装和操作时，与身体的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

- 打开以太网端口盖板；
- 将 SIM 卡插入卡槽，芯片朝上；
- 使用以太网线将设备连接到随附 PoE 注入器的 data+power 端；
- 将 PoE 注入器的 data 端连接到计算机；
- 将电源适配器连接到 PoE 注入器；
- 使用 Web 浏览器通过 **WebFig** 或位于 https://mt.lv/winbox 的 **WinBox** 工具配置设备。打开 http://192.168.188.1 可访问 **WebFig**；对于 **WinBox**，请下载该工具，进入 **Neighbors** 选项卡并选择 MAC 地址。用户名为“**admin**”，无密码（部分型号请查看贴纸上的用户密码和无线密码）；
- 如移动网络运营商要求，请输入 PIN 码；
- 选择“Check for updates”按钮，将 RouterOS 更新到最新版本。必须插入有效的 SIM 卡并具有可用的互联网连接；
- 如需手动更新设备，请访问 mikrotik.com，选择型号，并在“Downloads”部分查找所需软件包；
- 将已下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，并重启设备；
- 将 RouterOS 软件升级到最新版本，可确保最佳性能、稳定性和安全更新；
- 设备将重启；
- 再次连接，并在 **QuickSet** 菜单中设置强密码。

![ATLGM&EG18-EA connection to a PoE injector, power outlet and computer](/img/4297e175c7b298d3.webp)

## 供电 {#powering}

- DC 输入数量 1
- DC 输入类型 PoE-in（12-57）
- 电源适配器标称电压 24 V
- 电源适配器标称电流 0.8 A
- 不含附件时最大功耗 8 W
- 最大功耗 8 W

## 安装 {#mounting}

- 将随附的金属安装环滑入天线盘背面的两个槽中。
- 将设备固定到立杆上，使以太网端口朝下。
- 使用 PH2 螺丝刀拧紧安装环。
- 使用扎带将以太网线缆固定在立杆上，距设备不超过一米，以避免线缆被从端口拉出。
- 检查安装角度和位置。
 在户外安装时，确保所有线缆开口朝下。使用 PoE 注入器和正确接地，该设备在端口盖下方配有专门设计的接地连接器。建议使用屏蔽 Cat5/6 线缆。该设备的 IP 等级为 IP54。

## 配置 {#configuration}

登录后，应在 QuickSet 菜单中选择“Check for updates”按钮，因为将 RouterOS 软件更新到最新版本可确保最佳的性能和稳定性。对于无线型号，请确保已选择设备将要使用的国家/地区，以符合当地法规。
除本文档所述内容外，RouterOS 还包含许多配置选项。建议从这里开始了解各种可能性：https://mt.lv/help 如果无法使用 IP 连接，可以使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接设备的 MAC 地址（默认情况下，来自 Internet 端口的所有访问均被阻止）。
如需恢复，可以将设备引导以重新安装，请参阅相应章节。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

![ATLGM&EG18-EA accessories: 24 V 0.8 A power adapter, Gigabit PoE injector, hose clamp](/img/f302bf1cf0939e79.webp)

## 扩展槽和端口 {#extension-slots-and-ports}

- 产品代码 ATLGM&EG18-EA
- CPU 双核 88F3720 1.2 GHz
- CPU 架构 ARM 64bit
- RAM 容量 256 MB
- RAM 类型 DDR3L
- 存储 16 MB，Flash
- 1G 以太网端口数量 1
- LTE 调制解调器 R11mL-EG18-EA
- TAC 86981604
- LTE 类别 18（1.2Gbps 下行，150Mbps 上行）
- LTE 频段 1（2100MHz） / 3（1800MHz） / 5（850MHz） / 7（2600MHz） / 8（900 MHz） / 20（800MHz） / 28（700MHz） / 38（2600MHz） / 40（2300MHz） / 41（2500MHz）
- 3G 类别 R8（42.2Mbps 下行，11.2Mbps 上行）
- 3G 频段 1（2100MHz） / 3（1800MHz） / 5（850MHz） / 8（900MHz）
- 尺寸：直径 315 mm x 深度 170 mm
- 操作系统 RouterOS，许可证级别 3
- 工作温度 -40°C 至 +70°C

## SIM 卡槽使用 {#sim-slot-usage}

![Three SIM cards: small card in an adapter, micro SIM with a check mark, large card with a cross](/img/a0db691ac4861274.webp)

SIM 卡槽专为 Micro SIM 卡设计。
Nano SIM 卡厚度不同，不建议配合转接卡使用。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 在启动期间按住此按钮，直到 LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置（共 5 秒）；
- 继续按住 5 秒，LED 变为常亮，此时松开以开启 CAP 模式。设备将开始查找 CAPsMAN 服务器（共 10 秒）；
- 或继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（共 15 秒）；
无论采用上述哪种方式，如果在设备通电前按下按钮，系统将加载备份 RouterBOOT 加载器。适用于 RouterBOOT 调试和恢复。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废物处置场。请熟悉将设备正确运输至所在地区指定处置场的程序。

### CE Declaration of Conformity

| *BG* | С настоящото Mikrotīkls SIA декларира, че този тип радиосъоръжение ATLGM&EG18-EA е в съответствие с Директива 2014/53/ЕС. Цялостният текст на ЕС декларацията за съответствие може да се намери на следния интернет адрес: https://mikrotik.com/products |
| --- | --- |
| CS | Tímto Mikrotīkls SIA prohlašuje, že typ rádiového zařízení ATLGM&EG18-EA je v souladu se směrnicí 2014/53/EU. Úplné znění EU prohlášení o shodě je k dispozici na této internetové adrese: https://mikrotik.com/products |
| DA | Hermed erklærer Mikrotīkls SIA, at radioudstyrstypen ATLGM&EG18-EA er i overensstemmelse med direktiv 2014/53/EU. EU-overensstemmelseserklæringens fulde tekst kan findes på følgende internetadresse: https://mikrotik.com/products |
| DE | Hiermit erklärt Mikrotīkls SIA, dass der Funkanlagentyp ATLGM&EG18-EA der Richtlinie 2014/53/EU entspricht. Der vollständige Text der EU-Konformitätserklärung ist unter der folgenden Internetadresse verfügbar: https://mikrotik.com/products |
| EL | Με την παρούσα ο/η Mikrotīkls SIA, δηλώνει ότι ο ραδιοεξοπλισμός ATLGM&EG18-EA πληροί την οδηγία 2014/53/ΕΕ. Το πλήρες κείμενο της δήλωσης συμμόρφωσης ΕΕ διατίθεται στην ακόλουθη ιστοσελίδα στο διαδίκτυο: https://mikrotik.com/products |
| EN | Hereby, Mikrotīkls SIA declares that the radio equipment type ATLGM&EG18-EA is in compliance with Directive 2014/53/EU. The full text of the EU declaration of conformity is available at the following internet address: https://mikrotik.com/products |
| ES | Por la presente, Mikrotīkls SIA declara que el tipo de equipo radioeléctrico ATLGM&EG18-EA es conforme con la Directiva 2014/53/UE. El texto completo de la declaración UE de conformidad está disponible en la dirección Internet siguiente: https://mikrotik.com/products |
| ET | Käesolevaga deklareerib Mikrotīkls SIA, et käesolev raadioseadme tüüp ATLGM&EG18-EA vastab direktiivi 2014/53/EL nõuetele. ELi vastavusdeklaratsiooni täielik tekst on kättesaadav järgmisel internetiaadressil: https://mikrotik.com/products |
| FI | Mikrotīkls SIA vakuuttaa, että radiolaitetyyppi ATLGM&EG18-EA on direktiivin 2014/53/EU mukainen. EU-vaatimustenmukaisuusvakuutuksen täysimittainen teksti on saatavilla seuraavassa internetosoitteessa: https://mikrotik.com/products |
| FR | Le soussigné, Mikrotīkls SIA, déclare que l'équipement radioélectrique du type ATLGM&EG18-EA est conforme à la directive 2014/53/UE. Le texte complet de la déclaration UE de conformité est disponible à l'adresse internet suivante: https://mikrotik.com/products |
| HR | Mikrotīkls SIA ovime izjavljuje da je radijska oprema tipa ATLGM&EG18-EA u skladu s Direktivom 2014/53/EU. Cjeloviti tekst EU izjave o sukladnosti dostupan je na sljedećoj internetskoj adresi: https://mikrotik.com/products |
| HU | Mikrotīkls SIA igazolja, hogy a ATLGM&EG18-EA típusú rádióberendezés megfelel a 2014/53/EU irányelvnek. Az EU-megfelelőségi nyilatkozat teljes szövege elérhető a következő internetes címen: https://mikrotik.com/products |
| IT | Il fabbricante, Mikrotīkls SIA, dichiara che il tipo di apparecchiatura radio ATLGM&EG18-EA è conforme alla direttiva 2014/53/UE. Il testo completo della dichiarazione di conformità UE è disponibile al seguente indirizzo Internet: https://mikrotik.com/products |
| IS | Hér með lýsir Mikrotīkls SIA því yfir að ATLGM&EG18-EA er í samræmi við grunnkröfur og aðrar kröfur, sem gerðar eru í tilskipun 2014/53/EU. Fullur texti ESB samræmisyfirlýsingar er að finna á eftirfarandi veffangi: https://mikrotik.com/products |
| LT | Aš, Mikrotīkls SIA, patvirtinu, kad radijo įrenginių tipas ATLGM&EG18-EA atitinka Direktyvą 2014/53/ES. Visas ES atitikties deklaracijos tekstas prieinamas šiuo interneto adresu: https://mikrotik.com/products |
| LV | Ar šo Mikrotīkls SIA deklarē, ka radioiekārta ATLGM&EG18-EA atbilst Direktīvai 2014/53/ES. Pilns ES atbilstības deklarācijas teksts ir pieejams šādā interneta vietnē: https://mikrotik.com/products |
| MT | B'dan, Mikrotīkls SIA, niddikjara li dan it-tip ta' tagħmir tar-radju ATLGM&EG18-EA huwa konformi mad-Direttiva 2014/53/UE. It-test kollu tad-dikjarazzjoni ta' konformità tal-UE huwa disponibbli f'dan l-indirizz tal-Internet li ġej: https://mikrotik.com/products |
| NL | Hierbij verklaar ik, Mikrotīkls SIA, dat het type radioapparatuur ATLGM&EG18-EA conform is met Richtlijn 2014/53/EU. De volledige tekst van de EU-conformiteitsverklaring kan worden geraadpleegd op het volgende internetadres: https://mikrotik.com/products |
| NO | Mikrotīkls SIA erklærer herved at utstyret ATLGM&EG18-EA er i samsvar med de grunnleggende krav og øvrige relevante krav i direktiv 2014/53/EU. Den fulle teksten til EU-samsvarserklæringen er tilgjengelig på følgende internettadresse: https://mikrotik.com/products |
| PL | Mikrotīkls SIA niniejszym oświadcza, że typ urządzenia radiowego ATLGM&EG18-EA jest zgodny z dyrektywą 2014/53/UE. Pełny tekst deklaracji zgodności UE jest dostępny pod następującym adresem internetowym: https://mikrotik.com/products |
| PT | O(a) abaixo assinado(a) Mikrotīkls SIA declara que o presente tipo de equipamento de rádio ATLGM&EG18-EA está em conformidade com a Diretiva 2014/53/UE. O texto integral da declaração de conformidade está disponível no seguinte endereço de Internet: https://mikrotik.com/products |
| RO | Prin prezenta, Mikrotīkls SIA declară că tipul de echipamente radio ATLGM&EG18-EA este în conformitate cu Directiva 2014/53/UE. Textul integral al declarației UE de conformitate este disponibil la următoarea adresă internet: https://mikrotik.com/products |
| SK | Mikrotīkls SIA týmto vyhlasuje, že rádiové zariadenie typu ATLGM&EG18-EA je v súlade so smernicou 2014/53/EÚ. Úplné EÚ vyhlásenie o zhode je k dispozícii na tejto internetovej adrese: https://mikrotik.com/products |
| SL | Mikrotīkls SIA potrjuje, da je tip radijske opreme ATLGM&EG18-EA skladen z Direktivo 2014/53/EU. Celotno besedilo izjave EU o skladnosti je na voljo na naslednjem spletnem naslovu: https://mikrotik.com/products |
| SV | Härmed försäkrar Mikrotīkls SIA att denna typ av radioutrustning ATLGM&EG18-EA överensstämmer med direktiv 2014/53/EU. Den fullständiga texten till EU-försäkran om överensstämmelse finns på följande webbadress: https://mikrotik.com/products |

## WLAN/LTE

| Operating Frequency / Maximum output power Betriebsfrequenz / maximale Ausgangsleistung Fréquence de fonctionnement / puissance de sortie maximale Frequenza operativa / massima potenza di uscita Frecuencia de funcionamiento / potencia de salida máxima Рабочая частота / максимальная выходная мощность | WCDMA Band I | 2100 MHz / 24dBm ± 2.7 dB |
| --- | --- | --- |
| WCDMA Band III | 1800 MHz / 24dBm ± 2.7 dB | |
| WCDMA Band V | 850 MHz / 24dBm ± 2.7 dB | |
| WCDMA Band VIII | 900 MHz / 24dBm ± 2.7 dB | |
| LTE Band 1 | 2100 MHz / 23dBm ± 2.7 dB | |
| LTE Band 3 | 1700 MHz / 23dBm ± 2.7 dB | |
| LTE Band 5 | 850 MHz / 23dBm ± 2.7 dB | |
| LTE Band 7 | 2600 MHz / 23dBm ± 2.7 dB | |
| LTE Band 8 | 900 MHz / 23dBm ± 2.7 dB | |
| LTE Band 20 | 800 MHz / 23dBm ± 2.7 dB | |
| LTE Band 28 | 700 MHz / 23dBm ± 2.7 dB | |
| LTE Band 38 | 2600 MHz / 23dBm ± 2.7 dB | |
| LTE Band 40 | 2300 MHz / 23dBm ± 2.7 dB | |

本 MikroTik 设备符合 ETSI 法规的最大 TX 功率限值。有关更多详细信息，请参阅上方的符合性声明。 This MikroTik device meets Maximum TX power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen Sendeleistungsgrenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben in der Konformitätserklärung. Nähere Informationen finden Sie oben in der Konformitätserklärung / Cet appareil MikroTik respecte les limites de puissance TX maximale via les réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik soddisfa i limiti di potenza massima TX tramite le normative ETSI. Per informazioni più dettagliate consultare la Dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia TX a través de las normas ETSI. Para obtener información más detallada, consulte la Declaración de conformidad anterior / Это устройство MikroTik соответствует ограничениям максимальной мощности передачи согласно правилам ETSI. Для получения более подробной информации см. Декларацию соответствия выше.

| **(EN) Technical Specifications / (DE) Technische Spezifikationen / (FR) Spécifications techniques /(IT) Specifiche tecniche / (ES) Especificaciones técnicas / (RU) Технические характеристики:** | | | | |
| --- | --- | --- | --- | --- |
| (EN) Product Power Input Options(DE) Produkt Stromquellen Optionen(FR) Options d'entrée d'alimentation du produit(IT) Opzioni di ingresso alimentazione del prodotto(ES) Opciones de entrada de energía del producto(RU) Параметры входной мощности продукта | (EN) DC Adapter Output Specification(DE) Ausgangsspezifikationen des Gleichstromadapters(FR) Spécifications de sortie de l'adaptateur de courant continu(IT) Specifiche di uscita dell'adattatore di corrente continua(ES) Especificaciones de salida del adaptador de corriente continua(RU) Выходные характеристики адаптера постоянного тока | (EN) IP class of the enclosure(DE) IP-Klasse des Gehäuses(FR) Classe IP du boîtier(IT) Classe IP della custodia(ES) Clase de IP del recinto(RU) Класс защиты корпуса IP | (EN) Operating Temperature(DE)Betriebstemperatur (FR) température de fonctionnement (IT) temperatura di esercizio (ES) Temperatura de funcionamiento (RU) Рабочая Температура | |
| Voltage, V | Current, A | | | |
| PoE In Ethernet Port (12 - 57 V DC) | 24 | 0.8 | IP54 | -33°..+70°C |
