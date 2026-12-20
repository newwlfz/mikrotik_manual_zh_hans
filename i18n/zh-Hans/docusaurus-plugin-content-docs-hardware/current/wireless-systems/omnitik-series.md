---
title: "OmniTIK 系列"
slug: /omnitik-series
source: https://manual.mikrotik.com/hardware/omnitik-series
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-20T00:21:49.328Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "OmniTIK 系列"
---

:::info[本文涵盖]

- **[OmniTIK 5 ac](https://mikrotik.com/product/rbomnitikg_5hacd)** (RBOmniTikG-5HacD)
- **[OmniTIK 5 PoE ac](https://mikrotik.com/product/rbomnitikpg_5hacd)** (RBOmniTikPG-5HacD)
- **[OmniTIK 5 PoE](https://mikrotik.com/product/RBOmniTikUPA-5HnDr2)** (RBOmniTikUPA-5HnD)
- **[OmniTIK 5](https://mikrotik.com/product/RBOmniTikU-5HnDr2)** (RBOmniTikU-5HnD)
:::

该设备需要升级到 RouterOS v7.11.2 或最新版本，以确保符合当地主管部门法规。
最终用户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。

*产品技术规格、宣传册及更多信息请访问 https://mikrotik.com/products*
*包含更多信息的软件配置手册请访问 https://mt.lv/help*

*MikroTik 设备用于专业用途；如果您不具备相应资质，请咨询顾问 https://mikrotik.com/consultants*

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

**重要：射频辐射暴露。**

- 本设备符合 IC 针对非受控环境所规定的辐射暴露限值。安装和使用本设备时，辐射体与身体任何部位之间应保持至少 30 cm 的距离。

## 首次使用 {#first-use}

第一个以太网接口始终配置为 WAN 端口（受防火墙保护，启用 DHCP Client，并禁用 MAC 连接/发现）。其他以太网端口和无线接口会添加到本地 LAN 网桥，并设置为 192.168.88.1/24 地址且配置 DHCP Server。

- 打开底部盖子。
- 将 PC 或 LAN 网线连接到以太网端口。
- 按“供电”章节所述连接电源。
- 将 LAN 计算机的 IP 配置设置为自动（DHCP）。
- 设备的默认 IP 地址为 192.168.88.1，在网页浏览器中打开该地址即可开始配置。用户名为 admin，没有密码（部分型号的 user 和无线密码请查看标签）。
- 建议点击“Check for updates”按钮，将 RouterOS 软件更新到最新版本，以确保最佳性能和稳定性。
- 在加载的界面中选择国家/地区，应用国家/地区法规设置，并设置密码。
建议点击“Check for updates”按钮，将 RouterOS 软件更新到最新版本，以确保最佳性能和稳定性。除本文档所述内容外，RouterOS 还包含许多配置选项。建议访问 RouterOS 文档页面以熟悉这些功能：https://mt.lv/help 如果无法建立 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自互联网端口的所有访问均被屏蔽）。

## 供电 {#powering}

设备可通过以下方式供电：

- 以太网端口支持无源 PoE 12-57 V DC ⎓。对于 Omnitik 5 型号，为 11-30 V。
最大负载下的功耗可达 14 W。
PoE 版本支持 12-57 V DC，最大功耗为 18W，连接附件时为 66 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将以太网线从设备连接到 PoE 适配器的 PoE+DATA 端口；
- 将以太网线从本地网络 (LAN) 连接到 PoE 适配器；
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 电源输出 {#power-output}

*仅适用于 OmniTik 5 PoE ac：* 此设备可通过其以太网端口为外部设备提供 PoE 供电。这样无需额外的 PoE 注入器即可为其他设备供电，十分方便。输出电压与输入电压相同。此模式下每个以太网端口的最大输出为 1A（所有端口的总最大值为 2A）。要达到最大输出功率，建议使用高电压适配器并配合随附的 PoE 注入器为 OmniTik 设备供电（48/56V），因为 802.3af/at 输入限制为 30W，而 OmniTik 自身最多消耗 15W。在 RouterOS 中启用 Power Output 后，以太网 LED 会额外显示红色（绿色表示以太网链路已建立，红色表示有电但无链路，红绿同时亮表示既有链路又有供电）。

## 安装 {#mounting}

在设备背面滑动随附的立杆安装适配器，使卡扣朝前，直至卡扣卡入到位。

![OmniTIK 5 PoE ac front view, white cylindrical outdoor unit](/img/8d05977a197feefd.jpg)

## [OmniTIK 5 PoE ac](https://mikrotik.com/product/rbomnitikpg_5hacd) (RBOmniTikPG-5HacD)

使用随附的喉箍将设备固定到立杆或桅杆上。可调节的 QuickMount 适配器需单独购买。

![OmniTIK mounted on a pole with a steel strap, port door at the bottom](/img/02ac439176662f7a.webp)

OmniTik 配有用于固定端口盖的锁紧螺钉，可使用 5 mm 内六角螺丝刀将其锁紧。

## 接地 {#grounding}

安装基础设施（铁塔和桅杆）必须正确接地。
请将所有松动的以太网线和天线线缆固定在立杆或桅杆上，距设备约 30cm 处，以免线缆的重量拉扯端口和连接器。

## 扩展槽和端口 {#extension-slots-and-ports}

- 5 个千兆以太网端口，支持自动交叉/直通线缆校正（Auto MDI/X），因此可使用直通线或交叉线连接其他网络设备。
- 1 个集成无线 5GHz 802.11a/n/ac，2x2 MIMO，内置栅格天线，最大增益 7.5dBi。

## 按钮和跳线 {#buttons-and-jumpers}

`reset` 按钮具有以下功能：

- 在启动期间按住此按钮，直到 LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置（总计 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开可开启 CAP 模式。设备现在将查找 CAPsMAN 服务器（总计 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（总计 15 秒）。
无论使用上述哪种选项，如果在设备通电前按下按钮，系统将加载备份 RouterBOOT 加载程序。可用于 RouterBOOT 调试和恢复。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

| Model | FCC ID |
| --- | --- |
| RBOmniTikG-5HacD | TV7OMNITIKPG5HACD |
| RBOmniTikPG-5HacD | TV7OMNITIKPG5HACD |
| RBOmniTikUPA-5HnD | TV7RBOMNITIK5HND |
| RBOmniTikU-5HnD | TV7RBOMNITIK5HND |

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境提供合理保护，防止有害干扰。

本设备产生、使用并可辐射射频能量，如未按说明书安装和使用，可能对无线电通信造成有害干扰。在居住区使用本设备很可能造成有害干扰，在此情况下，用户需自行承担费用纠正干扰。

**FCC 警告：** 任何未经合规责任方明确批准的变更或修改，均可能导致用户无权操作本设备。
本设备符合 FCC 规则 Part 15 的规定。操作须满足以下两个条件：（1）本设备不得造成有害干扰；（2）本设备必须接受任何接收到的干扰，包括可能导致非预期操作的干扰。本设备及其天线不得与其他任何天线或发射器共址或联合运行。

**重要：射频辐射暴露。**

本设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间应保持至少 20 cm 的距离。

**天线安装。警告：** 安装人员有责任确保，在美国（或适用 FCC 规则的地区）使用授权天线时，仅使用经本产品认证的天线。根据 FCC 规则 CFR47 part 15.204，严禁使用未经本产品认证的任何其他天线。安装人员应根据国家法规和天线类型配置天线的输出功率电平。带连接器的设备必须由专业人员安装，以确保符合健康与安全要求。

**LIST OF APPROVED 5 GHz ANTENNAS:**

- 8.5 dBi 全向天线（型号：MT-482016/N/A）；
- 24 dBi 平板天线（型号：PA58-24-ANT）；
- 32 dBi 碟形天线（型号：HDDA5W-32-DP2）；
与上述天线类型相同且增益更低的天线也可根据认证使用。

## Innovation, Science and Economic Development Canada

| Model | IC |
| --- | --- |
| RBOmniTikG-5HacD | 7442A-OMNTKPG5AC |
| RBOmniTikPG-5HacD | 7442A-OMNTKPG5AC |
| RBOmniTikUPA-5HnD | 7442A-OMNTK5HND |
| RBOmniTikU-5HnD | 7442A-OMNTK5HND |

本设备符合加拿大工业部免许可 RSS 标准。其运行须满足以下两个条件：(1) 本设备不得产生干扰；(2) 本设备必须接受任何干扰，包括可能导致本设备运行异常的干扰。
Le présent appareil est conforme aux CNR d'Industrie Canada applicables aux appareils radio exempts de licence. L'exploitation est autorisée aux deux conditions suivantes : (1) l'appareil ne doit pas produire de brouillage, et (2) l'utilisateur de l'appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d'en compromettre le fonctionnement.

本 A 类数字设备符合加拿大 ICES-003。

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

在 5150–5250 MHz 频段内工作的设备仅限室内使用，以降低对同信道移动卫星系统产生有害干扰的可能性。

在 5 150 至 5 250 MHz 频段内工作的设备仅限室内使用，以降低对使用相同信道的移动卫星系统造成有害干扰的风险。

**重要：射频辐射暴露。**

本设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间应保持至少 20 cm 的距离。

**天线安装警告：** 安装人员有责任确保在加拿大（或适用 IC 规则的地方）使用经授权的天线时，仅使用经该产品认证的天线。安装人员应根据国家法规和每种天线类型配置天线的输出功率水平。带连接器的设备需要专业安装，以确保符合健康和安全要求。

**LIST OF APPROVED 5 GHz ANTENNAS:**

- 8.5 dBi 全向天线（型号：MT-482016/N/A）
- 24 dBi 平板天线（型号：PA58-24-ANT）
- 32 dBi 碟形天线（型号：HDDA5W-32-DP2）
根据认证，也可以使用与上述类型相同且天线增益更低的天线。

## UKCA marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

| Частотный диапазон | Мощность передатчика |
| --- | --- |
| 5150-5350 МГц, 5650-5850 МГц | ≤100 мВт |

*Доступные частотные каналы могут различаться в зависимости от модели продукта и сертификации.

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу.

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

频率范围（最大输出功率）：5725-5850 MHz（30 dBm）。可用频率信道因型号和产品认证而异。

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

本设备的运行须满足以下两个条件：

- 本设备可能不会造成有害干扰，且。
- 本设备必须接受任何干扰，包括可能导致其非预期操作的干扰。
制造商：MikroTikls SIA, Unijas iela 2, Riga, LV-1039, Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## 乌克兰国家通信与信息化监管委员会{#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

制造商：MikroTikls SIA，Unijas iela 2，里加，拉脱维亚，LV1039。

Робоча частота (Максимальна вихідна потужність): 5470-5725 МГц (27 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

制造商：MikroTikls SIA, Unijas iela 2. Riga, Latvia, LV1039.

Mikrotīkls SIA 特此声明，无线电设备类型 RouterBOARD 符合指令 2014/53/EU 的要求。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products

### 频段使用条款 {#frequency-bands-terms-of-use}

| **频率范围（适用于相应型号）** | **使用信道** | **最大输出功率（EIRP）** | **限制** |
| --- | --- | --- | --- |
| 5470-5725 MHz | 100 - 140 | 27 dBm | 在所有欧盟成员国使用不受任何限制 |

**客户有责任遵守当地国家法规，包括在法律允许的频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装！**

本 MikroTik 设备符合 ETSI 规定中 WLAN 最大发射功率限值。详细信息请参阅上文的《符合性声明》。 / This MikroTik device meets Maximum WLAN transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen WLAN- Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.
