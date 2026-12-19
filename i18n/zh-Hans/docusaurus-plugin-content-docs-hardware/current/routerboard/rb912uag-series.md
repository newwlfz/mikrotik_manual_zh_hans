---
title: "RB912UAG-series"
slug: /rb912uag-series
source: https://manual.mikrotik.com/hardware/rb912uag-series
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T21:27:17.997Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![RB912UAG-series](/img/0a33cf47745dd39e.jpg)

:::info[本文涵盖]

- **[RB912UAG-5HPnD](https://mikrotik.com/product/RB912UAG-5HPnD)**
- **[RB912UAG-2HPnD](https://mikrotik.com/product/RB912UAG-2HPnD)**
:::

## 安全警告 {#safety-warnings}

- 在处理任何设备之前，请了解电路相关危险，并熟悉预防事故的标准操作规范。
- 将系统连接到电源之前，请阅读安装说明。
- 本设备须由经过培训的合格人员按照本安装说明进行安装。安装人员负责就安装结构的完整性取得当地主管部门或检验部门要求的任何当地或国家安全检查。
- 将接入点安装到任何墙面上的所有安装方法均须获得当地主管部门认可。
- 设备的安装必须符合当地和国家电气规范。
- 开始安装之前，请仔细阅读安装说明。
- 未使用正确的硬件和配置或未遵循正确的步骤，可能导致人员面临危险并损坏系统。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，风险自负。
- 本设备为 A 类设备。在家庭环境中，本产品可能造成无线电干扰，此时用户可能需要采取适当措施。

## 安装 {#mounting}

912UAG 系列路由器适用于专业用途。每台设备均采用 ESD 防护包装。处理电气设备时，请遵守以下安全注意事项：

- 拆包和处理电子元件时，请使用腕部接地带，以免发生静电放电（ESD）损坏。
- 拆包后，请将路由器放置在防静电垫上。
- 安装设备时，请确保没有可能损坏或接触 PCB 板的物体。
- 请注意，ETH、USB 端口和 DC 插孔伸出 PCB 板边缘。
该设备可使用出厂时 PCB 板上位于设备两侧的四个孔，安装在所需位置。

警告！本设备安装和运行时，与人体之间的最小距离应为 380 cm。在住宅环境中运行本设备可能造成无线电干扰。

## 连接 {#connecting}

1. 选择供电方案。有关可能的供电方式，请参阅[供电](./hardware/rb912uag-series/#powering)章节。
2. 如有需要，将配件连接到 miniPCIe 插槽，将天线线缆连接到 miniPCIe 卡，并插入 SIM 卡。
3. 将以太网线缆连接到千兆以太网端口。
4. 如果不使用 PoE，请连接直接输入电源插孔以启动设备。
5. 设备将启动，短促提示音后无线网络将可供连接。
6. 在 PC、手机或其他设备上打开网络连接，搜索 MikroTik 无线网络并连接到该网络。
7. 连接到无线网络后，在网页浏览器中打开 http://192.168.88.1 开始配置。由于默认没有密码，您将自动登录（或者，对于某些型号，请查看贴纸上的用户名和无线密码）。
8. 建议单击“Check for updates”按钮并将 RouterOS 软件更新到最新版本，以确保最佳性能和稳定性。
9. 选择您所在的国家/地区以应用国家/地区法规设置，并在加载的界面中设置密码。

## 供电 {#powering}

设备可通过以下方式接受供电：

- 通过以太网端口接受无源 10-30 V PoE 供电。长线缆上的功率损耗需要更高电压来补偿。建议至少 18 V。
- 通过电源插孔直接输入 10-30 V。
最大功耗为 14 W。

## 配置 {#configuration}

RouterOS 除了本文档所述内容外，还提供许多配置选项。建议从这里开始熟悉各种可能性：https://mt.lv/help。如果无法使用 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，所有来自 Internet 端口的访问均被阻止）。
为便于恢复，可从网络启动设备，请参阅 [Reset 按钮](./hardware/rb912uag-series/#reset-button)。

## 扩展槽和端口 {#extension-slots-and-ports}

- 一个千兆以太网端口（支持自动 MDI/X，因此可使用直通线或交叉线连接其他网络设备）。该以太网端口支持由无源 PoE 供电器提供 10-30 V DC 供电。
- 一个 miniPCIe 插槽。本设备可能与 R11e-LTE 国际版调制解调器不兼容。
- USB A 型插槽。
- SIM 卡插槽。
- 5 GHz，802.11a/n，适用于 RB912UAG-5HPnD。
- 2.4 GHz，802.11b/g/n，适用于 RB912UAG-2HPnD。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 在启动期间按住此按钮，直到 LED 开始闪烁，松开按钮以重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开以开启 CAP 模式。设备将开始查找 CAPsMAN 服务器（共 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（共 15 秒）。
无论采用上述哪种方式，如果在设备通电前按住按钮，系统将加载备份 RouterBOOT loader。适用于 RouterBOOT 调试和恢复。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

| Model | FCC ID |
| --- | --- |
| RB912UAG-5HPnD | TV7RB912G-5HPNDM |
| RB912UAG-2HPnD | TV7RB912G-2HPND |

本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境提供合理保护，防止有害干扰。

本设备会产生、使用并可能辐射射频能量，如果未按照使用说明书安装和使用，可能对无线电通信造成有害干扰。在居民区使用本设备很可能造成有害干扰，此时用户须自行承担费用来纠正该干扰。

**FCC 警告：** 任何未经合规责任方明确批准的变更或修改，均可能导致用户无权操作本设备。
本设备符合 FCC 规则 Part 15 的规定。操作须满足以下两个条件：（1）本设备不得造成有害干扰；（2）本设备必须接受任何接收到的干扰，包括可能导致非预期操作的干扰。本设备及其天线不得与其他任何天线或发射器共址或联合运行。

**重要：射频辐射暴露。**
本设备符合 FCC 针对非受控环境规定的射频辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间应保持至少 167 cm 的距离。

## Innovation, Science and Economic Development Canada

IC:7442A-912G2HPND, 7442A-912G5HPNDM
本设备符合加拿大工业部免许可 RSS 标准。操作须满足以下两个条件：（1）本设备不得造成干扰；（2）本设备必须承受任何干扰，包括可能导致设备非预期操作的干扰。
本设备符合加拿大工业部适用于免许可无线电设备的 CNR 标准。允许在以下两个条件下运行：（1）设备不得产生干扰；（2）用户必须接受所受到的任何无线电干扰，即使该干扰可能影响其正常运行。

本 A 类数字设备符合加拿大 ICES-003。

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

在 5150–5250 MHz 频段内工作的设备仅限室内使用，以降低对同信道移动卫星系统产生有害干扰的可能性。

在 5 150 至 5 250 MHz 频段内工作的设备仅限室内使用，以降低对使用相同信道的移动卫星系统产生有害干扰的风险。

**重要：射频辐射暴露。**
本设备符合 IC 针对非受控环境规定的辐射暴露限值。本设备安装和操作时，辐射器与身体任何部位之间应保持至少 168 cm 的距离。
本设备符合 IC 针对非受控环境规定的辐射暴露限值。本设备安装和使用时，辐射器与身体任何部位之间应保持至少 168 cm 的距离。

## UKCA Marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

| Частотный каналы | Мощность передатчика |
| --- | --- |
| 2400-2483.5 МГц, 5650-5850 МГц | ≤10 Вт |

*Доступные частотные каналы могут различаться в зависимости от модели продукта и сертификации.

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

频率范围（最大输出功率）：2400-2483.5 MHz（30 dBm），5725-5850 MHz（30 dBm）。可用频道可能因型号和产品认证而异。

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

本设备的运行须满足以下两个条件：

本设备或装置可能不会造成有害干扰，并且。
本设备必须接受任何干扰，包括可能导致其非预期操作的干扰。

制造商：MikroTikls SIA，Brivibas gatve 214i，Riga，LV-1039，Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## 乌克兰国家通信与信息化监管委员会{#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

制造商：MikroTikls SIA，Brivibas gatve 214i，里加，拉脱维亚，LV1039。

Робоча частота (Максимальна вихідна потужність): 2400-2483.5 МГц (20 дБм), 5470-5725 МГц (27 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Mikrotīkls SIA 特此声明，无线电设备类型 RouterBOARD 符合指令 2014/53/EU 的要求。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products

**射频辐射暴露：** 本 MikroTik 设备符合欧盟针对非受控环境规定的辐射暴露限值。安装和操作本 MikroTik 设备时，其与人体（职业用户或公众）的距离不得小于 20 厘米。本设备符合欧盟针对非受控环境规定的辐射暴露限值。除非本文件第 1 页另有明确说明，否则安装和操作本设备时，辐射体与人体之间应保持至少 20 cm 的最小距离。在 RouterOS 中必须指定所在国家或地区，以确保遵守当地无线法规。

### 频段使用条款 {#frequency-bands-terms-of-use}

| 频率范围（适用型号） | 使用的信道 | 最大输出功率（EIRP） | 限制 |
| --- | --- | --- | --- |
| 2412-2472 MHz | 1 - 13 | 20 dBm | 在所有欧盟成员国使用均不受限制 |
| 5470-5725 MHz | 100 - 140 | 27 dBm | 在所有欧盟成员国使用均不受限制 |

**客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装！**

本 MikroTik 设备符合 ETSI 法规规定的最大 WLAN 发射功率限值。有关详细信息，请参阅上方的符合性声明。 This MikroTik device meets Maximum WLAN transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen WLAN Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.
