---
title: "NetMetal ac²"
slug: /netmetal-ac
source: https://manual.mikrotik.com/hardware/netmetal-ac
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-20T00:21:49.328Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![NetMetal ac²](/img/0d9b97cbb07a1832.webp)

## [NetMetal ac²](https://mikrotik.com/product/netmetal_ac2) (RBD23UGS-5HPacD2HnD-NM)

## 安全警告 {#safety-warnings}

- 处理任何设备之前，请先了解电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应按照所有国家和地区的法律法规执行。
- 在任何墙面上安装接入点的所有安装方式均需获得当地管辖部门的认可。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计用于在室外立杆上安装。开始安装前，请仔细阅读安装说明。使用错误的硬件和配置，或未遵循正确的操作步骤，可能导致人员处于危险境地并损坏系统。
- 仅使用制造商批准且可在本产品原包装中找到的电源和附件。
- 将系统连接到电源之前，请先阅读安装说明。
- 我们无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 如果设备发生故障，请断开其电源。最快的断开方式是从电源插座上拔下电源插头。
- 客户有责任遵守当地国家的法规，包括在合法频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。
- 这是 A 类设备。在居住环境中，本产品可能造成无线电干扰，此时用户可能需要采取适当的措施。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

配置与 AP 模式下的 PTP Bridge 相同，区别在于 PTMP 部署时无线模式设置为 `ap_bridge`。可直接使用该地址访问路由器。如果设备连接到已启用 DHCP Server 的网络，在网桥接口上配置的 DHCP Client 将获取 IP 地址，该地址可用于访问路由器。

按照以下简要步骤设置设备：

- 打开上盖；
- 使用以太网线将设备连接到随附 PoE 供电器上标有 data+power 的一端；
- 将 PoE 供电器的 data 端连接到计算机；
- 将电源适配器连接到 PoE 供电器；
- 通过 **WebFig** 或 **WinBox** 工具（https://mt.lv/winbox）使用网页浏览器配置设备。**提供多种配置方式以确保可访问性；**
- 打开 http://192.168.88.1 访问 **WebFig**；如需使用 **WinBox**，请下载该工具，进入 **Neighbors** 标签页，然后单击 MAC 地址。用户名为“**admin**”，密码为空（部分型号的用户名和无线密码请查看贴纸）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分查找所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件更新到最新版本可确保获得最佳性能、稳定性以及安全更新；
- 在“Quick Set”菜单中进行以下设置：选择您所在的国家/地区，以应用该国家/地区的法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## 扩展槽和端口 {#extension-slots-and-ports}

- 千兆以太网端口，支持自动交叉/直通线缆校正（Auto MDI/X）。可使用直通或交叉线缆连接其他网络设备。

- SFP 端口。
- 外置 SMA 天线连接器。
- MiniPCIe 插槽。
- 集成无线模块，工作频率 2.4 GHz，支持 802.11b/g/n 协议。
- 集成无线模块，工作频率 5 GHz，支持 802.11a/n/ac 协议。
- USB type-A。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 启动期间按住此按钮，直到 LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开即可开启 CAP 模式。设备随后将查找 CAPsMAN 服务器（共 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（共 15 秒）。
无论使用上述哪种方式，如果在给设备通电之前按下按钮，系统将加载备份 RouterBOOT 加载器。适用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装包含随设备附带的以下配件：

- EU 开关电源 48 V ⎓ 0.95 A 45.6 W。
- 千兆 PoE 供电器。
- K-27 DIN 导轨支架安装套件。
- 软管卡箍 40/60 w2 A2 9 mm。
支持的 SFP 模块请参阅 [MikroTik 有线接口兼容性](./docs/wired-connections/mikrotik-wired-interface-compatibility/) 表。

## MiniPCIe 插槽使用 {#minipcie-slot-usage}

该 NetMetal 版本未安装调制解调器。安装模块需要取下上盖并打开底盖。安装 miniPCIe 模块应由具备资质的人员操作，处理电气设备时请遵循安全预防措施：

1. 拆包和操作电子元件时使用腕部接地带，以免发生静电放电（ESD）损坏。
2. 使用 HEX3 螺丝刀卸下四颗螺丝。

![NetMetal ac² with the top cover lifted and arrows at the four screws to remove](/img/3d63a4287bb06b8b.webp)

1. 向上抬起顶盖将其取下。
2. 找到 PCB 上的 miniPCIe 插槽，并卸下两颗出厂时固定的螺丝。

![NetMetal ac² board with the miniPCIe slot marked by an arrow](/img/d6c2929801f06cb6.webp)

1. 将随附的厚导热垫贴到卡上，然后将卡装入 miniPCIe 插槽，使导热垫位于 PCB 与卡之间。
2. 使用之前卸下的两颗螺丝将卡固定到位。
3. 将灰色 uFL 接头连接到调制解调器的 MAIN 天线接头，将黑色线缆连接到辅助（AUX）接头。
4. 将较薄的导热垫贴到卡的顶部。

![NetMetal ac² housing with two cable holes marked for SMA connectors](/img/5c2c2beff2ec1921.webp)

1. 为 SMA 连接器钻孔。
2. 穿引网卡线缆。
3. 重新组装。

组装时，确保橡胶密封圈牢固地贴合机壳周围并均匀展开，以防进水。机壳螺钉扭矩 2,5 Nm。
为已安装的网卡安装天线时，请确保天线之间相互分开，并与无线天线保持足够的距离。

## 天线使用 {#antenna-usage}

天线安装。警告：安装人员有责任确保在美国（或适用 FCC 规则的地方）使用经授权的天线时，仅使用经该产品认证的天线。根据 FCC 规则 CFR47 第 15.204 部分，明确禁止使用未经该产品认证的任何其他天线。安装人员应根据国家法规和天线类型配置天线的输出功率级别。带接头的设备需要由专业人员安装，以确保符合健康与安全要求。
经批准的 2GHz 天线列表：

- 5 dBi Dipole ACOMNIRPSMA
LIST OF APPROVED 5GHz ANTENNAS:

- 30 dBi 抛物面天线 MTAD-5G-30D3
- 19 dBi 扇区天线 MTAS-5G-19D120
可使用与上述类型相同且增益更低的天线，以符合认证要求。
有关无线接口的详细信息：[无线接口](./docs/wireless/abgn/wireless-interface/)

## 规格 {#specifications}

有关该产品的详细信息、规格、图片、下载和测试结果，请访问产品网页：https://mikrotik.com/product/netmetal_ax

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

FCC ID: TV7RB922-5HPACT, TV7RB921-5SHPACT, TV7A21GS-5HPACD.

本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境提供合理保护，防止有害干扰。

本设备产生、使用并可辐射射频能量，如未按说明书安装和使用，可能对无线电通信造成有害干扰。在居住区使用本设备很可能造成有害干扰，在此情况下，用户需自行承担费用纠正干扰。

FCC 警告：未经合规责任方明确批准的任何更改或修改，均可能导致用户无权操作本设备。
本设备符合 FCC 规则第 15 部分的规定。操作须满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受收到的任何干扰，包括可能导致意外操作的干扰。本设备及其天线不得与任何其他天线或发射器位于同一位置，也不得与其协同工作。

**重要：射频辐射暴露。**

本设备符合针对非受控环境规定的 FCC 射频辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间的最小距离应为 20 cm。

**天线安装。警告：** 在美国（或 FCC 规则适用的地区）使用授权天线时，安装人员有责任确保仅使用与本产品一起认证的天线。根据 FCC 规则 CFR47 part 15.204，严禁使用除与本产品一起认证的天线以外的任何天线。安装人员应根据国家法规和天线类型配置天线的输出功率电平。带连接器的设备需要专业安装，以确保符合健康和安全要求。

经批准的 2GHz 天线列表：
• 24 dBi 碟形天线 DC 24-HD-PFIP
• 20 dBi 平板天线 WLP-2450-20
• 17 dBi 扇区天线 SA 24-90-17-WB
• 15 dBi 全向天线（杆式）WL0-2450-15
• 13 dBi 全向天线（水平极化）HP, 0DH 24-13
经批准的 5GHz 天线列表：
• 8.5 dBi 全向天线 MTI Wireless MT-482016NA
• 24 dBi 平板天线 Pacific Wireless PA58-24
• 32 dBi 碟形天线 Pacific Wireless HDDA5W-32-DP
在符合认证要求的情况下，可以使用与上述天线类型相同且增益更低的天线。

## Innovation, Science and Economic Development Canada

IC: 7442A-D2352AC

本设备符合加拿大工业部免许可 RSS 标准。其运行需满足以下两个条件：(1) 本设备不得造成干扰；(2) 本设备必须接受任何干扰，包括可能导致设备意外运行的干扰。
本设备符合加拿大工业部适用于免许可无线电设备的相关 CNR 要求。其使用须满足以下两个条件：(1) 设备不得产生干扰；(2) 用户必须接受设备所承受的任何无线电干扰，即使该干扰可能影响设备的正常运行。

本 A 类数字设备符合加拿大 ICES-003。

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

在 5150–5250 MHz 频段内工作的设备仅限室内使用，以降低对同信道移动卫星系统产生有害干扰的可能性。

在 5 150 至 5 250 MHz 频段内工作的设备仅限室内使用，以降低对使用相同信道的移动卫星系统造成有害干扰的风险。

**重要：射频辐射暴露。**

本设备符合 FCC 针对非受控环境规定的射频辐射暴露限值。安装和操作本设备时，辐射器与身体任何部位之间的最小距离应为 20 cm。

## UKCA marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

| Частотный диапазон | Мощность передатчика |
| --- | --- |
| 5150-5350 МГц, 5650-5850 МГц | ≤100 мВт |

*Доступные частотные каналы могут различаться в зависимости от модели продукта и сертификации.

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

频率范围（最大输出功率）：5725-5850 MHz（30 dBm）。可用频率信道因型号和产品认证而异。

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

本设备的运行须满足以下两个条件：

- 该设备可能不会产生有害干扰，并且
- 该设备必须接受任何干扰，包括可能导致其非预期运行的干扰。
制造商：MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## 乌克兰国家通信与信息化监管委员会{#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

制造商：MikroTikls SIA，Brivibas gatve 214i，里加，拉脱维亚，LV1039。

Робоча частота (Максимальна вихідна потужність): 5150-5250 МГц (23 дБм), 5250-5350 МГц (20 дБм), 5470-5725 МГц (27 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Mikrotīkls SIA 特此声明，无线电设备类型 RouterBOARD 符合指令 2014/53/EU 的要求。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products

### 频段使用条款 {#frequency-bands-terms-of-use}

| **频率范围（适用于相应型号）** | **使用的信道** | **最大输出功率（EIRP）** | **限制** |
| --- | --- | --- | --- |
| 2412-2472 MHz | 1 - 13 | 20 dBm | 在所有欧盟成员国使用不受任何限制 |
| 5150-5250 MHz | 26 - 48 | 23 dBm | 仅限室内使用* |
| 5250-5350 MHz | 52 - 64 | 20 dBm | 仅限室内使用* |
| 5470-5725 MHz | 100 - 140 | 27 dBm | 在所有欧盟成员国使用不受任何限制 |

**客户有责任遵守当地国家法规，包括在法律允许的频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装！**

本 MikroTik 设备符合 ETSI 规定中 WLAN 最大发射功率限值。详细信息请参阅上文的《符合性声明》。 / This MikroTik device meets Maximum WLAN transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen WLAN- Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.

![Read the instructions pictogram](/img/0561b3ba8c95a35c.webp)

本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。
