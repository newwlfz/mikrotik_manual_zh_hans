---
title: "CRS125-24G-1S-series"
slug: /crs125-24g-1s-series
source: https://manual.mikrotik.com/hardware/crs125-24g-1s-series
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T22:26:40.876Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![CRS125-24G-1S-IN front panel with 24 Ethernet ports and one SFP port](/img/16ae7547ab1e2421.webp) ![CRS125-24G-1S-2HnD-IN front panel with two antennas and 24 Ethernet ports](/img/ede41f114aaf4c55.webp)

:::info[本文涵盖]

- **CRS125-24G-1S-IN**
- **CRS125-24G-1S-2HnD-IN**
:::

## 首次使用 {#first-use}

可通过 IP 地址 192.168.88.1 访问设备，用户名是 admin，没有密码（某些型号请在贴纸上查看用户名和无线密码）。请使用 Web 浏览器连接该 IP 地址进行配置。连接和配置指南请参阅此页面：[RouterOS documentation](./docs/introduction/)
设备预装 RouterOS，可直接使用。设备与 RouterOS v6 及更高版本兼容。
对于无线型号 CRS125-24G-1S-2HnD-IN，端口处于交换状态，无线接口和交换机已加入网桥，且该网桥包含 DHCP Server。eth1 和 sfp1 已配置 DHCP Client。连接后请选择所在国家，以应用该国家的法规设置。

- 单击“Check for updates”按钮，将设备更新至 v6.46 或最新版本的 RouterOS 软件，以获得最佳性能和稳定性。设备需要具备可用的互联网连接。
- 如需手动更新设备，请访问下载页面 https://mikrotik.com/download
- 选择架构（ARM），并从任意通道下载最新软件包到您的 PC。
- 打开 WinBox，在 Files 菜单中上传软件包。
- 重启设备。
- 更新软件可确保获得最新的安全修复和当地法律规定的法规。
- 设置密码以保护设备安全。

## 供电 {#powering}

设备支持直接输入电源插孔：10-28 V（包装内附带 24 V 0.8 A 电源适配器）。
最大负载下的功耗可达 20 W。

## 配置 {#configuration}

登录后，建议在 QuickSet 菜单中点击“Check for updates”按钮，因为将 RouterOS 软件更新到最新版本可确保最佳的性能和稳定性。对于无线型号，请务必选择设备使用所在的国家/地区，以符合当地法规。
除本文档所述内容外，RouterOS 还包含许多配置选项。建议先从这里开始，熟悉各种可能的功能：https://mt.lv/help 如果无法建立 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自 Internet 端口的所有访问均被阻止）。
为便于恢复，可以从网络引导设备，请参阅一节。

## 扩展槽和端口 {#extension-slots-and-ports}

- 二十四个（24）10/100/1000（千兆）以太网端口（Auto MDI/X）
- CRS125 具有一个 SFP 笼，兼容 1.25G SFP 模块。
- CRS125-24G-1S-2HnD-IN 内置 802.11b/g/n 2GHz 无线接入点。

## Reset 按钮 {#reset-button}

routerBOOT 复位按钮具有以下功能。按住按钮并接通电源，然后：

- 当绿色 LED 开始闪烁时松开按钮，将 RouterOS 配置重置为默认值。
- 当 LED 变为绿色常亮时松开按钮，清除所有配置和默认值。
- 当 LED 熄灭后（约 20 秒）松开按钮，使设备查找 Netinstall 服务器（通过网络重新安装 RouterOS 时需要）。
无论使用上述哪个选项，如果在设备通电前按住按钮，系统将加载备份 RouterBOOT 加载程序。适用于 RouterBOOT 调试和恢复。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS 软件，其版本号应不低于 RouterOS 菜单 `/system resource` 中显示的版本。其他操作系统尚未经过测试。

## 安全须知 {#safety-notice}

![Electric shock hazard warning symbol](/img/7ef0e65b341a324c.webp)

触电危险。本设备仅可由经过培训的人员进行维修。本设备为 A 类设备，在住宅区无线电设备附近运行可能会导致无线电干扰。

![CRS125-24G-1S-series included parts: 24V 1.2A power adapter and USB OTG cable](/img/9f19426565d1f529.webp)

CRS125-24G-1S-IN:

![CRS125-24G-1S-series included parts: USB OTG cable and 24V 0.8A power adapter](/img/03ee8c1f12d35999.webp)

![FCC mark](/img/1ed1d278d5e61c9c.webp)

 联邦通信委员会干扰声明
FCC ID:TV7CRS109-8G2HND
本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限制要求。这些限制旨在为住宅安装环境提供合理的有害干扰防护。
本设备会产生、使用并辐射射频能量，如果未按照说明进行安装和使用，可能会对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭再打开设备来确定），建议用户尝试通过以下一种或多种措施来消除干扰：

- 重新调整接收天线的方向或位置。
- 增大设备与接收器之间的间距。
- 将设备连接到与接收器所连接电路不同的插座上。
- 咨询经销商或有经验的广播/电视技术人员以寻求帮助。
FCC 警告：任何未经合规责任方明确批准的更改或修改，都可能导致用户操作该设备的权限失效。
该设备符合 FCC 规则第 15 部分的规定。操作须符合以下两个条件：(1) 该设备不得产生有害干扰；(2) 该设备必须接受任何接收到的干扰，包括可能导致意外操作的干扰。该设备及其天线不得与任何其他天线或发射器位于同一位置或协同运行。
重要提示：射频辐射暴露。
该设备符合 FCC 针对非受控环境规定的射频辐射暴露限值。安装和操作该设备时，辐射体与身体任何部位之间的最小距离应保持 20 cm。

### CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

| *BG* | С настоящото Mikrotīkls SIA декларира, че този тип радиосъоръжение RouterBOARD е в съответствие с Директива 2014/53/ЕС. Цялостният текст на ЕС декларацията за съответствие може да се намери на следния интернет адрес: https://mikrotik.com/products |
| --- | --- |
| CS | Tímto Mikrotīkls SIA prohlašuje, že typ rádiového zařízení RouterBOARD je v souladu se směrnicí 2014/53/EU. Úplné znění EU prohlášení o shodě je k dispozici na této internetové adrese: https://mikrotik.com/products |
| DA | Hermed erklærer Mikrotīkls SIA , at radioudstyrstypen RouterBOARD er i overensstemmelse med direktiv 2014/53/EU. EU-overensstemmelseserklæringens fulde tekst kan findes på følgende internetadresse: https://mikrotik.com/products |
| DE | Hiermit erklärt Mikrotīkls SIA , dass der Funkanlagentyp RouterBOARD der Richtlinie 2014/53/EU entspricht. Der vollständige Text der EU-Konformitätserklärung ist unter der folgenden Internetadresse verfügbar: https://mikrotik.com/products |
| EL | Με την παρούσα ο/η Mikrotīkls SIA , δηλώνει ότι ο ραδιοεξοπλισμός RouterBOARD πληροί την οδηγία 2014/53/ΕΕ. Το πλήρες κείμενο της δήλωσης συμμόρφωσης ΕΕ διατίθεται στην ακόλουθη ιστοσελίδα στο διαδίκτυο: https://mikrotik.com/products |
| EN | Hereby, Mikrotīkls SIA declares that the radio equipment type RouterBOARD is in compliance with Directive 2014/53/EU. The full text of the EU declaration of conformity is available at the following internet address: https://mikrotik.com/products |
| ES | Por la presente, Mikrotīkls SIA declara que el tipo de equipo radioeléctrico RouterBOARD es conforme con la Directiva 2014/53/UE. El texto completo de la declaración UE de conformidad está disponible en la dirección Internet siguiente: https://mikrotik.com/products |
| ET | Käesolevaga deklareerib Mikrotīkls SIA , et käesolev raadioseadme tüüp RouterBOARD vastab direktiivi 2014/53/EL nõuetele. ELi vastavusdeklaratsiooni täielik tekst on kättesaadav järgmisel internetiaadressil: https://mikrotik.com/products |
| FI | Mikrotīkls SIA vakuuttaa, että radiolaitetyyppi RouterBOARD on direktiivin 2014/53/EU mukainen. EU-vaatimustenmukaisuusvakuutuksen täysimittainen teksti on saatavilla seuraavassa internetosoitteessa: https://mikrotik.com/products |
| FR | Le soussigné, Mikrotīkls SIA , déclare que l'équipement radioélectrique du type RouterBOARD est conforme à la directive 2014/53/UE. Le texte complet de la déclaration UE de conformité est disponible à l'adresse internet suivante: https://mikrotik.com/products |
| HR | Mikrotīkls SIA ovime izjavljuje da je radijska oprema tipa RouterBOARD u skladu s Direktivom 2014/53/EU. Cjeloviti tekst EU izjave o sukladnosti dostupan je na sljedećoj internetskoj adresi: https://mikrotik.com/products |
| HU | Mikrotīkls SIA igazolja, hogy a RouterBOARD típusú rádióberendezés megfelel a 2014/53/EU irányelvnek. Az EU-megfelelőségi nyilatkozat teljes szövege elérhető a következő internetes címen: https://mikrotik.com/products |
| IT | Il fabbricante, Mikrotīkls SIA , dichiara che il tipo di apparecchiatura radio RouterBOARD è conforme alla direttiva 2014/53/UE. Il testo completo della dichiarazione di conformità UE è disponibile al seguente indirizzo Internet: https://mikrotik.com/products |
| IS | Hér með lýsir Mikrotīkls SIA yfir því að RouterBOARD er í samræmi við grunnkröfur og aðrar kröfur, sem gerðar eru í tilskipun 2014/53/EU. Fullur texti ESB samræmisyfirlýsing er að finna á eftirfarandi netfangi: https://mikrotik.com/products |
| LT | Aš, Mikrotīkls SIA , patvirtinu, kad radijo įrenginių tipas RouterBOARD atitinka Direktyvą 2014/53/ES. Visas ES atitikties deklaracijos tekstas prieinamas šiuo interneto adresu: https://mikrotik.com/products |
| LV | Ar šo Mikrotīkls SIA deklarē, ka radioiekārta RouterBOARD atbilst Direktīvai 2014/53/ES. Pilns ES atbilstības deklarācijas teksts ir pieejams šādā interneta vietnē: https://mikrotik.com/products |
| MT | B'dan, Mikrotīkls SIA , niddikjara li dan it-tip ta' tagħmir tar-radju RouterBOARD huwa konformi mad-Direttiva 2014/53/UE. It-test kollu tad-dikjarazzjoni ta' konformità tal-UE huwa disponibbli f'dan l-indirizz tal-Internet li ġej: https://mikrotik.com/products |
| NL | Hierbij verklaar ik, Mikrotīkls SIA , dat het type radioapparatuur RouterBOARD conform is met Richtlijn 2014/53/EU. De volledige tekst van de EU-conformiteitsverklaring kan worden geraadpleegd op het volgende internetadres: https://mikrotik.com/products |
| NO | Mikrotīkls SIA erklærer herved at utstyret RouterBOARD er i samsvar med de grunnleggende krav og øvrige relevante krav i direktiv 2014/53/EU. Den fulle teksten til EU-samsvarserklæringen er tilgjengelig på følgende internettadresse: https://mikrotik.com/products |
| PL | Mikrotīkls SIA niniejszym oświadcza, że typ urządzenia radiowego RouterBOARD jest zgodny z dyrektywą 2014/53/UE. Pełny tekst deklaracji zgodności UE jest dostępny pod następującym adresem internetowym: https://mikrotik.com/products |
| PT | O(a) abaixo assinado(a) Mikrotīkls SIA declara que o presente tipo de equipamento de rádio RouterBOARD está em conformidade com a Diretiva 2014/53/UE. O texto integral da declaração de conformidade está disponível no seguinte endereço de Internet: https://mikrotik.com/products |
| RO | Prin prezenta, Mikrotīkls SIA declară că tipul de echipamente radio RouterBOARD este în conformitate cu Directiva 2014/53/UE. Textul integral al declarației UE de conformitate este disponibil la următoarea adresă internet: https://mikrotik.com/products |
| SK | Mikrotīkls SIA týmto vyhlasuje, že rádiové zariadenie typu RouterBOARD je v súlade so smernicou 2014/53/EÚ. Úplné EÚ vyhlásenie o zhode je k dispozícii na tejto internetovej adrese: https://mikrotik.com/products |
| SL | Mikrotīkls SIA potrjuje, da je tip radijske opreme RouterBOARD skladen z Direktivo 2014/53/EU. Celotno besedilo izjave EU o skladnosti je na voljo na naslednjem spletnem naslovu: https://mikrotik.com/products |
| SV | Härmed försäkrar Mikrotīkls SIA att denna typ av radioutrustning RouterBOARD överensstämmer med direktiv 2014/53/EU. Den fullständiga texten till EU-försäkran om överensstämmelse finns på följande webbadress: https://mikrotik.com/products |

### MPE statement

本设备符合欧盟针对非受控环境规定的辐射暴露限值。除非本文档第 1 页另有明确说明，否则安装和操作本设备时，辐射体与人体之间的最小距离应为 20 cm。在 RouterOS 中必须指定所在国家，以确保遵守当地无线法规。

### 频段使用条款 {#frequency-bands-terms-of-use}

| 频率范围（适用于相应型号） | 使用的信道 | 最大输出功率（EIRP） | 限制 |
| --- | --- | --- | --- |
| 2412-2472 MHz | 1 - 13 | 20 dBm | 在欧盟所有成员国使用不受任何限制 |
| 5150-5250 MHz | 26 - 48 | 23 dBm | 仅限室内使用* |
| 5250-5350 MHz | 52 - 64 | 20 dBm | 仅限室内使用* |
| 5470-5725 MHz | 100 - 140 | 27 dBm | 在欧盟所有成员国使用不受任何限制 |

**客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装！**

![EAC conformity mark](/img/984ad54320693690.webp)

***BG. 使用说明**：连接电源适配器以开启设备。在网页浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅* &#123;*&#125;&#123;+&#125;https://mt.lv/help-bg*
 ***CS. 使用说明**：连接电源适配器以开启设备。在网页浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅* &#123;*&#125;&#123;+&#125;https://mt.lv/help-cs*
 ***DA. 使用说明**：连接电源适配器以开启设备。在网页浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅* &#123;*&#125;&#123;+&#125;https://mt.lv/help-da*
 ***DE. 使用说明**：连接电源适配器以开启设备。在网页浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅* &#123;*&#125;&#123;+&#125;https://mt.lv/help-de*
 ***EL. 使用说明**：连接电源适配器以开启设备。在网页浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅* &#123;*&#125;&#123;+&#125;https://mt.lv/help-el*
 ***EN. 使用说明**：连接电源适配器以开启设备。在网页浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅* &#123;*&#125;&#123;+&#125;https://mt.lv/help*
 ***ES. 使用说明**：连接电源适配器以开启设备。在网页浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅* &#123;*&#125;&#123;+&#125;https://mt.lv/help-es*
 ***ET. 使用说明**：连接电源适配器以开启设备。在网页浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅* &#123;*&#125;&#123;+&#125;https://mt.lv/help-et*
 ***FI. 使用说明**：连接电源适配器以开启设备。在网页浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅* &#123;*&#125;&#123;+&#125;https://mt.lv/help-fi*
 ***FR. 使用说明**：连接电源适配器以开启设备。在网页浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅* &#123;*&#125;&#123;+&#125;https://mt.lv/help-fr*
 ***HR. 使用说明**：连接电源适配器以开启设备。在网页浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅* &#123;*&#125;&#123;+&#125;https://mt.lv/help-hr*
 ***HU. 使用说明**：连接电源适配器以开启设备。在网页浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅* &#123;*&#125;&#123;+&#125;https://mt.lv/help-hu*
 ***IT. 使用说明**：连接电源适配器以开启设备。在网页浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅* &#123;*&#125;&#123;+&#125;https://mt.lv/help-it*
 ***IS. 使用说明**：连接电源适配器以开启设备。在网页浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅* &#123;*&#125;&#123;+&#125;https://mt.lv/help-is*
 ***NO. 使用说明**：连接电源适配器以开启设备。在网页浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅* &#123;*&#125;&#123;+&#125;https://mt.lv/help-no*
 ***LT. 使用说明**：连接电源适配器以开启设备。在网页浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅* &#123;*&#125;&#123;+&#125;https://mt.lv/help-lt*
 ***LV. 使用说明**：连接电源适配器以开启设备。在网页浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅* &#123;*&#125;&#123;+&#125;https://mt.lv/help-lv*
 ***MT. 使用说明**：连接电源适配器以开启设备。在网页浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅* &#123;*&#125;&#123;+&#125;https://mt.lv/help-mt*
 ***NL. 使用说明**：连接电源适配器以开启设备。在网页浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅* &#123;*&#125;&#123;+&#125;https://mt.lv/help-nl*
 ***PL. 使用说明**：连接电源适配器以开启设备。在网页浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅* &#123;*&#125;&#123;+&#125;https://mt.lv/help-pl*
 ***PT. 使用说明**：连接电源适配器以开启设备。在网页浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅* &#123;*&#125;&#123;+&#125;https://mt.lv/help-pt*
 ***RO. 使用说明**：连接电源适配器以开启设备。在网页浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅* &#123;*&#125;&#123;+&#125;https://mt.lv/help-ro*
 ***SK. 使用说明**：连接电源适配器以开启设备。在网页浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅*
 &#123;*&#125;&#123;+&#125;https://mt.lv/help-sk*
 ***SL. 使用说明**：连接电源适配器以开启设备。在网页浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅* &#123;*&#125;&#123;+&#125;https://mt.lv/help-sl*
 ***SV. 使用说明**：连接电源适配器以开启设备。在网页浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅* &#123;*&#125;&#123;+&#125;https://mt.lv/help-sv*
 ***NO. 使用说明**：连接电源适配器以开启设备。在网页浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅* &#123;*&#125;&#123;+&#125;https://mt.lv/help-no*

- **RU. Руководство по эксплуатации**: подключите адаптер питания чтобы включить устройство. Откройте 192.168.88.1 в своем веб-браузере для конфигурации. Дополнительная информация* &#123;*&#125;&#123;+&#125;https://mt.lv/help-ru*
 ***CN. 说明书。*** *连接电源适配器以打开设备。 在Web浏览器中打开192.168.88.1进行配置。 有关*&#123;*&#125;&#123;+&#125;https://mt.lv/help-zh* *的更多信息*
