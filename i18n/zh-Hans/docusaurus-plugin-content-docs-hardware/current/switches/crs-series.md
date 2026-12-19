---
title: "CRS-series"
slug: /crs-series
source: https://manual.mikrotik.com/hardware/crs-series
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T22:26:40.876Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![CRS109-8G-1S-2HnD-IN front panel with two antennas, eight Ethernet ports and one SFP port](/img/7da2e3c29d053a0a.webp) ![Front of a CRS-series switch](/img/ef6feece3b9368b4.webp)

:::info[本文涵盖以下型号]

- **CRS109-8G-1S-2HnD-IN**
- **CRS112-8G-4S-IN**
- **CRS210-8G-2S+IN**
- **CRS212-1G-10S-1S+IN**
:::

CRS 是一款可高度配置的交换机，由 RouterOS 驱动。

## 首次使用 {#first-use}

- 安装单元或放置在平整表面上，具体说明请参阅相应段落。
- 选择供电方案，可选方案请参阅相应章节。
- 首次连接必须通过以太网线，使用 MikroTik WinBox 工具完成。
- 使用 WinBox 从任意端口连接到默认 IP 地址 192.168.88.1，用户名为 admin，密码为空；设备已设置为交换机（部分型号请查看贴纸上的用户名和无线密码）。
- 点击“Check for updates”按钮将设备更新到 v6.46 或最新 RouterOS 软件，以确保最佳性能和稳定性。设备需要具备可用的互联网连接。
- 如需手动更新设备，请访问我们的下载页面 https://mikrotik.com/download
- 选择架构（MIPSBE），并从任意通道下载最新软件包到 PC。
- 打开 WinBox，在 Files 菜单中上传软件包。
- 重启设备。
- 更新软件可确保获得最新的安全修复并符合当地法律规定。
- 选择您的国家或地区。
- 设置密码以保护设备安全。

## 供电 {#powering}

设备通过以下方式供电：

- 直接输入电源插孔：8-56V（随附 24V 0.8A 电源适配器），
- 无源 PoE 输入：8-56V（随附注入器）。
CSR212-1G-10S-1+IN 除外，该设备仅接受 8-30V 直接输入，不支持 PoE 输入

## 扩展槽和端口 {#extension-slots-and-ports}

- 除 CRS212 外：8 个 10/100/1000（千兆）以太网端口（Auto MDI/X）。
- CRS109：1 个 SFP 插槽，兼容 1.25G SFP 模块，内置 802.11b/g/n 2GHz 无线接入点。
- CRS112：4 个 SFP 插槽，兼容 1.25G SFP 模块。
- CRS210：2 个 SFP+ 插槽，SFP+1 兼容 1.25G 和 10G，SFP+2 仅兼容 10G SFP 模块。
- CRS212：10 个 SFP 插槽，1 个 SFP+ 插槽，1 个千兆以太网端口。
该设备配备一个 RJ45 串口，默认设置为 115200bit/s、8 个数据位、1 个停止位、无奇偶校验。可使用标准 RJ45 转 COM 线缆，引脚定义请参阅 [串口控制台手册](./docs/management-tools/serial-console/#rj45-type-serial-port)。

## 配置 {#configuration}

登录后，建议在 QuickSet 菜单中点击“Check for updates”按钮，因为将 RouterOS 软件更新到最新版本可确保最佳的性能和稳定性。对于无线型号，请确保已选择设备使用所在的国家/地区，以符合当地法规。除本文档所述内容外，RouterOS 还包含许多配置选项。建议从此处开始熟悉各种选项：https://mt.lv/help 如果无法进行 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，Internet 端口的所有访问均被阻止）。若需恢复，可从网络引导设备，请参阅 Reset button 一节。

## 默认配置 {#default-configuration}

- CRS109-8G-1S-2HnD-IN：端口 2-8 处于交换状态，无线接口与交换芯片已桥接，且网桥中包含一个 DHCP Server。Eth1 和 SFP1 已配置 DHCP Client。
- 其他所有型号的所有端口均处于交换状态。
两种型号均可通过 IP 192.168.88.1 访问，用户名为 admin，且没有密码。
请使用 Web 浏览器连接该 IP 地址进行配置。连接和配置指南请参阅此页面：[RouterOS 文档](./docs/introduction/)

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

• 当绿色 LED 开始闪烁时松开按钮，以将 RouterOS 配置重置为默认值。
• 当 LED 变为常亮绿色时松开按钮，以清除所有配置并恢复默认值。
• 在 LED 熄灭后（约 20 秒）松开按钮，使设备查找 Netinstall 服务器
（通过网络重新安装 RouterOS 时需要）。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

## 操作系统支持 {#operating-system-support}

设备支持 RouterOS 软件，版本号需不低于 RouterOS 菜单 /system resource 中显示的版本。其他操作系统未经测试。

## 注意 {#notice}

- 5.470-5.725 GHz 频段不允许用于商业用途。
- 如果 WLAN 设备的工作范围超出上述规定，则必须向最终用户设备应用来自制造商/供应商的定制固件版本，同时防止最终用户重新配置。
- 室外使用：最终用户需要获得 NTRA 的批准/许可。
- 任何设备的数据表均可在制造商官方网站上获取。
- 序列号末尾带有字母“EG”的产品，其无线频率范围限制为 2.400 – 2.4835 GHz，TX 功率限制为 20dBm（EIRP）。
- 序列号末尾带有字母“EG”的产品，其无线频率范围限制为 5.150 – 5.250 GHz，TX 功率限制为 23dBm（EIRP）。
- 序列号末尾带有字母“EG”的产品，其无线频率范围限制为 5.250 – 5.350 GHz，TX 功率限制为 20dBm（EIRP）。

请确保设备具有锁定包（来自制造商的固件版本），必须将其应用于最终用户设备以防止最终用户重新配置。产品将标有国家代码“-EG”。该设备需要升级到最新版本，以确保符合当地主管部门的规定！最终用户有责任遵守当地国家/地区的规定，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。

## Federal Communication Commission Interference Statement

FCC ID: TV7CRS109-8G2HND
本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理保护。
本设备会产生、使用并可能辐射射频能量，如果未按说明进行安装和使用，可能会对无线电通信造成有害干扰。但是，无法保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭再打开设备来确定），建议用户尝试采取以下措施之一来纠正干扰：
• 重新调整接收天线的方向或位置。
• 增大设备与接收器之间的距离。
• 将设备连接到与接收器所连电路不同的插座上。
• 咨询经销商或有经验的无线电/电视技术人员以寻求帮助。
FCC 警告：任何未经合规责任方明确批准的更改或修改，都可能导致用户失去操作本设备的权限。
本设备符合 FCC 规则第 15 部分的规定。其操作须满足以下两个条件：（1）本设备不得造成有害干扰；（2）本设备必须接受所接收的任何干扰，包括可能导致非预期操作的干扰。本设备及其天线不得与任何其他天线或发射器共址放置或联合运行。
重要提示：射频辐射暴露。
本设备符合 FCC 针对非受控环境规定的射频辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间的最小距离应为 20 cm。

## CE Declaration of Conformity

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
| IS | Hér með lýsir Mikrotīkls SIA því yfir að RouterBOARD er í samræmi við grunnkröfur og aðrar kröfur, sem gerðar eru í tilskipun 2014/53/EU.Fullur texti ESB samræmisyfirlýsingar er að finna á eftirfarandi veffangi: https://mikrotik.com/products |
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

![EAC conformity mark](/img/984ad54320693690.webp)

**BG. Инструкция**: Свържете адаптера на захранване, за да включите устройството. Отворете 192.168.88.1 в уеб браузър, за да настроите продукта. Повече информация в &#123;+&#125;https://mt.lv/help-bg

**CS. 使用说明**：连接电源适配器以开启设备。在网页浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅 &#123;+&#125;https://mt.lv/help-cs

**DA. 使用说明**：连接电源适配器以开启设备。在网页浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅 &#123;+&#125;https://mt.lv/help-da

**DE. 使用说明**：连接电源适配器以开启设备。在网页浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅 &#123;+&#125;https://mt.lv/help-de

**EL. εγχειρίδιο οδηγιών**: Συνδέστε τον προσαρμογέα τροφοδοσίας για να ενεργοποιήσετε τη μονάδα. Ανοίξτε 192.168.88.1 σε ένα πρόγραμμα περιήγησης στο Web για να διαμορφώσετε το προϊόν. Περισσότερες πληροφορίες στο &#123;+&#125;https://mt.lv/help-el

**EN. 使用说明**：连接电源适配器以开启设备。在网页浏览器中打开 192.168.88.1 以配置该产品。更多信息请参阅 &#123;+&#125;https://mt.lv/help

**ES. 使用说明**：连接电源适配器以开启设备。在 Web 浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅 &#123;+&#125;https://mt.lv/help-es

**ET. 使用说明**：连接电源适配器以开启设备。在 Web 浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅 &#123;+&#125;https://mt.lv/help-et

**FI. 使用说明**：连接电源适配器以开启设备。在 Web 浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅 &#123;+&#125;https://mt.lv/help-fi

**FR. 使用说明**：连接电源适配器以开启设备。在 Web 浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅 &#123;+&#125;https://mt.lv/help-fr

**HR. 使用说明**：连接电源并开启设备。在浏览器中打开 192.168.88.1 以配置设备。详情请访问 &#123;+&#125;https://mt.lv/help-hr

**HU. 使用说明**：连接电源适配器以开启设备。在网页浏览器中打开 192.168.88.1 以配置产品。更多信息请访问 &#123;+&#125;https://mt.lv/help-hu

**IT. 使用说明**：连接电源适配器以开启设备。在 Web 浏览器中打开 192.168.88.1 以配置产品。更多信息请访问 &#123;+&#125;https://mt.lv/help-it

**IS. 使用说明**：连接电源适配器以开启设备。在浏览器中打开 192.168.88.1 以配置设备。详情请访问 &#123;+&#125;https://mt.lv/help-is

**NO. 使用说明**：连接电源适配器以开启设备。在浏览器中打开 192.168.88.1 进行配置。更多信息请访问 &#123;+&#125;https://mt.lv/help-no

**LT. 使用说明**：连接电源适配器并开启设备。在互联网浏览器中打开 192.168.88.1，即可配置本产品。更多信息请访问 &#123;+&#125;https://mt.lv/help-lt

**LV. 使用说明**：连接电源适配器以开启设备。使用互联网浏览器打开 192.168.88.1 以配置本产品。更多信息请访问 &#123;+&#125;https://mt.lv/help-lv

**MT. 使用说明**：连接电源适配器以开启设备。在 Web 浏览器中打开 192.168.88.1 进行配置。更多信息请访问 &#123;+&#125;https://mt.lv/help-mt

**NL. 手册**：连接电源适配器以开启设备。在 Web 浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅 &#123;+&#125;https://mt.lv/help-nl

**PL. 操作说明**：连接电源适配器以开启设备。在 Web 浏览器中打开 192.168.88.1 以配置设备。更多信息请参阅 &#123;+&#125;https://mt.lv/help-pl

**PT. 使用手册**：连接电源适配器以开启设备。在 Web 浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅 &#123;+&#125;https://mt.lv/help-pt

**RO. 使用说明**：连接电源适配器以启动设备。在 Web 浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅 &#123;+&#125;https://mt.lv/help-ro

**SK. 使用说明**：连接电源适配器以开启设备。在浏览器中打开 192.168.88.1 以配置产品。详情请参阅 &#123;+&#125;https://mt.lv/help-sk

**SL. 使用说明**：连接电源适配器以开启设备。在浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅 &#123;+&#125;https://mt.lv/help-sl

**SV. 使用说明**：连接电源适配器以开启设备。在浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅 &#123;+&#125;https://mt.lv/help-sv

**NO. 使用说明**：连接电源适配器以开启设备。在浏览器中打开 192.168.88.1 以配置产品。更多信息请参阅 &#123;+&#125;https://mt.lv/help-no

**RU. Руководство по эксплуатации**: подключите адаптер питания чтобы включить устройство. Откройте 192.168.88.1 в своем веб-браузере для конфигурации. Дополнительная информация https://mt.lv/help-ru
**CN. 说明书。** 连接电源适配器以打开设备。 在Web浏览器中打开192.168.88.1进行配置。 有关&#123;+&#125;https://mt.lv/help-zh

 的更多信息
