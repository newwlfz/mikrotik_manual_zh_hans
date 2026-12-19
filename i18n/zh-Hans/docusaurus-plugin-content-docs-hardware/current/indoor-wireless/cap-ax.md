---
title: "cAP ax"
slug: /cap-ax
source: https://manual.mikrotik.com/hardware/cap-ax
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T16:05:19.696Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/cap-ax-d5d0d46483e8b5f6090b934f18d26a7e.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![cAP ax](/img/7d30af5b2a7eada0.jpg)

## [cAP ax](https://mikrotik.com/product/cap_ax) (cAPGi-5HaxD2HaxD)

最畅销的吸顶式接入点再次回归——比以往更强大！新一代无线性能，适用于办公室、酒店、商场或任何人员密集场所的部署环境。配备现代四核 CPU、1GB 内存、2 个千兆以太网端口、PoE、Gen 6 802.11ax 无线，并随附电源！完整规格和宣传资料请参阅 [cAP ax 产品页面](https://mikrotik.com/product/cap_ax)。

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，请了解电气电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家法律和法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品仅供室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商认可的电源和附件，这些电源和附件可在本产品的原包装中找到。
- 在将系统连接到电源之前，请阅读安装说明。
- 无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 设备发生故障时，请断开其电源。最快的做法是拔下电源插座上的电源插头。
- 遵循当地国家/地区的法规是客户的责任，包括在合法频率信道内运行、输出功率、布线要求以及 Dynamic Frequency Selection (DFS) 要求。所有 MikroTik 无线电设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 30 厘米。

## 快速入门 {#quickstart}

- 确保互联网服务提供商（ISP）允许硬件变更并自动分配 IP 地址；
- 将 ISP 线缆连接到 Ethernet1 端口；
- 将设备连接到电源；
- 通过除 Ethernet1 以外的任意端口或无线网络“MikroTik-...”连接到设备（务必查看贴纸上的无线密码）；
- 使用移动应用程序建立连接。或者，使用 Web 浏览器中的 WebFig，或使用位于 https://mt.lv/winbox 的“WinBox”配置工具。**提供多种配置方式以确保可访问性；**
- 在所选工具中使用默认 IP 地址 192.168.88.1 开始配置。如果该 IP 地址不可用，请使用 WinBox 并选择“Neighbors”标签页查找设备；
- 继续使用 MAC 地址进行连接。用户名为“admin”，没有密码（某些型号请查看贴纸上的用户密码和无线密码）；
- 选择“Check for updates”按钮，并将 RouterOS 更新到最新版本；
- 如需手动更新设备，请访问 mikrotik.com，选择对应型号，并在“Downloads”部分查找所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保最佳性能、稳定性和安全更新；
- 在“QuickSet”菜单中设置以下内容：选择所在国家，以应用国家法规设置；
- 在左侧字段中设置无线网络密码；
- 在下方字段中设置路由器密码。

## 供电 {#powering}

设备可通过 DC 插孔或第一个以太网端口供电：

- PoE-in：Ether1 支持 802.3af/at，18-57 V。
- DC 插孔：18-57 V。
- PoE-out：Ether2 上的被动式 PoE，最高 57 V。

PoE-out 电流限制取决于输入电压。低于 30 V 时，每个端口的限制为 600 mA；高于 30 V 时，每个端口的限制为 400 mA。输出电流超过 300 mA 时，请通过 DC 插孔为设备供电。

不带附件的最大功耗为 11 W，带附件时为 36 W。

## 安装 {#mounting}

可以将设备安装到墙壁或天花板上，使用设备背面的随附安装支架：

- 用随附的螺钉将安装支架固定到墙壁或天花板；
- 如有必要，使用随附的膨胀螺栓配合钻头；
- 将所需线缆连接到设备；
- 将设备滑动安装到安装支架上。
![cAP ax 背面，带有安装槽以及 ETH 1、ETH 2、RESET 和 18-57 VDC 标签](/img/8c8986d6ce278ebe.webp)

*本设备的安装和配置应由具备资质的人员完成。*
警告！本设备的安装和操作应确保设备与人体之间至少保持 30 cm 的距离。在住宅环境中操作本设备可能会导致无线电干扰。

工作湿度可为 5% 至 95%，无冷凝。

## 配置 {#configuration}

默认情况下，设备配置为无线接入点，第一个以太网端口（Eth1）配置为 DHCP Client，第二个接口与无线接口桥接在一起。桥接接口上配置了 DHCP Server。

登录后，在 QuickSet 菜单中点击“Check for updates”按钮。将 RouterOS 更新到最新版本可获得最佳性能和稳定性。

对于无线型号，请确保已选择设备使用所在的国家/地区，以符合当地法规。

除本文档所述内容外，RouterOS 还包含许多配置选项。有关概述，请参阅 [RouterOS 文档](https://mt.lv/help)。如果没有可用的 IP 连接，请使用 **WinBox** 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址。默认情况下，来自 Internet 端口的所有访问均被阻止。

若要进行恢复，请从网络启动设备，详情请参阅 [Reset button](./hardware/cap-ax/#reset-button)。

## 扩展槽和端口 {#extension-slots-and-ports}

- 2 个独立的 10/100/1000 Gigabit Ethernet 端口，支持自动纠正交叉/直通线缆（Auto MDI/X），因此连接其他网络设备时可以使用直通线或交叉线。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 在启动期间按住此按钮，直到绿色 LED 开始闪烁，然后松开按钮以重置 RouterOS 配置。
- 继续按住复位按钮，直到 LED 变为常亮，然后松开以启用 CAP 模式。设备随后将开始搜索 CAPsMAN 服务器。
- 要使用 [Netinstall](./docs/tags/netinstall/) 实用程序重新安装 RouterOS，请让设备进入 BOOTP 模式。提供两个引导器选项：**Regular Booter** 和 **Backup Booter**。建议验证这两个选项，以防其中一个无法使用。
  - **Regular Booter**：要进入 etherboot 模式，请在设备上电并等待 1–2 秒后按 **Reset** 按钮。
  - **Backup Booter**：关闭设备电源。按住 **Reset** 按钮，然后打开设备电源。等待 **LED** 序列（闪烁 → 常亮 → 熄灭），然后松开按钮。设备将启动进入 **BOOTP** 模式，随后可使用 **Netinstall** 重新安装 RouterOS。具体取决于型号，该状态可能由 **USR、USER、System** 或 **ACT** LED，或 SFP 端口 LED 指示。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

## 模式按钮 {#mode-button}

![Mode button on the cAP ax](/img/bd56fb1f06904d9a.webp)

模式按钮的操作可通过 RouterOS 软件配置，用于执行任意用户提供的 RouterOS 脚本。也可以禁用该按钮。默认情况下，这些按钮会启用“暗色模式”，即关闭 LED 灯。模式按钮可在 RouterOS 菜单 `/system routerboard mode-button` 中配置。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

![Accessories: 48 V 0.95 A power adapter, Gigabit PoE injector, ceiling mount, mounting bracket and fastening set](/img/1e4022e0e0b1ada1.webp)

## 规格 {#specifications}

| Parameter | Value |
| --- | --- |
| **Product code** | cAPGi-5HaxD2HaxD |
| **Architecture** | ARM 64bit |
| **CPU** | IPQ-6010, 4 cores, auto (864 - 1800) MHz |
| **Switch chip model** | IPQ-6010 |
| **Operating system** | RouterOS, license 4 |
| **RAM** | 1 GB |
| **Storage** | 128 MB NAND |
| **MTBF** | Approximately 200'000 hours at 25 °C |
| **Wi-Fi speed** | AX1800 |
| **Wireless 2.4 GHz** | 802.11b/g/n/ax, 2x2, 6 dBi, Wi-Fi 6, 574 Mbit/s |
| **Wireless 5 GHz** | 802.11a/n/ac/ax, 2x2, 5.5 dBi, Wi-Fi 6, 1200 Mbit/s |
| **Ethernet** | 2 × 1G |
| **DC inputs** | 2 (DC jack, PoE-IN) |
| **DC jack input voltage** | 18-57 V |
| **PoE in** | 802.3af/at |
| **PoE in voltage** | 18-57 V |
| **PoE-out ports** | Ether2 |
| **PoE-out** | Passive PoE up to 57 V |
| **PoE-out max current** | 600 mA |
| **PoE-out total power** | 19.2 |
| **Max power consumption** | 36 W |
| **Max power consumption without attachments** | 11 W |
| **Cooling type** | Passive |
| **Operating temperature** | -40 °C to +70 °C |
| **IP rating** | IP20 |
| **Mode button** | Yes |
| **CPU temperature monitor** | Yes |
| **Certification** | CE, FCC, IC, EAC, ROHS |

有关该产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/cap_ax

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 扫描二维码并选择所需操作系统。
- 安装并打开应用程序。
- 选择 **Connect**，通过无线网络与设备建立连接。在贴纸上查看无线密码。
- 用户名为 “**admin**”，默认无密码（部分型号请在贴纸上查看用户名和无线密码）。
- 选择 Quick Setup，应用程序将通过几个简单步骤引导完成所有基本配置设置。
- 可使用高级菜单完整配置所有必要设置。

## 注意 {#notice}

- 5.470-5.725 GHz 频段不允许用于商业用途。
- 如果 WLAN 设备的工作范围与上述规定不同，则必须对终端用户设备应用制造商或供应商提供的定制固件版本，并且必须防止终端用户重新配置。
- 用于室外时，终端用户需要获得 NTRA 的批准或许可。
- 任何设备的数据手册均可在制造商的官方网站上获取。
- 序列号末尾带有字母“EG”的产品，其无线频率范围限制为 2.400-2.4835 GHz，TX 功率限制为 20 dBm（EIRP）。
- 序列号末尾带有字母“EG”的产品，其无线频率范围限制为 5.150-5.250 GHz，TX 功率限制为 23 dBm（EIRP）。
- 序列号末尾带有字母“EG”的产品，其无线频率范围限制为 5.250-5.350 GHz，TX 功率限制为 20 dBm（EIRP）。

设备必须对终端用户设备应用锁定软件包（来自制造商的固件版本），以防止终端用户重新配置。产品标注有国家代码“-EG”。将设备更新到最新版本，以确保符合当地监管机构的规定。终端用户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。

## Federal Communication Commission Interference Statement

| Model | FCC ID |
| --- | --- |
| cAPGi-5HaxD2HaxD | TV7CPG52X |
| --- | --- |

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备会产生、使用并可能辐射射频能量，如果未按照说明进行安装和使用，可能会对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和打开设备来判断），建议用户尝试通过以下一项或多项措施来纠正干扰：

- 重新调整接收天线的方向或位置。
- 增大设备与接收器之间的距离。
- 将设备连接到与接收器所在电路不同的插座。
- 咨询经销商或有经验的无线电/电视技术人员以寻求帮助。
FCC 警告：未经合规责任方明确批准的任何更改或修改，都可能导致用户失去操作本设备的权限。

本设备符合 FCC 规则第 15 部分的规定。其运行须满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致意外运行的干扰。

注意：本设备已在外围设备上使用屏蔽电缆进行测试。必须使用屏蔽电缆连接本设备，以确保合规。

**射频辐射暴露：**本 MikroTik 设备符合 FCC 和 IC 针对非受控环境规定的射频辐射暴露限值。安装和操作本 MikroTik 设备时，与您的身体、职业用户或公众的距离不得小于 30 厘米。

**FCC 法规限制该设备仅限室内使用。**

## Innovation, Science and Economic Development Canada

| Model | IC |
| --- | --- |
| cAPGi-5HaxD2HaxD | 7442A-CAPAX |
| --- | --- |

本设备包含符合加拿大创新、科学和经济发展部免许可 RSS 标准的免许可发射器/接收器。操作须符合以下两个条件：(1) 本设备不得造成干扰。(2) 本设备必须接受任何干扰，包括可能导致设备运行异常的干扰。

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes: 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

本 B 类数字设备符合加拿大 ICES-003 标准。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

在 5150–5250 MHz 频段内工作的设备仅限室内使用，以降低对同信道移动卫星系统产生有害干扰的可能性。

在 5 150 至 5 250 MHz 频段内工作的设备仅限室内使用，以降低对使用相同信道的移动卫星系统造成有害干扰的风险。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC 和 IC 针对非受控环境规定的辐射暴露限值。安装和操作本 MikroTik 设备时，与您的身体、职业用户或公众的距离不得小于 30 厘米。

## UKCA marking

![UKCA mark](/img/387853c20d5a4c82.gif)

## CE Declaration of Conformity

| *BG* | С настоящото Mikrotīkls SIA декларира, че този тип радиосъоръжение cAPGi-5HaxD2HaxD е в съответствие с Директива 2014/53/ЕС. Цялостният текст на ЕС декларацията за съответствие може да се намери на следния интернет адрес: https://mikrotik.com/products |
| --- | --- |
| CS | Tímto Mikrotīkls SIA prohlašuje, že typ rádiového zařízení cAPGi-5HaxD2HaxD je v souladu se směrnicí 2014/53/EU. Úplné znění EU prohlášení o shodě je k dispozici na této internetové adrese: https://mikrotik.com/products |
| DA | Hermed erklærer Mikrotīkls SIA, at radioudstyrstypen cAPGi-5HaxD2HaxD er i overensstemmelse med direktiv 2014/53/EU. EU-overensstemmelseserklæringens fulde tekst kan findes på følgende internetadresse: https://mikrotik.com/products |
| DE | Hiermit erklärt Mikrotīkls SIA, dass der Funkanlagentyp cAPGi-5HaxD2HaxD der Richtlinie 2014/53/EU entspricht. Der vollständige Text der EU-Konformitätserklärung ist unter der folgenden Internetadresse verfügbar: https://mikrotik.com/products |
| EL | Με την παρούσα ο/η Mikrotīkls SIA, δηλώνει ότι ο ραδιοεξοπλισμός cAPGi-5HaxD2HaxD πληροί την οδηγία 2014/53/ΕΕ. Το πλήρες κείμενο της δήλωσης συμμόρφωσης ΕΕ διατίθεται στην ακόλουθη ιστοσελίδα στο διαδίκτυο: https://mikrotik.com/products |
| EN | Hereby, Mikrotīkls SIA declares that the radio equipment type cAPGi-5HaxD2HaxD is in compliance with Directive 2014/53/EU. The full text of the EU declaration of conformity is available at the following internet address: https://mikrotik.com/products |
| ES | Por la presente, Mikrotīkls SIA declara que el tipo de equipo radioeléctrico cAPGi-5HaxD2HaxD es conforme con la Directiva 2014/53/UE. El texto completo de la declaración UE de conformidad está disponible en la dirección Internet siguiente: https://mikrotik.com/products |
| ET | Käesolevaga deklareerib Mikrotīkls SIA, et käesolev raadioseadme tüüp cAPGi-5HaxD2HaxD vastab direktiivi 2014/53/EL nõuetele. ELi vastavusdeklaratsiooni täielik tekst on kättesaadav järgmisel internetiaadressil: https://mikrotik.com/products |
| FI | Mikrotīkls SIA vakuuttaa, että radiolaitetyyppi cAPGi-5HaxD2HaxD on direktiivin 2014/53/EU mukainen. EU-vaatimustenmukaisuusvakuutuksen täysimittainen teksti on saatavilla seuraavassa internetosoitteessa: https://mikrotik.com/products |
| FR | Le soussigné, Mikrotīkls SIA, déclare que l'équipement radioélectrique du type cAPGi-5HaxD2HaxD est conforme à la directive 2014/53/UE. Le texte complet de la déclaration UE de conformité est disponible à l'adresse internet suivante: https://mikrotik.com/products |
| HR | Mikrotīkls SIA ovime izjavljuje da je radijska oprema tipa cAPGi-5HaxD2HaxD u skladu s Direktivom 2014/53/EU. Cjeloviti tekst EU izjave o sukladnosti dostupan je na sljedećoj internetskoj adresi: https://mikrotik.com/products |
| HU | Mikrotīkls SIA igazolja, hogy a cAPGi-5HaxD2HaxD típusú rádióberendezés megfelel a 2014/53/EU irányelvnek. Az EU-megfelelőségi nyilatkozat teljes szövege elérhető a következő internetes címen: https://mikrotik.com/products |
| IT | Il fabbricante, Mikrotīkls SIA, dichiara che il tipo di apparecchiatura radio cAPGi-5HaxD2HaxD è conforme alla direttiva 2014/53/UE. Il testo completo della dichiarazione di conformità UE è disponibile al seguente indirizzo Internet: https://mikrotik.com/products |
| IS | Hér með lýsir Mikrotīkls SIA því yfir að cAPGi-5HaxD2HaxD er í samræmi við grunnkröfur og aðrar kröfur, sem gerðar eru í tilskipun 2014/53/EU. Fullur texti ESB samræmisyfirlýsingar er að finna á eftirfarandi veffangi: https://mikrotik.com/products |
| LT | Aš, Mikrotīkls SIA, patvirtinu, kad radijo įrenginių tipas cAPGi-5HaxD2HaxD atitinka Direktyvą 2014/53/ES. Visas ES atitikties deklaracijos tekstas prieinamas šiuo interneto adresu: https://mikrotik.com/products |
| LV | Ar šo Mikrotīkls SIA deklarē, ka radioiekārta cAPGi-5HaxD2HaxD atbilst Direktīvai 2014/53/ES. Pilns ES atbilstības deklarācijas teksts ir pieejams šādā interneta vietnē: https://mikrotik.com/products |
| MT | B'dan, Mikrotīkls SIA, niddikjara li dan it-tip ta' tagħmir tar-radju cAPGi-5HaxD2HaxD huwa konformi mad-Direttiva 2014/53/UE. It-test kollu tad-dikjarazzjoni ta' konformità tal-UE huwa disponibbli f'dan l-indirizz tal-Internet li ġej: https://mikrotik.com/products |
| NL | Hierbij verklaar ik, Mikrotīkls SIA, dat het type radioapparatuur cAPGi-5HaxD2HaxD conform is met Richtlijn 2014/53/EU. De volledige tekst van de EU-conformiteitsverklaring kan worden geraadpleegd op het volgende internetadres: https://mikrotik.com/products |
| NO | Mikrotīkls SIA erklærer herved at utstyret cAPGi-5HaxD2HaxD er i samsvar med de grunnleggende krav og øvrige relevante krav i direktiv 2014/53/EU. Den fulle teksten til EU-samsvarserklæringen er tilgjengelig på følgende internettadresse: https://mikrotik.com/products |
| PL | Mikrotīkls SIA niniejszym oświadcza, że typ urządzenia radiowego cAPGi-5HaxD2HaxD jest zgodny z dyrektywą 2014/53/UE. Pełny tekst deklaracji zgodności UE jest dostępny pod następującym adresem internetowym: https://mikrotik.com/products |
| PT | O(a) abaixo assinado(a) Mikrotīkls SIA declara que o presente tipo de equipamento de rádio cAPGi-5HaxD2HaxD está em conformidade com a Diretiva 2014/53/UE. O texto integral da declaração de conformidade está disponível no seguinte endereço de Internet: https://mikrotik.com/products |
| RO | Prin prezenta, Mikrotīkls SIA declară că tipul de echipamente radio cAPGi-5HaxD2HaxD este în conformitate cu Directiva 2014/53/UE. Textul integral al declarației UE de conformitate este disponibil la următoarea adresă internet: https://mikrotik.com/products |
| SK | Mikrotīkls SIA týmto vyhlasuje, že rádiové zariadenie typu cAPGi-5HaxD2HaxD je v súlade so smernicou 2014/53/EÚ. Úplné EÚ vyhlásenie o zhode je k dispozícii na tejto internetovej adrese: https://mikrotik.com/products |
| SL | Mikrotīkls SIA potrjuje, da je tip radijske opreme cAPGi-5HaxD2HaxD skladen z Direktivo 2014/53/EU. Celotno besedilo izjave EU o skladnosti je na voljo na naslednjem spletnem naslovu: https://mikrotik.com/products |
| SV | Härmed försäkrar Mikrotīkls SIA att denna typ av radioutrustning cAPGi-5HaxD2HaxD överensstämmer med direktiv 2014/53/EU. Den fullständiga texten till EU-försäkran om överensstämmelse finns på följande webbadress: https://mikrotik.com/products |

## WLAN

| Operating Frequency / Maximum output power Betriebsfrequenz / maximale Ausgangsleistung Fréquence de fonctionnement / puissance de sortie maximale Frequenza operativa / massima potenza di uscita Frecuencia de funcionamiento / potencia de salida máxima Рабочая частота / максимальная выходная мощность | 2400-2483.5 MHz / 20 dBm |
| --- | --- |
| 5150-5250 MHz / 23 dBm | |
| 5250-5350 MHz / 20 dBm | |
| 5470-5725 MHz / 30 dBm | |
| 5725-5850 MHz / 14 dBm | |
| 5850-5895 MHz / 14 dBm | |

:::warning
This MikroTik device meets Maximum WLAN transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen WLAN- Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.

The WLAN function for this device is restricted to indoor use only when operating in the 5150 to 5350 MHz frequency range. / Die WLAN-Funktion dieses Geräts ist nur für die Verwendung in Innenräumen im Frequenzbereich 5150 bis 5350 MHz beschränkt. / La fonction WLAN de cet appareil est limitée à une utilisation en intérieur uniquement lorsqu'il fonctionne dans la gamme de fréquences 5150 à 5350 MHz. / La funzione WLAN per questo dispositivo è limitata all'uso interno solo quando si opera nella gamma di frequenza da 5150 a 5350 MHz. / La función WLAN para este dispositivo está restringida al uso en interiores solo cuando se opera en el rango de frecuencia de 5150 a 5350 MHz. / Функция WLAN для этого устройства ограничена использованием внутри помещения только при работе в диапазоне частот от 5150 до 5350 МГц.
:::

![Table of country codes with a book icon marked with an exclamation mark](/img/6250b391e18aff84.webp)

限制仅适用于 5 GHz。

(EN) 技术规格 / (DE) Technische Spezifikationen / (FR) Spécifications techniques / (IT) Specifiche tecniche / (ES) Especificaciones técnicas / (RU) Технические характеристики：

(EN) Product Power Input Options(DE) Produkt Stromquellen Optionen(FR) Options d'entrée d'alimentation du produit(IT) Opzioni di ingresso alimentazione del prodotto(ES) Opciones de entrada de energía del producto(RU) Параметры входной мощности продукта
(EN) DC Adapter Output Specification(DE) Ausgangsspezifikationen des Gleichstromadapters(FR) Spécifications de sortie de l'adaptateur de courant continu(IT) Specifiche di uscita dell'adattatore di corrente continua(ES) Especificaciones de salida del adaptador de corriente continua(RU) Выходные характеристики адаптера постоянного тока
(EN) IP class of the enclosure(DE) IP-Klasse des Gehäuses(FR) Classe IP du boîtier(IT) Classe IP della custodia(ES) Clase de IP del recinto(RU) Класс защиты корпуса IP
(EN) Operating Temperature(DE) Betriebstemperatur(FR) température de fonctionnement(IT) temperatura di esercizio(ES) Temperatura de funcionamiento(RU) Рабочая Температура

电压，V
电流，A

DC 插孔（18 - 57 V DC）；Ethernet PoE 输入（18 - 57 V DC）
24
1.5
IP20
-40°..+70°C
