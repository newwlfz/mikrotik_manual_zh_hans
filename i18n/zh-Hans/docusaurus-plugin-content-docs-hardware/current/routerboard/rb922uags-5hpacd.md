---
title: "RB922UAGS-5HPacD"
slug: /rb922uags-5hpacd
source: https://manual.mikrotik.com/hardware/rb922uags-5hpacd
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T21:27:17.997Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![RB922UAGS-5HPacD](/img/480374f204f382a6.jpg)

## [RB922UAGS-5HPacD](https://mikrotik.com/product/RB922UAGS-5HPacD)

720 MHz CPU、128 MB RAM、1x 千兆以太网、1x SFP 插槽、1x miniPCIe、1x SIM、板载 802.11ac 双链 5 GHz 无线，RouterOS L4。完整规格和宣传资料请参阅 [RB922UAGS-5HPacD 产品页面](https://mikrotik.com/product/RB922UAGS-5HPacD)。

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，应了解电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家法律和法规。
- 在墙面上安装接入点的所有安装方法均须获得当地管辖部门的认可。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计用于户外安装在杆上，但也可在室内安装。开始安装前，请仔细阅读安装说明。未使用正确的硬件和配置或未遵循正确的操作步骤，可能会对人员造成危险并损坏系统。
- 仅使用制造商批准且可在本产品原包装中找到的电源和配件。
- 在将系统连接到电源之前，请阅读安装说明。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 设备发生故障时，请断开其电源。最快的方法是从电源插座上拔下电源插头。
- 客户有责任遵守当地国家的法规，包括在合法频率信道内运行、输出功率、布线要求和动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员进行安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 首次使用 {#first-use}

- 插入 miniPCIe 卡和 SIM 卡。
- 将天线线缆连接到 miniPCIe 卡。
- （可选）将设备安装到外壳中。
- 将以太网线缆连接到千兆以太网端口。
- 插入电源线以开启设备。
- 通过 192.168.88.1 访问设备。
- 用户名为 `admin`，没有密码（或对于某些型号，请查看标签上的用户密码和无线密码）。
- 选择您所在的国家/地区以应用国家/地区法规设置。
- 设置密码。

## 供电 {#powering}

设备可通过电源插孔或以太网端口供电：

- 直连电源插孔（外径 5.5 mm、内径 2 mm，母头，中心针为正极插头）支持 8-30 V DC。
- 以太网端口支持无源 PoE 供电 8-30 V DC。
最大负载下的功耗可达 17 W。

## 配置 {#configuration}

登录后，建议在 QuickSet 菜单中单击“检查更新”按钮，因为将 RouterOS 软件更新到最新版本可确保最佳性能和稳定性。对于无线型号，请确保已选择设备将使用的国家，以符合当地法规。
除本文档所述内容外，RouterOS 还包含许多配置选项。建议从这里开始熟悉各项可用功能：https://mt.lv/help 如果无法建立 IP 连接，可以使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自 Internet 端口的所有访问均被阻止）。
为进行恢复，可以从网络引导设备，请参阅 [Reset 按钮](./hardware/rb922uags-5hpacd/#reset-button)。

## 扩展槽和端口 {#extension-slots-and-ports}

- 一个千兆以太网端口可接收来自无源 PoE 注入器的 10-30 V DC 供电。
- 一个 SFP 笼。
- 一个 miniPCIe 插槽，用于安装 3G/4G/LTE 调制解调器或其他无线网卡。
- 一个 USB 端口。
- 两个 MMCX 连接器，用于内置 802.11ac 2x2 射频模块。
- 一个 SIM 插槽（需要 3G miniPCIe 卡）。

## 规格 {#specifications}

| Parameters | Description |
| --- | --- |
| **Product Code** | RB922UAGS-5HPacD |
| **Architecture** | MIPSBE |
| **CPU** | QCA9557, 1 core, 720 MHz |
| **RAM** | 128 MB |
| **Storage** | 128 MB, NAND |
| **Operating System** | RouterOS (license level 4) |
| **Wireless 5 GHz** | 802.11a/n/ac, 2 chains, 867 Mbit/s |
| **10/100/1000 Ethernet ports** | 1 |
| **SFP ports** | 1 (SFP DDMI) |
| **USB port** | 1 × USB type-A |
| **SIM slots** | 1 × Mini SIM |
| **miniPCIe slots** | 1 |
| **Number of DC inputs** | 2 (DC jack, PoE-in) |
| **PoE-in** | Passive PoE, 8-30 V |
| **DC jack input voltage** | 8-30 V |
| **Max power consumption** | 17 W |
| **Cooling type** | Passive |
| **Dimensions** | 105 × 105 mm |
| **Operating temperature** | -40 °C to +70 °C |
| **MTBF** | Approximately 100,000 hours at 25 °C |
| **Certification** | CE, FCC, IC, EAC, ROHS |
| **IP rating** | IP00 |

有关该产品的详细信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/RB922UAGS-5HPacD

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 在启动过程中按住此按钮，直到 LED 开始闪烁，然后松开按钮以重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开即可开启 CAP 模式。设备现在将查找 CAPsMAN 服务器（共 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开按钮，使 RouterBOARD 查找 Netinstall 服务器（共 15 秒）。
无论使用上述哪种方式，只要在为设备通电之前按下该按钮，系统都将加载备份 RouterBOOT 加载程序。适用于 RouterBOOT 调试和恢复。

## MiniPCIe 插槽使用 {#minipcie-slot-usage}

该设备配备 miniPCIe 插槽，支持 3G/4G/LTE 调制解调器或 Wi-Fi 模块。提供 SIM 插槽用于配合 miniPCIe 调制解调器使用，不能单独使用。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

FCC ID: TV7RB922-5HPACTM

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。
本设备会产生、使用并可能辐射射频能量，如果未按说明安装和使用，可能会对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和开启设备来判断），建议用户尝试采取以下措施之一来纠正干扰：

- 重新调整接收天线的方向或位置。
- 增加设备与接收器之间的距离。
- 将设备连接到与接收器所连接电路不同的插座上。
- 请咨询经销商或有经验的无线电/电视技术人员以寻求帮助。
**FCC 警告：** 未经合规责任方明确批准的任何更改或修改，都可能导致用户失去操作该设备的权限。
本设备符合 FCC 规则第 15 部分。操作须满足以下两个条件：（1）本设备不得产生有害干扰；（2）本设备必须接受收到的任何干扰，包括可能导致意外操作的干扰。本设备及其天线不得与任何其他天线或发射器处于同一位置或配合运行。

**重要提示：射频辐射暴露**。天线与用户之间必须保持至少 20 cm 的距离。在此配置下，可满足 FCC 针对普通人群/非受控环境规定的辐射暴露限值。

**天线安装。** 警告：安装人员有责任确保在美国（或适用 FCC 规则的地方）使用授权天线时，仅使用经本产品认证的天线。根据 FCC 规则 CFR47 part 15.204，严禁使用除经本产品认证的天线以外的任何天线。安装人员应根据国家法规并按天线类型配置天线的输出功率级别。带连接器的设备需要专业安装，以确保符合健康和安全要求。

## Innovation, Science and Economic Development Canada

IC: 7442A-9225HPACT
本设备符合加拿大工业部免许可 RSS 标准。操作须符合以下两个条件：（1）本设备不得造成干扰；（2）本设备必须接受任何干扰，包括可能导致设备非预期操作的干扰。
本设备符合加拿大工业部免许可 RSS 标准。操作须符合以下两个条件：（1）本设备不得造成干扰；（2）本设备的用户必须接受任何受到的无线电干扰，即使该干扰可能影响设备的正常运行。

本 B 类数字设备符合加拿大 ICES-003 标准。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

**重要：射频辐射暴露。**
本设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间应保持至少 20 cm 的距离。

## UKCA marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

| Частотный каналы | Мощность передатчика |
| --- | --- |
| 5150-5350 МГц, 5650-5850 МГц | ≤10 Вт |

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

Робоча частота (Максимальна вихідна потужність): 5470-5725 МГц (27 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Hereby, Mikrotīkls SIA declares that the radio equipment type RB922UAGS-5HPacD is in compliance with Directive 2014/53/EU. The full text of the EU declaration of conformity is available at the following internet address: https://mikrotik.com/products

### Frequency bands terms of use

| Frequency range (for applicable models) | Channels used | Maximum Output Power (EIRP) | Restriction |
| --- | --- | --- | --- |
| 5470-5725 MHz | 100 - 140 | 27 dBm | Without any restriction to use in all EU Member States |

** It is the customer's responsibility to follow local country regulations, including operation within legal frequency channels, output power, cabling requirements, and Dynamic Frequency Selection (DFS) requirements. All MikroTik radio devices must be professionally installed!*

This MikroTik device meets Maximum WLAN transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen WLAN- Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.
