---
title: "LDF 2"
slug: /ldf-2
source: https://manual.mikrotik.com/hardware/ldf-2
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T23:23:26.495Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![LDF 2](/img/6c7660fdb10c5220.webp)

## [LDF 2](https://mikrotik.com/product/ldf_2) (RBLDF-2nD)

LDF（Lite dish feed）是一种内置天线的室外无线系统，用于安装在卫星偏馈天线上。

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，请了解电气电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家和地区的法律法规。
- 将接入点安装到任何墙面上的所有安装方式均须获得当地主管部门的认可。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计用于室外杆上安装。开始安装前请仔细阅读安装说明。未使用正确的硬件和配置，或未遵循正确的操作步骤，可能导致人员处于危险境地并损坏系统。
- 仅使用制造商批准且可在本产品原包装中找到的电源和配件。
- 在将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，并自行承担操作风险！
- 如果设备发生故障，请断开其电源。最快的方法是拔下电源插座上的电源插头。
- 客户有责任遵守当地国家的法规，包括在法律允许的频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 组装 {#assembly}

该设备兼容常用于卫星电视的标准偏馈天线。偏馈支架为通用型，直径为 40 mm，LDF 可直接安装在其中。要将以太网线连接到 LDF，请按以下步骤操作：

- 按图示组装所有组件。如果使用成品线缆，请在一侧切开橡胶密封圈，并将其套到线缆上；自压接的线缆应在密封圈套到线缆后再进行压接；
- 将以太网线连接到 LDF 上的以太网接口；
- 顺时针旋转，将固定螺母安装到 LDF 主体上；
- 将橡胶密封圈滑入固定螺母，然后顺时针旋转压紧螺母，密封防水接头。

![Drawing of the LDF 2 cable gland parts: Ethernet connector, housing nut, rubber seal and compression nut](/img/4697c94b5539fc15.webp)

## 安装到天线 {#assembling-on-dish}

请务必按照右图所示，将 LDF 安装到偏馈支架的正确位置。设备向上朝向天线。

![LDF 2 unit on the mounting arm of a dish, facing the dish, with the cable attached](/img/28d101453837d87d.webp)

![LDF 2 mounted on a satellite-style dish](/img/1a2a13170697f321.webp)

 碟形天线将充当反射器，放大信号。组件的最终位置应按照左图所示安装到立杆或墙壁上。

## 安装 {#mounting}

本设备的 IP 防护等级为 IP54。
该设备设计用于室外，请确保所有线缆开口朝下。使用 Cat6 网线连接 PoE injector。安装基础设施（塔架和桅杆）以及路由器本身必须正确接地。

*本设备的安装和配置应由具备资质的人员完成。*
*警告！安装和使用本设备时，设备与人体之间应保持至少 40 cm 的距离。在住宅环境中使用本设备可能产生无线电干扰。*

## 供电 {#powering}

设备接受来自无源 PoE 注入器的 10-28 V ⎓ DC 输入。设备不支持符合 IEEE802.3af 标准的 48 V 电源注入器。包装内附带一个 PoE 注入器。
最大功耗为 7 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将以太网线从设备连接到 PoE 适配器的 PoE+DATA 端口；
- 将以太网线从本地网络 (LAN) 连接到 PoE 适配器；
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 快速入门 {#quickstart}

按照以下简要步骤设置设备：

- 使用以太网线将设备连接到随附的 PoE 供电器的 data+power 端；
- 将 PoE 供电器的 data 端连接到计算机；
- 将电源适配器连接到 PoE 供电器；
- 通过 **WebFig** 或 **WinBox** 工具使用网页浏览器配置设备，地址为 [https://mt.lv/WinBox](https://mt.lv/WinBox)；提供多种配置方式以确保可访问性；
- 打开 http://192.168.88.1 访问 **WebFig**；对于 **WinBox**，请下载该工具，进入 **Neighbors** 选项卡，然后点击 MAC 地址。用户名为“**admin**”，无密码（部分型号请查看贴纸上的用户名和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件更新到最新版本可确保获得最佳性能、稳定性和安全更新；
- 在“Quick Set”菜单中进行以下设置：选择您所在的国家/地区，以应用该国家/地区的法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## 配置 {#configuration}

登录后，建议在 QuickSet 菜单中点击“Check for updates”按钮，将 RouterOS 软件更新到最新版本可确保获得最佳性能和稳定性。对于无线型号，请确保已选择设备将使用的国家/地区，以符合当地法规。
除本文档所述内容外，RouterOS 还提供许多配置选项。建议从这里开始熟悉各项功能：https://mt.lv/help 如果无法建立 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自 Internet 端口的所有访问均被阻止）。
如需恢复，可将设备引导以重新安装，详情请参阅对应章节。

## 扩展槽和端口 {#extension-slots-and-ports}

- 集成 2.4 GHz 无线，支持 802.11b/g/n。
- 1 个以太网端口，支持自动交叉/直通线缆纠正（Auto MDI/X），因此可使用直通线或交叉线连接其他网络设备。

## 按钮和跳线 {#buttons-and-jumpers}

`reset` 按钮有三种功能：

- 在启动期间按住此按钮，直到 LED 开始闪烁，松开按钮即可重置 RouterOS 配置（总计 5 秒）；
- 继续按住 5 秒，LED 常亮，此时松开可开启 CAP 模式。设备将开始寻找 CAPsMAN 服务器（总计 10 秒）；
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 寻找 Netinstall 服务器（总计 15 秒）；
无论使用上述哪种方式，如果在设备通电之前按下按钮，系统将加载备份 RouterBOOT 引导程序。适用于 RouterBOOT 调试和恢复。

## 规格 {#specifications}

有关本产品的更多信息、规格、图片、下载和测试结果，请访问我们的网页：https://mikrotik.com/product/ldf_2

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

| Model | FCC ID |
| --- | --- |
| RBLDF-2nD | TV7LDF2ND |

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境提供合理的有害干扰防护。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

符合 FCC 规则第 15 部分对 B 类数字设备的限制要求。这些限制旨在为住宅环境中的安装提供合理的有害干扰防护。
本设备会产生、使用并可辐射射频能量，若未按照说明进行安装和使用，可能对无线电通信造成有害干扰。然而，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和开启设备来确定），建议用户尝试通过以下措施之一来纠正干扰：

- 调整接收天线的方向或位置。
- 增大设备与接收机之间的距离。
- 将设备连接到与接收机所连电路不同的插座上。
- 咨询经销商或有经验的无线电/电视技术人员以寻求帮助。
FCC 警告：任何未经合规责任方明确批准的更改或修改，都可能导致用户丧失操作本设备的权限。
本设备符合 FCC 规则第 15 部分的规定。操作须满足以下两个条件：（1）本设备不得造成有害干扰；（2）本设备必须接受所收到的任何干扰，包括可能导致意外操作的干扰。
本设备及其天线不得与任何其他天线或发射机共址放置，也不得与其结合运行。
**重要提示：射频辐射暴露。**
天线与职业用户之间必须保持至少 20 cm 的距离。在此配置下，可满足 FCC 针对公众/非受控环境规定的辐射暴露限值。
**天线安装。警告：** 安装人员有责任确保在美国（或适用 FCC 规则的地区）使用经授权的天线时，仅使用已与本产品一同认证的天线。根据 FCC 规则 CFR47 part 15.204，明确禁止使用任何未与本产品一同认证的天线。安装人员应依据所在国家/地区的规定并按天线类型配置天线的输出功率水平。带连接器的设备必须由专业人员安装，以确保符合健康与安全要求。
经批准的天线列表：

- 25 dBi Dish Winegard 型号：DS2076

## Innovation, Science and Economic Development Canada

| Model | IC |
| --- | --- |
| RBLDF-2nD | 7442A-LDF2ND |

本设备符合加拿大工业部的免许可 RSS 标准。使用本设备须满足以下两个条件：（1）本设备不得造成干扰；（2）本设备必须承受任何干扰，包括可能导致设备非预期操作的干扰。
本设备符合加拿大工业部适用于免许可无线电设备的 CNR 标准。使用本设备须满足以下两个条件：（1）本设备不得产生干扰；（2）本设备的用户必须承受设备所受到的任何无线电干扰，即使这种干扰可能影响设备的正常运行。
本设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和使用本设备时，辐射器与身体任何部位之间的最小距离须为 40 cm。

本 B 类数字设备符合加拿大 ICES-003 标准。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

**本无线电发射设备 7442A-LDF2ND 已获加拿大创新、科学和经济发展部批准，可与下列天线类型配合工作，表中列出了最大允许增益。未列入本清单且增益大于所列任一类型最大增益的天线类型，严禁与本设备配合使用。**
已批准的天线清单：

- 25 dBi 碟形天线，Winegard 型号：DS2076
**重要提示：射频辐射暴露。**
本设备符合 IC 针对非受控环境规定的射频暴露限值。安装和操作本设备时，辐射体与身体任何部位之间的最小距离应保持 20 cm。

## UKCA Marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

| Частотный каналы | Мощность передатчика |
| --- | --- |
| 2400-2483.5 МГц | ≤10 Вт |

*Доступные частотные каналы могут различаться в зависимости от модели продукта и сертификации.

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

频率范围（最大输出功率）：2400-2483.5 MHz（30 dBm）。可用频率信道可能因型号和产品认证而异。

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

本设备的运行须满足以下两个条件：

本设备或装置可能不会造成有害干扰，并且。
本设备必须接受任何干扰，包括可能导致其非预期操作的干扰。

制造商：MikroTikls SIA，Brivibas gatve 214i，Riga，LV-1039，Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## 乌克兰国家通信与信息化监管委员会{#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

制造商：MikroTikls SIA，Brivibas gatve 214i，里加，拉脱维亚，LV1039。

Робоча частота (Максимальна вихідна потужність): 2412-2472 МГц (20 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Mikrotīkls SIA 特此声明，无线电设备类型 RBLDF-2nD 符合指令 2014/53/EU。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products

### 频段使用条款 {#frequency-bands-terms-of-use}

| **频率范围（适用型号）** | **使用的信道** | **最大输出功率（EIRP）** | **限制** |
| --- | --- | --- | --- |
| 2412-2472 MHz | 1 - 13 | 20 dBm | 在所有欧盟成员国使用均不受任何限制 |

**客户有责任遵守当地国家/地区的法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装！**

本 MikroTik 设备符合 ETSI 规定中 WLAN 最大发射功率限值。详细信息请参阅上文的《符合性声明》。 / This MikroTik device meets Maximum WLAN transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen WLAN- Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.
