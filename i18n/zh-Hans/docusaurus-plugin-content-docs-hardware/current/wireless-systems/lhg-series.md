---
title: "LHG-series"
slug: /lhg-series
source: https://manual.mikrotik.com/hardware/lhg-series
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T23:52:51.719Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

:::info[本文涵盖以下内容]

- **[LHG 2](https://mikrotik.com/product/lhg_2)** (RBLHG-2nD)
- **[LHG 5](https://mikrotik.com/product/RBLHG-5nD)** (RBLHG-5nD)
- **[LHG HP5](https://mikrotik.com/product/RBLHG-5HPnD)** (RBLHG-5HPnD)
- **[LHG 5 ac](https://mikrotik.com/product/lhg_5_ac)** (RBLHGG-5acD)
:::

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，请了解与电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家法律法规。
- 将接入点安装到任何墙面的所有安装方法均须获得当地主管部门的认可。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计为安装在室外的立杆上。开始安装前请仔细阅读安装说明。未使用正确的硬件和配置，或未遵循正确的操作步骤，可能导致人员处于危险境地并损坏系统。
- 仅使用制造商认可的电源和配件，这些均可在本产品的原包装中找到。
- 将系统连接到电源之前，请阅读安装说明。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 设备发生故障时，请断开其电源。最快的断开方式是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家法规，包括在合法频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员进行安装。

LHG 是一款内置定向天线的室外无线路由器。它可用作 CPE，或用于点对点链路（使用 RouterOS 无线模式“bridge”作为单客户端 AP，以用于点对点场景）。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。安装和操作本 MikroTik 设备时，与您的身体、职业用户或公众的距离不得小于 40 厘米。

## 快速入门 {#quickstart}

- 打开以太网门，将以太网线连接到以太网端口，将以太网线的另一端连接到随附的 PoE 供电器。
- 使用以太网线将设备连接到随附的 PoE 供电器的 data+power 端；
- 将 PoE 供电器的 data 端连接到计算机；
- 将电源适配器连接到 PoE 供电器；
- 使用网页浏览器通过 **WebFig** 或 **WinBox** 工具（https://mt.lv/winbox）配置设备。**提供多种配置方式以确保可访问性；**
- 打开 http://192.168.88.1 访问 **WebFig**；对于 **WinBox**，请下载该工具，进入 **Neighbors** 选项卡，然后单击 MAC 地址。用户名为“**admin**”，无密码（对于某些型号，请查看贴纸上的用户名和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件更新到最新版本可确保获得最佳性能、稳定性和安全更新；
- 在“Quick Set”菜单中设置以下内容：选择您的国家/地区，以应用国家/地区法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## 组装与安装 {#assembly-and-mounting}

- 将两根支腿安装到 LHG 外壳上。

![LHG dish with two legs attached, front view](/img/4b843b31ec032a91.jpg)

## [LHG 5](https://mikrotik.com/product/RBLHG-5nD) (RBLHG-5nD)

- 将组装好的 LHG 设备卡入网格的相应位置。
- 用两颗自攻螺钉固定支腿（使用 PH2 十字螺丝刀）。
![LHG-5axD 支腿插槽，红色箭头指向固定点](/img/4333f6bb76f982d7.webp)

该设备设计为使用扎带或钢制卡箍固定在立杆上，如图所示。使用随附钢制卡箍时的夹紧直径为 35 – 70 mm。

![LHG-5axD on a pole with two clamps, numbered arrows at the device, the pole and the clamps](/img/e29801f908debc24.webp)

- 将随附的钢制卡箍穿过设备。
- 将设备安装到立杆上。
- 对齐并拧紧卡箍，固定设备。可选：如有需要，可在安装设备之前，将随附的 5 度调节适配器插入安装环所插入的顶部或底部插槽中。这样，当设备拧紧到垂直立杆上时，会产生额外的向上或向下倾角。

![LHG-5axD mounting ring slot where the adapter is inserted, top or bottom](/img/0aaffeda7585ef66.webp)

设备带有接地连接（标有 ⏚），应将其连接到设备使用所在塔架或建筑物的接地装置。这可显著降低静电放电和雷击造成损坏的风险。
警告！安装和操作本设备时，设备与人体之间应保持至少 40 cm 的距离。在居住环境中操作本设备可能会产生无线电干扰。

将以太网线连接到门下方的以太网端口，并按图示穿过支腿：

![LHG-5axD rear with the cable running under the door and through the leg](/img/6a72f386ce5fdaa5.webp)

可单独购买额外的安装支架：

LHG mount

![LHG mount bracket with U bolt, nuts and screws](/img/bb1a08169dd25567.webp)

solidMOUNT

![solidMOUNT bracket with U bolt, screws and hex key](/img/bb890f595de6c700.webp)

## 供电 {#powering}

该设备仅支持通过 Passive PoE 注入器供电。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将以太网线从设备连接到 POE 适配器的 POE 端口。
- 将以太网线从 LAN 连接到 POE 适配器的 LAN 端口，请注意数据与电力流向的箭头。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 配置 {#configuration}

登录后，建议在 QuickSet 菜单中点击“Check for updates”按钮，因为将 RouterOS 软件更新到最新版本可确保最佳的性能和稳定性。对于无线型号，请确保已选择设备将使用所在的国家/地区，以符合当地法规。
除本文档所述内容外，RouterOS 还包含许多配置选项。建议从此处开始熟悉各项功能：https://mt.lv/help。如果无法建立 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接设备的 MAC 地址（默认情况下，Internet 端口的所有访问均被阻止）。
为便于恢复，可以从网络启动设备，详情请参阅相应章节。

## 扩展槽和端口 {#extension-slots-and-ports}

- 一个以太网端口，支持自动交叉/直通线缆校正（Auto MDI/X），因此可使用直通线或交叉线连接其他网络设备。
- 一个集成 2x2 MIMO 的无线设备，内置栅格天线。
LHG 2 双链 18 dBi，2.4GHz，802.11b/g/n。最大功耗 5 W。
LHG 5 双链 24.5 dBi，5GHz，802.11 a/n。最大功耗 6 W。
LHG HP5 双链 24dBi，5GHz，802.11 a/n。最大功耗 7 W。
LHG 5 ac 双链 24.5dBi，5GHz，802.11 a/n/ac。最大功耗 8 W。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 在启动期间按住此按钮，直到 LED 灯开始闪烁，松开按钮即可重置 RouterOS 配置（总计 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开即可开启 CAPs 模式（总计 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（总计 15 秒）。
无论使用上述哪种选项，如果在设备通电前按下按钮，系统都会加载备份 RouterBOOT 引导程序。这对于 RouterBOOT 调试和恢复很有用。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

- LHG-5 安装套件。
- POE Injector/Gigabit POE injector（用于 LHGG-5acD）。
- LHG-5G-390 mm 碟形天线 3,0x2.5x0,5 mm。
- DC ⎓ EU/US 开关电源 24 V，0.38 A，9 W，Level VI，线缆：1.5 m）。
- 软管卡箍 SUS304（Philips 型；夹紧直径范围 35-70 mm）。

## 规格 {#specifications}

有关 LHG 产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/lhg_2
https://mikrotik.com/product/RBLHG-5nD
https://mikrotik.com/product/RBLHG-5HPnD
https://mikrotik.com/product/lhg_5_ac

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## MikroTik 移动应用 {#mikrotik-mobile-app}

![MikroTik mobile app icon](/img/8d294e5cd375c591.webp)

![Download on the App Store](/img/25f50553ffd86eaf.webp)

![Get it on Google Play](/img/b0984aa3ad3c6d58.webp)

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

| Model | FCC ID |
| --- | --- |
| LHG 2 | TV7LHG2ND |
| LHG 5 | TV7LHG5NDM |
| LHG 5 ac | TV7LHG5ACD |
| LHG HP5 | TV7LHG5HPND |

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

**LHG 5** 和 **LHG 5 ac** 已通过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境中的有害干扰提供合理保护。

本设备产生、使用并可辐射射频能量，如未按说明书安装和使用，可能对无线电通信造成有害干扰。在居住区使用本设备很可能造成有害干扰，在此情况下，用户需自行承担费用纠正干扰。

**LHG 2** 和 **LHG HP5** 已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限制要求。这些限制旨在为住宅环境中的有害干扰提供合理保护。
本设备会产生、使用并可能辐射射频能量，如果未按照说明进行安装和使用，可能会对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和开启设备来判定），建议用户尝试采取以下措施之一来纠正干扰：

- 重新调整接收天线的方向或位置。
- 增大设备与接收器之间的距离。
- 将设备连接到与接收器所接电路不同的插座上。
- 咨询经销商或有经验的无线电/电视技术人员以寻求帮助。
FCC 警告：任何未经负责合规的一方明确批准的更改或修改，都可能导致用户操作本设备的权限失效。
本设备符合 FCC 规则第 15 部分的规定。其运行需满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致运行异常的干扰。本设备及其天线不得与任何其他天线或发射器置于同一位置或联合运行。
**重要：射频辐射暴露。**
本设备符合 FCC 针对非受控环境规定的射频辐射暴露限值。安装和使用本设备时，辐射体与身体任何部位之间的最小距离应为 40 cm。

## Innovation, Science and Economic Development Canada

| Model | FCC ID |
| --- | --- |
| LHG 2 | 7442A-LHG2ND |
| LHG 5 | 7442A-LHG5NDM |
| LHG 5 ac | 7442A-LHG5ACD |
| LHG HP5 | 7442A-LHG5HPND |

本设备符合加拿大工业部免许可 RSS 标准。其运行需满足以下两个条件：(1) 本设备不得造成干扰；(2) 本设备必须接受任何干扰，包括可能导致设备运行异常的干扰。
Le présent appareil est conforme aux CNR d'Industrie Canada applicables aux appareils radio exempts de licence. L'exploitation est autorisée aux deux conditions suivantes : (1) l'appareil ne doit pas produire de brouillage, et (2) l'utilisateur de l'appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d'en compromettre le fonctionnement.
**重要：射频辐射暴露。**
本设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和使用本设备时，辐射体与身体任何部位之间的最小距离应为 40 cm。
**IMPORTANTE:** Cet équipement est conforme aux limites d'exposition au rayonnement IC définies pour un environnement non contrôlé. Cet équipement doit être installé et utilisé à une distance minimale de 40 cm entre le radiateur et toute partie de votre corps.

**LHG 5** 和 **LHG 5 ac**。本 A 类数字设备符合加拿大 ICES-003 标准。

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

**LHG 2** 和 **LHG HP5**。本 B 类数字设备符合加拿大 ICES-003 的要求。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

在 5150–5250 MHz 频段工作的设备仅限室内使用，以降低对同信道移动卫星系统产生有害干扰的可能性。
在 5 150 至 5 250 MHz 频段工作的设备仅限室内使用，以降低对使用相同信道的移动卫星系统造成有害干扰的风险。

## UKCA Marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

| Частотный каналы | Мощность передатчика |
| --- | --- |
| 2400-2483.5 МГц, 5150-5350 МГц, 5650-5850 МГц | ≤10 Вт |

*Доступные частотные каналы могут различаться в зависимости от модели продукта и сертификации.

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу.

![EAC conformity mark](/img/984ad54320693690.webp)

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

## Norma Oficial Mexicana

频率范围（最大输出功率）：2400-2483.5 MHz（30 dBm），5725-5850 MHz（30 dBm）。可用频道可能因型号和产品认证而异。

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

本设备的运行须满足以下两个条件：

本设备或装置可能不会造成有害干扰，并且。
本设备必须接受任何干扰，包括可能导致其非预期操作的干扰。

制造商：MikroTikls SIA, Unijas iela 2, Riga, LV-1039, Latvia.

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## 乌克兰国家通信与信息化监管委员会{#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

制造商：MikroTikls SIA，Unijas iela 2，里加，拉脱维亚，LV1039。

Робоча частота (Максимальна вихідна потужність): 2400-2483.5 МГц (30 дБм), 5150-5250 МГц (23 дБм), 5250-5350 МГц (20 дБм), 5470-5725 МГц (27 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

制造商：MikroTikls SIA，Unijas iela 2，Riga，Latvia，LV1039。

Mikrotīkls SIA 特此声明，无线电设备类型 RouterBOARD 符合指令 2014/53/EU 的要求。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products

### 频段使用条款 {#frequency-bands-terms-of-use}

| **频率范围（适用于相应型号）** | **使用的信道** | **最大输出功率（EIRP）** | **限制** |
| --- | --- | --- | --- |
| 2400-2483.5 MHz（仅 LHG 2） | 1 - 13 | 20 dBm | 在所有欧盟成员国使用均无任何限制 |
| 5150-5250 MHz | 26 - 48 | 23 dBm | 仅限室内使用* |
| 5250-5350 MHz | 52 - 64 | 20 dBm | 仅限室内使用* |
| 5470-5725 MHz | 100 - 140 | 27 dBm | 在所有欧盟成员国使用均无任何限制 |

**客户有责任遵守当地国家法规，包括在法律允许的频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装！**

本 MikroTik 设备符合 ETSI 法规规定的最大发射功率限制。详细信息请参阅上方的符合性声明。 / This MikroTik device meets Maximum TX power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen Sendeleistungsgrenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben in der Konformitätserklärung. Nähere Informationen finden Sie oben in der Konformitätserklärung / Cet appareil MikroTik respecte les limites de puissance TX maximale via les réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik soddisfa i limiti di potenza massima TX tramite le normative ETSI. Per informazioni più dettagliate consultare la Dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia TX a través de las normas ETSI. Para obtener información más detallada, consulte la Declaración de conformidad anterior / Это устройство MikroTik соответствует ограничениям максимальной мощности передачи согласно правилам ETSI. Для получения более подробной информации см. Декларацию соответствия выше.

![Read the instructions pictogram](/img/0561b3ba8c95a35c.webp)

本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。
