---
title: "RB911-series"
slug: /rb911-series
source: https://manual.mikrotik.com/hardware/rb911-series
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T21:27:17.997Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![RB911-series](/img/7e333f989e2f2ffe.jpg)

:::info[本文涵盖]

- **[911 Lite5](https://mikrotik.com/product/RB911-5Hn)**（RB911-5Hn）
- **[911 Lite5 Dual](https://mikrotik.com/product/RB911-5HnD)**（RB911-5HnD）
- **[911 Lite5 ac](https://mikrotik.com/product/RB911-5HacD)**（RB911-5HacD）
- **[RB911G-2HPnD](https://mikrotik.com/product/RB911G-2HPnD)**
- **[RB911G-5HPnD](https://mikrotik.com/product/RB911G-5HPnD)**
- **[RB911G-5HPacD](https://mikrotik.com/product/RB911G-5HPacD)**
:::

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，请了解与电路相关的危险，并熟悉预防事故的标准做法。
- 本产品的最终处置应按照所有国家法律法规进行。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品可安装在室外的杆上。未使用正确的硬件和配置或未遵循正确的操作步骤，可能对人员造成危险并损坏系统。
- 仅使用制造商批准且可在本产品原包装中找到的电源和附件。
- 在将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 如果设备发生故障，请断开其电源。最快的方法是从电源插座中拔出电源插头。
- 客户有责任遵守当地国家的法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择 (DFS) 要求。所有 MikroTik 无线电设备必须由专业人员安装。
- 本产品为 A 类设备。在家庭环境中，本产品可能造成无线电干扰，此时用户可能需要采取适当的措施。

## 首次使用 {#first-use}

- （可选）将设备安装在外壳中。
- 将以太网线缆连接到以太网端口。
- 插入电源线以开启设备。
- 在 PC、手机或其他设备上打开网络连接，搜索 MikroTik 无线网络并连接到该网络。
- 使用网页浏览器或移动应用通过无线网络配置设备。或者，使用 WinBox 配置工具，网址为 https://mt.lv/winbox。
- 连接到无线网络后，在网页浏览器中打开 http://192.168.88.1 开始配置。用户名为 `admin`，默认没有密码（或者，对于某些型号，请查看贴纸上的用户名和无线密码）。
- 建议点击“检查更新”按钮，并将 RouterOS 软件更新到最新版本，以确保最佳性能和稳定性。
- 选择所在国家/地区，以应用国家/地区法规设置，并在加载的屏幕上设置密码。

## 组装 {#assembly}

911 系列路由器面向专业用途。每台设备均采用 ESD 防护包装。处理电气设备时，请遵守以下安全注意事项：

- 拆包及操作电气部件时，请使用腕部接地带，以避免静电放电（ESD）损坏；
- 拆包后，请将路由器放置在防静电垫上；
- 安装设备时，请确保没有会损坏或接触 PCB 板的物体。
可使用设备两侧 PCB 板上出厂提供的四个孔，将设备安装到所需位置。

本设备的 IPX 等级为 IPX0。用于户外安装时，请确保设备具有防水保护。建议使用 Cat6 屏蔽线缆。
安装基础设施（塔架和桅杆）以及路由器本身必须正确接地。

## 供电 {#powering}

设备支持以下供电方式：

- 通过以太网端口采用 Passive 10-30 V DC ⎓ PoE 供电。电压越高，越能补偿长电缆上的功率损耗。建议至少使用 18 V。
- 通过电源插孔直接输入 10-30 V DC。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 PoE+DATA 端口。
- 将本地网络 (LAN) 的以太网线连接到 PoE 适配器。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 启动过程 {#booting-process}

RouterOS 是所有 RouterBOARD 路由器的操作系统。请参阅文档：https://mt.lv/help 除以太网端口上的 IP 地址外，此设备未进行预配置。需要根据上方链接的文档手册进行其他配置。
初始连接必须使用以太网线缆，并通过 MikroTik WinBox 工具完成。应使用 WinBox 连接到默认 IP 地址 192.168.88.1，用户名为 admin，密码为空。
如需从网络启动设备（例如使用 MikroTik Netinstall），请在启动设备时按住设备的复位按钮，直到 LED 灯熄灭，设备将开始查找 Netinstall 服务器。
如果 IP 连接不可用，也可以使用 WinBox 工具连接到设备的 MAC 地址。更多信息请参阅文档。

## 扩展槽和端口 {#extension-slots-and-ports}

- RB911-5HnD – 5 GHz，802.11a/n，功耗 7 W。
- RB911-5Hn – 5 GHz，802.11a/n，功耗 5 W。
- RB911G-5HPacD – 5 GHz，802.11a/n/ac，功耗 12 W，千兆以太网。
- RB911G-2HPnD – 2.4 GHz，802.11b/g/n，功耗 10 W，千兆以太网。
- RB911-5HacD – 5 GHz，802.11a/n/ac，功耗 7 W。
- RB911G-5HPnD – 5 GHz，802.11a/n，功耗 11 W，千兆以太网。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 在启动期间按住此按钮，直到 LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开以开启 CAP 模式（共 10 秒）。
- 继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（共 15 秒）。
无论采用上述哪种选项，如果在设备通电之前按下按钮，系统将加载备份 RouterBOOT 引导程序。可用于 RouterBOOT 调试和恢复。

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

- 扫描二维码并选择所需操作系统。
- 安装并打开应用程序。
- 默认情况下，IP 地址和用户名已预先填入。
- 点击 Connect，通过无线网络建立与设备的连接。
- 选择 Quick setup，应用程序将通过几个简单步骤引导你完成所有基本配置设置。
- 可使用高级菜单全面配置所有必要设置。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

FCC ID: TV7RB911-5HNDM

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境提供合理保护，防止有害干扰。

本设备会产生、使用并可能辐射射频能量，如果未按照使用说明书安装和使用，可能对无线电通信造成有害干扰。在居民区使用本设备很可能造成有害干扰，此时用户须自行承担费用来纠正该干扰。

FCC 警告：任何未经合规责任方明确批准的更改或修改，均可能导致用户无权操作本设备。
本设备符合 FCC 规则第 15 部分。操作须满足以下两个条件：（1）本设备不得造成有害干扰；（2）本设备必须接受接收到的任何干扰，包括可能导致非预期操作的干扰。本设备及其天线不得与任何其他天线或发射器共址，也不得与任何其他天线或发射器联合运行。
重要：射频辐射暴露。天线与用户之间必须保持至少 20 cm 的距离。在此配置下，可满足 FCC 针对公众/非受控环境规定的辐射暴露限值。
天线安装。警告：安装人员有责任确保在美国（或适用 FCC 规则的地区）使用经授权的天线时，仅使用已随该产品认证的天线。根据 FCC 规则 CFR47 part 15.204 的规定，严禁使用任何未随该产品认证的天线。安装人员应根据国家或地区法规以及天线类型配置天线的输出功率级别。带连接器的设备必须由专业人员安装，以确保符合健康与安全要求。

## Innovation, Science and Economic Development Canada

IC:7442A-9115HND
本设备符合加拿大工业部免许可 RSS 标准。操作须满足以下两个条件：（1）本设备不得造成干扰；（2）本设备必须接受任何干扰，包括可能导致设备非预期操作的干扰。
本设备符合加拿大工业部适用于免许可无线电设备的 CNR 标准。其操作须满足以下两个条件：（1）设备不得产生干扰；（2）设备用户必须接受任何受到的无线电干扰，即使该干扰可能影响设备的正常运行。

本 A 类数字设备符合加拿大 ICES-003。

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

在 5150–5250 MHz 频段内工作的设备仅限室内使用，以降低对同信道移动卫星系统产生有害干扰的可能性。

在 5 150 至 5 250 MHz 频段内工作的设备仅限室内使用，以降低对使用相同信道的移动卫星系统产生有害干扰的风险。

## UKCA marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

| Частотный диапазон | Мощность передатчика |
| --- | --- |
| 2400-2483.5 МГц, , 5150-5350 МГц, 5650-5850 МГц | ≤100 мВт |

*Доступные частотные каналы могут различаться в зависимости от модели продукта и сертификации.

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

频率范围（最大输出功率）：2400-2483.5 MHz（30 dBm），)，5725-5850 MHz（30 dBm）。可用信道可能因型号和产品认证而异。

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

本设备的运行须满足以下两个条件：

- 该设备可能不会产生有害干扰，并且
- 该设备必须接受任何干扰，包括可能导致其非预期运行的干扰。
制造商：MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## 乌克兰国家通信与信息化监管委员会{#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

制造商：MikroTikls SIA，Brivibas gatve 214i，里加，拉脱维亚，LV1039。

Робоча частота (Максимальна вихідна потужність): 2400-2483.5 МГц (20 дБм), 5150-5250 МГц (23 дБм), 5250-5350 МГц (20 дБм), 5470-5725 МГц (27 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Mikrotīkls SIA 特此声明，无线电设备类型 RouterBOARD 符合指令 2014/53/EU 的要求。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products

### 频段使用条款 {#frequency-bands-terms-of-use}

| 频率范围（适用于相应型号） | 使用的信道 | 最大输出功率（EIRP） | 限制 |
| --- | --- | --- | --- |
| 2412-2472 MHz | 1 - 13 | 20 dBm | 在欧盟所有成员国使用不受任何限制 |
| 5150-5250 MHz | 26 - 48 | 23 dBm | 仅限室内使用* |
| 5250-5350 MHz | 52 - 64 | 20 dBm | 仅限室内使用* |
| 5470-5725 MHz | 100 - 140 | 27 dBm | 在欧盟所有成员国使用不受任何限制 |

**客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装！**

本 MikroTik 设备符合 ETSI 规定中 WLAN 最大发射功率限值。详细信息请参阅上文的《符合性声明》。 / This MikroTik device meets Maximum WLAN transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen WLAN- Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.

![Read the instructions pictogram](/img/0561b3ba8c95a35c.webp)

本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。

**BG. Инструкци**
