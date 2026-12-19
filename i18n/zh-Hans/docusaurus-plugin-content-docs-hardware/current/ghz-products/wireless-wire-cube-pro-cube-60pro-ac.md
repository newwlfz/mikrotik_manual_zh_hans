---
title: "Wireless Wire Cube Pro、Cube 60Pro ac"
slug: /wireless-wire-cube-pro-cube-60pro-ac
source: https://manual.mikrotik.com/hardware/wireless-wire-cube-pro-cube-60pro-ac
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T16:33:41.165Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "Wireless Wire Cube Pro、Cube 60Pro ac"
---

本指南可下载为 <a href="/assets/files/wireless-wire-cube-pro-cube-60pro-ac-889a62896c29b26e4aedf29c520d0dd4.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![Two Cube 60Pro ac units mounted on poles](/img/2a56acfbac220108.jpg) ![Cube 60Pro ac mounted on a pole with the Ethernet cable attached](/img/854233100a314cf7.webp)

:::info[本文涵盖以下内容]

- **[Wireless Wire Cube Pro](https://mikrotik.com/product/wireless_wire_cube_pro)**（CubeG-5ac60aypair）
- **[Cube 60Pro ac](https://mikrotik.com/product/cube_60pro_ac)**（CubeG-5ac60ay）
:::

客户有责任遵守当地国家/地区的法规，包括在法定频率信道内运行、输出功率、线缆要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，请了解与电路相关的危险，并熟悉防止事故的常规做法。
- 本产品的最终处置应遵循所有国家和地区的法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本设备设计用于安装在机架中。开始安装前，请仔细阅读安装说明。使用错误的硬件或未遵循正确的操作步骤，可能导致人员处于危险境地并损坏系统。
- 本产品设计用于室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商认可的电源和附件，这些内容可在本产品的原包装中找到。
- 将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险由您自行承担！
- 如果设备发生故障，请断开其电源。最快的做法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家/地区法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。
- 这是 A 类设备。在居住环境中，本产品可能造成无线电干扰，此时用户可能需要采取适当的措施。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备安装和运行时，与您的身体、职业用户或公众的距离不得小于 21 厘米。

## 快速入门 {#quickstart}

- 使用以太网线将设备连接到随附的 PoE 供电器；
- 将 PoE 供电器连接到 PC 或网络交换机；
- 将电源适配器连接到 PoE 供电器；
- 下载 WinBox 配置工具 https://mt.lv/winbox，打开 WinBox 并连接到设备；
- 默认 IP：`192.168.88.2`/`192.168.88.3`，用户名：**admin**，密码请查看标签；
- 从 https://mikrotik.com/download 下载最新的 RouterOS 软件；
- 选择 ARM 软件包，并将其保存到 PC；
- 打开 WinBox 并上传已下载的软件包，将其拖放到任意窗口中；
- 重启设备；
- 再次连接，在 Wireless 菜单的 W60G 选项卡中选择您的区域，并在 **QuickSet** 菜单中设置您的国家/地区，以应用国家/地区法规设置。
*如果设备发生 RX 阻塞情况，设备将在几秒后恢复信号。*

## 配置 {#configuration}

登录后，建议在 QuickSet 菜单中点击“Check for updates”按钮，因为将 RouterOS 软件更新到最新版本可确保最佳性能和稳定性。对于无线型号，请确保已选择设备使用所在的国家/地区，以符合当地法规。
除本文档所述内容外，RouterOS 还包含许多配置选项。建议从这里开始熟悉各种功能：https://mt.lv/help 如果无法建立 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自 Internet 端口的所有访问均被阻止）。
为便于恢复，可以从网络启动设备（参见 ）。
如果设备失去连接，请等待几秒钟，设备将自动恢复连接。

## 组装和安装 {#assembly-and-mounting}

可将设备安装在垂直或水平的杆上。最大杆直径为 51 mm。

本设备的安装和配置应由经过认证的人员完成。

选择所需位置，设备需要精确调节以获得最佳性能。

- 将随附的安装支架固定到桅杆上，并用螺丝刀拧紧。
- 将设备安装到安装支架上，并使用随附工具固定。

![Cube 60Pro ac bracket on a pole secured with a clamp and screwdriver](/img/d8bcf5eb7f7a756c.webp)

尽管该设备的 IP 防护等级为 IP66，但在户外安装时，请确保所有线缆开口朝下。建议使用 PoE 注入器，并使用 Cat6 屏蔽线缆进行正确接地。使用和安装本设备时，请注意最大允许暴露量（MPE）安全距离，辐射体与人体之间至少保持 20 cm 距离。

## 供电 {#powering}

该设备可通过 Passive PoE 注入器（随附一个电源和一个 PoE 注入器）接受 DC ⎓ 供电，并支持 18-48 V DC ⎓ 输入，最大负载功耗为 13 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 PoE+DATA 端口。
- 将本地网络 (LAN) 的以太网线连接到 PoE 适配器。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 扩展槽和端口 {#extension-slots-and-ports}

- 产品代码 CubeG-5ac60ay / CubeG-5ac60ay-SA
- CPU 4 核 IPQ-4019 716 MHz
- RAM 容量 256 MB
- 存储 64 MB 闪存
- 1G 以太网端口数量 1
- 无线 5 GHz 802.11a/n/ac
- 无线链数 1
- 5 GHz 天线增益（dBi）11.5
- 5 GHz 天线波束宽度 35°
- 60 GHz 天线波束宽度 11°（CubeG-5ac60ay）；60°（CubeG-5ac60ay-SA）
- GPS MT3337V
- WiGig 芯片组 QCA6438
- WiGig 天线模块 SWL-QD46
- 支持的协议 MikroTik 802.11ad / 802.11ay
- 最大 EIRP（dBm）40
- 尺寸 115 x 95 x 82 mm（CubeG-5ac60ay）115 x 211 x 90 mm（Cube G-5ac60ay-SA）
- 工作温度 -40°C 至 +70°C
- 操作系统 RouterOS，许可证级别 4

## Reset 按钮 {#reset-button}

![Cube 60Pro ac rear with the Ethernet port and reset button marked by red boxes](/img/391fce45bfed655b.webp)

routerBOOT 复位按钮具有以下功能。按住按钮并接通电源，然后：

- 当绿色 LED 开始闪烁时松开按钮，将 RouterOS 配置重置为默认值。
- 当 LED 变为绿色常亮时松开按钮，清除所有配置和默认设置。
- 当 LED 熄灭后（约 20 秒）松开按钮，使设备查找 Netinstall 服务器（通过网络重新安装 RouterOS 时需要）。
无论使用上述哪种选项，如果在设备通电前按下按钮，系统将加载备份 RouterBOOT 加载器。适用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

![Accessories: 24 V 0.8 A power adapter, PoE injector and hose clamp](/img/5ba5d44e172ad3af.webp)

## 操作系统支持 {#operating-system-support}

设备支持 RouterOS 软件版本 *v6.49.5*。出厂预装的版本号可在 RouterOS 菜单 /system resource 中查看。其他操作系统尚未测试。

### Federal Communication Commission Interference Statement

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

FCC ID: TV7CB5A60Y

本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境提供合理保护，防止有害干扰。

本设备产生、使用并可辐射射频能量，如未按说明书安装和使用，可能对无线电通信造成有害干扰。在居住区使用本设备很可能造成有害干扰，在此情况下，用户需自行承担费用纠正干扰。

FCC 警告：未经合规责任方明确批准的任何变更或改装，都可能导致用户失去操作本设备的权限。

本设备符合 FCC 规则第 15 部分的规定。其运行须满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致意外运行的干扰。

除非符合 FCC CFR §15.255 (b) 中列出的条件，否则不得在航空器上操作本设备。

重要提示：
FCC 辐射暴露声明：
本设备符合 FCC 针对非受控环境规定的辐射暴露限值。安装和使用本设备时，辐射体与身体之间应保持至少 20 cm 的距离。
连接外围设备的所有线缆必须采用屏蔽并接地。使用未屏蔽、未接地的线缆连接外围设备进行操作，可能对无线电和电视接收造成干扰。

### Innovation, Science and Economic Development Canada

IC: 7442A-CB5A60Y

本设备包含符合加拿大创新、科学和经济发展部免许可 RSS 标准的免许可发射器/接收器。操作须符合以下两个条件：(1) 本设备不得造成干扰。(2) 本设备必须接受任何干扰，包括可能导致设备运行异常的干扰。

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes : 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

本 A 类数字设备符合加拿大 ICES-003。

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

在 5150–5250 MHz 频段内工作的设备仅限室内使用，以降低对同信道移动卫星系统产生有害干扰的可能性。

在 5 150 至 5 250 MHz 频段内工作的设备仅限室内使用，以降低对使用相同信道的移动卫星系统产生有害干扰的风险。

除 ISED RSS-210 附录 J.1 中列出的条件外，不得在飞机上操作本设备。

除 ISED RSS-210 附录 J.1 中列出的条件外，不得在飞机上使用本设备。

重要提示：
IC 辐射暴露声明：
本设备符合 IC RSS-102 针对非受控环境规定的辐射暴露限值。安装和操作本设备时，辐射体与人体之间应保持至少 20cm 的距离。
Cet équipement est conforme aux limites d'exposition aux rayonnements IC établies pour un environnement non contrôlé. Cet équipement doit être installé et utilisé avec un minimum de 20cm de distance entre la source de rayonnement et votre corps.

### UKCA marking

![UKCA mark](/img/387853c20d5a4c82.gif)

### CE Declaration of Conformity

| *BG* | С настоящото Mikrotīkls SIA декларира, че този тип радиосъоръжение CubeG-5ac60ay, CubeG-5ac60ay-SA е в съответствие с Директива 2014/53/ЕС. Цялостният текст на ЕС декларацията за съответствие може да се намери на следния интернет адрес: https://mikrotik.com/products |
| --- | --- |
| CS | Tímto Mikrotīkls SIA prohlašuje, že typ rádiového zařízení CubeG-5ac60ay, CubeG-5ac60ay-SA je v souladu se směrnicí 2014/53/EU. Úplné znění EU prohlášení o shodě je k dispozici na této internetové adrese: https://mikrotik.com/products |
| DA | Hermed erklærer Mikrotīkls SIA , at radioudstyrstypen CubeG-5ac60ay, CubeG-5ac60ay-SA er i overensstemmelse med direktiv 2014/53/EU. EU-overensstemmelseserklæringens fulde tekst kan findes på følgende internetadresse: https://mikrotik.com/products |
| DE | Hiermit erklärt Mikrotīkls SIA , dass der Funkanlagentyp CubeG-5ac60ay, CubeG-5ac60ay-SA der Richtlinie 2014/53/EU entspricht. Der vollständige Text der EU-Konformitätserklärung ist unter der folgenden Internetadresse verfügbar: https://mikrotik.com/products |
| EL | Με την παρούσα ο/η Mikrotīkls SIA , δηλώνει ότι ο ραδιοεξοπλισμός CubeG-5ac60ay, CubeG-5ac60ay-SA πληροί την οδηγία 2014/53/ΕΕ. Το πλήρες κείμενο της δήλωσης συμμόρφωσης ΕΕ διατίθεται στην ακόλουθη ιστοσελίδα στο διαδίκτυο: https://mikrotik.com/products |
| EN | Hereby, Mikrotīkls SIA declares that the radio equipment type CubeG-5ac60ay, CubeG-5ac60ay-SA is in compliance with Directive 2014/53/EU. The full text of the EU declaration of conformity is available at the following internet address: https://mikrotik.com/products |
| ES | Por la presente, Mikrotīkls SIA declara que el tipo de equipo radioeléctrico CubeG-5ac60ay, CubeG-5ac60ay-SA es conforme con la Directiva 2014/53/UE. El texto completo de la declaración UE de conformidad está disponible en la dirección Internet siguiente: https://mikrotik.com/products |
| ET | Käesolevaga deklareerib Mikrotīkls SIA , et käesolev raadioseadme tüüp CubeG-5ac60ay, CubeG-5ac60ay-SA vastab direktiivi 2014/53/EL nõuetele. ELi vastavusdeklaratsiooni täielik tekst on kättesaadav järgmisel internetiaadressil: https://mikrotik.com/products |
| FI | Mikrotīkls SIA vakuuttaa, että radiolaitetyyppi CubeG-5ac60ay, CubeG-5ac60ay-SA on direktiivin 2014/53/EU mukainen. EU-vaatimustenmukaisuusvakuutuksen täysimittainen teksti on saatavilla seuraavassa internetosoitteessa: https://mikrotik.com/products |
| FR | Le soussigné, Mikrotīkls SIA , déclare que l'équipement radioélectrique du type CubeG-5ac60ay, CubeG-5ac60ay-SA est conforme à la directive 2014/53/UE. Le texte complet de la déclaration UE de conformité est disponible à l'adresse internet suivante: https://mikrotik.com/products |
| HR | Mikrotīkls SIA ovime izjavljuje da je radijska oprema tipa CubeG-5ac60ay, CubeG-5ac60ay-SA u skladu s Direktivom 2014/53/EU. Cjeloviti tekst EU izjave o sukladnosti dostupan je na sljedećoj internetskoj adresi: https://mikrotik.com/products |
| HU | Mikrotīkls SIA igazolja, hogy a CubeG-5ac60ay, CubeG-5ac60ay-SA típusú rádióberendezés megfelel a 2014/53/EU irányelvnek. Az EU-megfelelőségi nyilatkozat teljes szövege elérhető a következő internetes címen: https://mikrotik.com/products |
| IT | Il fabbricante, Mikrotīkls SIA , dichiara che il tipo di apparecchiatura radio CubeG-5ac60ay, CubeG-5ac60ay-SA è conforme alla direttiva 2014/53/UE. Il testo completo della dichiarazione di conformità UE è disponibile al seguente indirizzo Internet: https://mikrotik.com/products |
| IS | Hér með lýsir Mikrotīkls SIA því yfir að CubeG-5ac60ay, CubeG-5ac60ay-SA er í samræmi við grunnkröfur og aðrar kröfur, sem gerðar eru í tilskipun 2014/53/EU. Fullur texti ESB samræmisyfirlýsingar er að finna á eftirfarandi veffangi: https://mikrotik.com/products |
| LT | Aš, Mikrotīkls SIA , patvirtinu, kad radijo įrenginių tipas CubeG-5ac60ay, CubeG-5ac60ay-SA atitinka Direktyvą 2014/53/ES. Visas ES atitikties deklaracijos tekstas prieinamas šiuo interneto adresu: https://mikrotik.com/products |
| LV | Ar šo Mikrotīkls SIA deklarē, ka radioiekārta CubeG-5ac60ay, CubeG-5ac60ay-SA atbilst Direktīvai 2014/53/ES. Pilns ES atbilstības deklarācijas teksts ir pieejams šādā interneta vietnē: https://mikrotik.com/products |
| MT | B'dan, Mikrotīkls SIA , niddikjara li dan it-tip ta' tagħmir tar-radju CubeG-5ac60ay, CubeG-5ac60ay-SA huwa konformi mad-Direttiva 2014/53/UE. It-test kollu tad-dikjarazzjoni ta' konformità tal-UE huwa disponibbli f'dan l-indirizz tal-Internet li ġej: https://mikrotik.com/products |
| NL | Hierbij verklaar ik, Mikrotīkls SIA , dat het type radioapparatuur CubeG-5ac60ay, CubeG-5ac60ay-SA conform is met Richtlijn 2014/53/EU. De volledige tekst van de EU-conformiteitsverklaring kan worden geraadpleegd op het volgende internetadres: https://mikrotik.com/products |
| NO | Mikrotīkls SIA erklærer herved at utstyret CubeG-5ac60ay, CubeG-5ac60ay-SA er i samsvar med de grunnleggende krav og øvrige relevante krav i direktiv 2014/53/EU. Den fulle teksten til EU-samsvarserklæringen er tilgjengelig på følgende internettadresse: https://mikrotik.com/products |
| PL | Mikrotīkls SIA niniejszym oświadcza, że typ urządzenia radiowego CubeG-5ac60ay, CubeG-5ac60ay-SA jest zgodny z dyrektywą 2014/53/UE. Pełny tekst deklaracji zgodności UE jest dostępny pod następującym adresem internetowym: https://mikrotik.com/products |
| PT | O(a) abaixo assinado(a) Mikrotīkls SIA declara que o presente tipo de equipamento de rádio CubeG-5ac60ay, CubeG-5ac60ay-SA está em conformidade com a Diretiva 2014/53/UE. O texto integral da declaração de conformidade está disponível no seguinte endereço de Internet: https://mikrotik.com/products |
| RO | Prin prezenta, Mikrotīkls SIA declară că tipul de echipamente radio CubeG-5ac60ay, CubeG-5ac60ay-SA este în conformitate cu Directiva 2014/53/UE. Textul integral al declarației UE de conformitate este disponibil la următoarea adresă internet: https://mikrotik.com/products |
| SK | Mikrotīkls SIA týmto vyhlasuje, že rádiové zariadenie typu CubeG-5ac60ay, CubeG-5ac60ay-SA je v súlade so smernicou 2014/53/EÚ. Úplné EÚ vyhlásenie o zhode je k dispozícii na tejto internetovej adrese: https://mikrotik.com/products |
| SL | Mikrotīkls SIA potrjuje, da je tip radijske opreme CubeG-5ac60ay, CubeG-5ac60ay-SA skladen z Direktivo 2014/53/EU. Celotno besedilo izjave EU o skladnosti je na voljo na naslednjem spletnem naslovu: https://mikrotik.com/products |
| SV | Härmed försäkrar Mikrotīkls SIA att denna typ av radioutrustning CubeG-5ac60ay, CubeG-5ac60ay-SA överensstämmer med direktiv 2014/53/EU. Den fullständiga texten till EU-försäkran om överensstämmelse finns på följande webbadress: https://mikrotik.com/products |

本设备符合 ETSI 法规规定的最大发射功率限值。频率为 5470-5725MHz，最大发射功率低于 27dBm。在欧盟，频率和最大发射功率如下所示：57 - 66 GHz：34.02 dBm。60 GHz 频段的工作模式：58.32 GHz、60.48 GHz、62.64 GHz。本设备已通过认证，可在户外用于点对多点应用。在以下国家/地区，本设备不能用于固定点对点应用：

![Restriction pictogram with the countries it applies to: AT, BE, BG, CH, CY, CZ, DE, DK, EE, EL, ES, FI, FR, HR, HU, IE, IS, IT, LI, LT, LU, LV, MT, NL, NO, PL, PT, RO, SE, SI, SK, TR and UK (NI)](/img/01438e2d9209ce7d.webp)

### WiGig

| Operational channels / Maximum output power Betriebskanäle / maximale Ausgangsleistung Canaux opérationnels / puissance de sortie maximale Canali operativi / massima potenza di uscita Canales operacionales / potencia de salida máxima Операционные каналы / максимальная выходная мощность | 58.32 GHz / &lt;40 dBm |
| --- | --- |
| 60.48 GHz / &lt;40 dBm | |
| 62.64 GHz / &lt;40 dBm | |

## WLAN

| Operating Frequency / Maximum output power Betriebsfrequenz / maximale Ausgangsleistung Fréquence de fonctionnement / puissance de sortie maximale Frequenza operativa / massima potenza di uscita Frecuencia de funcionamiento / potencia de salida máxima Рабочая частота / максимальная выходная мощность | 5470-5725 MHz / 27 dBm |
| --- | --- |

| **(EN) Technical Specifications / (DE) Technische Spezifikationen / (FR) Spécifications techniques / (IT) Specifiche tecniche / (ES) Especificaciones técnicas / (RU) Технические характеристики:** | | | | |
| --- | --- | --- | --- | --- |
| (EN) Product Power Input Options (DE) Produkt Stromquellen Optionen (FR) Options d'entrée d'alimentation du produit (IT) Opzioni di ingresso alimentazione del prodotto (ES) Opciones de entrada de energía del producto (RU) Варианты входной мощности продукта | (EN) DC Adapter Output Specification (DE) Ausgangsspezifikationen des Gleichstromadapters (FR) Spécifications de sortie de l'adaptateur de courant continu (IT) Specifiche di uscita dell'adattatore di corrente continua (ES) Especificaciones de salida del adaptador de corriente continua (RU) Выходные характеристики адаптера постоянного тока | (EN) IP class of the enclosure (DE) IP-Klasse des Gehäuses (FR) Classe IP du boîtier (IT) Classe IP della custodia (ES) Clase de IP del recinto (RU) Класс защиты корпуса IP | (EN) Operating Temperature (DE)Betriebstemperatur (FR) température de fonctionnement (IT) temperatura di esercizio (ES) Temperatura de funcionamiento (RU) Рабочая Температура | |
| Voltage, V | Current, A | | | |
| PoE In Ethernet Port (18 - 48 V DC) | 24 | 0.8 | IP54 | -33°..+70°C |
