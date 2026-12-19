---
title: "BaseBox-series"
slug: /basebox-series
source: https://manual.mikrotik.com/hardware/basebox-series
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T23:23:26.495Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![BaseBox-series](/img/715fc30cd77673f2.jpg)

## [BaseBox 5](https://mikrotik.com/product/RB912UAG-5HPnD-OUT) (RB912UAG-5HPnD-OUT)

:::info[本文涵盖]

- **[BaseBox 2](https://mikrotik.com/product/RB912UAG-2HPnD-OUT)** (RB912UAG-2HPnD-OUT)
- **[BaseBox 5](https://mikrotik.com/product/RB912UAG-5HPnD-OUT)** (RB912UAG-5HPnD-OUT)
- **[BaseBox 6](https://mikrotik.com/product/basebox_6)** (RB912UAG-6HPnD-OUT)
:::

BaseBox 是一款坚固且防风雨的室外设备，基于 RB912 无线路由器型号。它具备高功率无线和 1 个支持 MDI-X 自动检测的千兆以太网接口。设备带有 2 个 RPSMA 接口，用于连接外部天线。设备包装内包含电源适配器、PoE 注入器和 2 个安装环。在此情况下，设备上还留有额外位置，可安装更多 RP-SMA 接口。

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，应了解电路相关的危险，并熟悉防止事故的常规做法。
- 本产品的最终处置应遵循所有国家和地区的法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计用于户外安装在立杆上。开始安装前请仔细阅读安装说明。使用错误的硬件和配置或未遵循正确的操作流程，可能对人员造成危险并损坏系统。
- 仅使用制造商批准且可在本产品原包装中找到的电源和配件。
- 将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的方法是拔下电源插座上的电源插头。
- 客户有责任遵守当地国家/地区的法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择 (DFS) 要求。所有 MikroTik 无线设备必须由专业人员进行安装。
- 本设备为 A 类设备。在居住环境中，本产品可能造成无线电干扰，此时用户可能需要采取适当的措施。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。

## 首次使用 {#first-use}

选择供电方案，请参阅 Reset 按钮。

## 扩展槽和端口 {#extension-slots-and-ports}

BaseBox 2 model - 2.4 GHz, 802.11b/g/n.

- BaseBox 5 型号 - 5 GHz，802.11a/n。
- BaseBox 6 型号 - 6 GHz，802.11a/n。
- 1 个 10/100/1000 Gigabit Ethernet 端口，支持自动交叉/直通线缆纠正（Auto MDI/X），因此可以使用直通线或交叉线连接到其他网络设备。
- USB type-A 插槽。
- 1 个 miniPCIe 插槽。*该设备可能与 R11e-LTE 国际版调制解调器不兼容。*

## miniPCI-e 插槽的使用 {#the-minipci-e-slot-usage}

- 取下顶盖；
- 拧下设备背面的两颗螺丝；
![BaseBox 底部，两颗螺丝以红色标出](/img/e274298dd19ae257.webp)
- 打开以太网端口盖板，并将其从设备底座上抽出；
![BaseBox 以太网端口盖板已从底座抽出，红色箭头](/img/010c63866323c8b6.webp)
- 拧下天线接头；
![BaseBox 天线接头及螺母和垫圈，标有步骤 1 和 2](/img/d01c9eb3d3c98f7f.webp)
- 将 PCB 板从底座盖板中抽出；
![BaseBox PCB 板正在从底座盖板中抽出，红色箭头](/img/fa3c45a2c403db34.webp)
- 安装调制解调器，然后重新组装。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 启动期间按住此按钮，直到 LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开即可开启 CAP 模式。设备随后将查找 CAPsMAN 服务器（共 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（共 15 秒）。
无论使用上述哪种方式，如果在给设备通电之前按下按钮，系统将加载备份 RouterBOOT 加载器。适用于 RouterBOOT 调试和恢复。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 随附部件 {#included-parts}

![BaseBox included parts: 24V 0.8A power adapter, Gigabit PoE injector, DIN mount K-27 and metal ring](/img/dec8180f44424e05.webp)

*DIN 安装支架附带四颗螺丝，用于将其固定到设备背面。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境提供合理保护，防止有害干扰。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备产生、使用并可辐射射频能量，如未按说明书安装和使用，可能对无线电通信造成有害干扰。在居住区使用本设备很可能造成有害干扰，在此情况下，用户需自行承担费用纠正干扰。

FCC 警告：未经合规责任方明确批准的任何更改或修改，均可能导致用户无权操作本设备。
本设备符合 FCC 规则第 15 部分的规定。操作须满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受收到的任何干扰，包括可能导致意外操作的干扰。本设备及其天线不得与任何其他天线或发射器位于同一位置，也不得与其协同工作。

**重要：射频辐射暴露。**
本设备符合 FCC 针对非受控环境规定的射频辐射暴露限值。安装和操作本设备时，辐射器与身体任何部位之间应保持最小距离，详见下表。

| **Model** | **FCC ID** | **RF Exposure minimum safety distance** |
| --- | --- | --- |
| BaseBox 2 | TV7RB912G-2HPND | 142 cm |
| BaseBox 5 | TV7RB912G-5HPNDM | 375 cm |
| BaseBox 6 | TV7RB912G-6HPND | 375 cm |

**天线安装警告：** 安装人员有责任确保在美国（或适用 FCC 规则的地区）使用已授权的天线时，仅使用经本产品认证的天线。安装人员应根据所在国家/地区的法规以及天线类型配置天线的输出功率。对于带连接器的设备，必须由专业人员进行安装，以确保符合健康和安全要求。

## Innovation, Science and Economic Development Canada

本设备符合加拿大工业部免许可 RSS 标准。操作须满足以下两个条件：(1) 本设备不得产生干扰；(2) 本设备必须接受任何干扰，包括可能导致本设备意外操作的干扰。
本设备符合加拿大工业部适用于免许可无线电设备的 CNR。本设备的使用须满足以下两个条件：（1）本设备不得产生干扰，且（2）本设备用户必须接受所受到的任何无线电干扰，即使该干扰可能影响其正常运行。

本 A 类数字设备符合加拿大 ICES-003。

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-3 (A)/NMB-3(A)

在 5150–5250 MHz 频段内工作的设备仅限室内使用，以降低对同信道移动卫星系统产生有害干扰的可能性。

在 5 150 至 5 250 MHz 频段内工作的设备仅限室内使用，以降低对使用相同信道的移动卫星系统产生有害干扰的风险。

**重要：射频辐射暴露。**
本设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间应保持最小距离，请参见下表。
Cet équipement est conforme aux limites d'exposition au rayonnement IC définies pour un environnement non contrôlé. Cet équipement doit être installé et utilisé avec une distance minimale entre le radiateur et toute partie de votre corps, voir le tableau ci-dessous.

| **Model** | **IC** | **RF Exposure minimum safety distance** |
| --- | --- | --- |
| BaseBox 2 | 7442A-912G2HPND | 142 cm |
| BaseBox 5 | 7442A-912G5HPNDM | 378 cm |
| BaseBox 6 | 7442A-912G6HPNDM | 378 cm |

**天线安装警告：** 安装人员有责任确保，在加拿大（或适用 IC 规则的地区）使用经授权的天线时，仅使用已通过该产品认证的天线。安装人员应根据所在国家/地区的规定以及天线类型，配置天线的输出功率级别。带连接器的设备必须由专业人员安装，以确保符合健康与安全要求。

## UKCA marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

| Частотный диапазон | Мощность передатчика |
| --- | --- |
| 2400-2483.5 МГц, 5150-5350 МГц, 5650-5850 МГц, 6425-7100 МГц | ≤100 мВт |

*Доступные частотные каналы могут различаться в зависимости от модели продукта и сертификации.

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу.

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

频率范围（最大输出功率）：2400-2483.5 MHz（30 dBm），5725-5850 MHz（30 dBm）。可用频道可能因型号和产品认证而异。

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

本设备的运行须满足以下两个条件：

- 本设备或装置可能不会造成有害干扰，且。
- 本设备必须接受任何干扰，包括可能导致其非预期操作的干扰。
制造商：MikroTikls SIA, Unijas 2, Riga, LV-1039, Latvia.

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## 乌克兰国家通信与信息化监管委员会{#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

Виробник: MikroTikls SIA, Вулиця Уніяс 2, Рига, Латвія, LV1039.

Робоча частота (Максимальна вихідна потужність): 2400-2483.5 МГц (20 дБм)5150-5250 МГц (23 дБм), 5250-5350 МГц (20 дБм), 5470-5725 МГц (27 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

![Ukrainian conformity mark](/img/7182f05dc1a2f3bc.webp)

## CE Declaration of Conformity

制造商：MikroTikls SIA，Unijas iela 2，Riga，Latvia，LV1039。

Mikrotīkls SIA 特此声明，无线电设备类型 RouterBOARD 符合指令 2014/53/EU 的要求。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products

### 频段使用条款 {#frequency-bands-terms-of-use}

| 频率范围（适用于相应型号） | 使用的信道 | 最大输出功率（EIRP） | 限制 |
| --- | --- | --- | --- |
| 2412-2472 MHz | 1 - 13 | 20 dBm | 在欧盟所有成员国使用不受任何限制 |
| 5150-5250 MHz | 26 - 48 | 23 dBm | 仅限室内使用* |
| 5250-5350 MHz | 52 - 64 | 20 dBm | 仅限室内使用* |
| 5470-5725 MHz | 100 - 140 | 27 dBm | 在欧盟所有成员国使用不受任何限制 |

**客户有责任遵守当地国家法规，包括在合法频率信道内工作、输出功率、线缆要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装！**

本 MikroTik 设备符合 ETSI 法规规定的最大 WLAN 发射功率限值。详情请参阅上文的符合性声明 / Dieses MikroTik-Gerät erfüllt die maximalen WLAN- Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.请在认证实验室中使用我们的设备测试天线，以确保符合欧盟规定。
