---
title: "LHG XL 52 ac"
slug: /lhg-xl-52-ac
source: https://manual.mikrotik.com/hardware/lhg-xl-52-ac
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-20T00:21:49.328Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![LHG XL 52 ac](/img/d0a3ba8554b1fc5b.webp)

## [LHG XL 52 ac](https://mikrotik.com/product/lhg_xl_52_ac) (RBLHGG-5HPacD2HPnD-XL)

功能极为强大的双频骨干/CPE 设备，可实现无中断的远距离连接。完整规格和产品手册请参阅 [LHG XL 52 ac 产品页面](https://mikrotik.com/product/lhg_xl_52_ac)。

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

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

按照以下简要步骤设置设备：

- 组装设备（参见[组装](./hardware/lhg-xl-52-ac/#assembling)）。
- 打开以太网接口盖板。
- 将设备连接到 PoE（参见[连接到 PoE 适配器](./hardware/lhg-xl-52-ac/#connecting-to-a-poe-adapter)）。
- 安装设备（参见[安装](./hardware/lhg-xl-52-ac/#mounting)）。
- 在 PC、手机或其他设备上打开网络连接，搜索 MikroTik 无线网络并连接。
- 可通过 Web 浏览器或移动应用经无线网络进行配置（参见[配置](./hardware/lhg-xl-52-ac/#configuration)）。或者，可使用 **WinBox** 配置工具 https://mt.lv/winbox。
- 连接到无线网络后，在 Web 浏览器中打开 http://192.168.88.1 开始配置，用户名：**admin**，默认无密码（某些型号请查看贴纸上的用户名和无线密码）。
- 使用移动应用时，选择 Quick setup，它将在六个简单步骤中引导完成所有必要配置。
- 建议点击“Check for updates”按钮，将 RouterOS 软件更新到最新版本，以确保最佳性能和稳定性。
- 选择所在国家/地区，以应用国家法规设置，并在加载的屏幕上设置密码。

## 供电 {#powering}

设备通过以太网端口接受供电：

- PoE 802.3af/at 12-57 V DC ⎓。
最大负载下的功耗可达 18 W。不带附加设备时为 16 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 PoE+DATA 端口。
- 将本地网络 (LAN) 的以太网线连接到 PoE 适配器。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

- 扫描二维码并选择所需操作系统。
- 安装并打开应用程序。
- 默认情况下，IP 地址和用户名已预先填入。
- 点击 Connect，通过无线网络建立与设备的连接。
- 选择 Quick setup，应用程序将通过几个简单步骤引导你完成所有基本配置设置。
- 可使用高级菜单全面配置所有必要设置。

## Assembling

设备需要由四个部件组装而成：LHG 天线盘、两条支腿和主体。

- 将两条支腿安装到主体上，两条支腿不同，分别标有 L 和 R。
- 将组装件安装到天线盘上。
- 使用 PH2 螺丝刀，用随附的螺丝固定。

![LHG XL 52 ac mounting assembly in three numbered steps](/img/bce1ac9b11d00ada.webp)

## 安装 {#mounting}

LHG XL ac 设计用于户外，可安装在立柱或桅杆上。包装中包含可调节的安装组件。

安装时，请确保线缆引出方向朝下。本设备的防护等级为 IP54。建议使用 Cat6 屏蔽线缆。
警告！安装和操作本设备时，设备与身体之间应保持至少 20 cm 的距离。在住宅环境中操作本设备可能造成无线电干扰。本设备的安装和配置应由具备资质的人员完成。

The Mounting assembly is provided with the package.

![LHG XL 52 ac mounting bracket on a pole in three numbered steps](/img/6099d00a8f5d161e.webp)

- 使用四颗螺钉将安装组件固定到天线盘背面。
- 使用 U 形卡箍将设备固定到立柱上，按图示顺序放置垫圈和螺母。
- 根据信号情况调整设备方向，然后拧紧螺母。
- 设备摆放时应始终使 UP 箭头朝上。
![LHG XL 52 ac 在立柱上的摆放方向：正确（OK）为 UP 箭头朝上，错误（NOT OK）为方向旋转](/img/646de475ba3c9d96.webp)

## 接地 {#grounding}

安装基础设施（塔和桅杆）以及路由器本身都必须正确接地。
设备在以太网门后配有接地线连接接头。将接地线连接到接地接头，然后将接地线另一端连接到已接地的桅杆。
将所有松散的以太网线和天线线缆固定在距设备约 30 cm 的立杆或桅杆上，以免线缆重量拉扯端口和连接器。

## 正面状态 LED 行为 {#front-status-led-behavior}

RouterOS 允许用户按需配置每个 LED 的活动状态。可以将 LED 配置为显示无线信号强度、在接口有流量活动时闪烁 LED 等众多选项。详情请参阅 [LEDs](./docs/hardware/leds/) 手册页面。
此设备的默认出厂配置：

![LHG XL 52 ac front status LED panel with signal bars, SFP, ETH, user and power LEDs](/img/64256ab08972f54c.webp)

- 绿色 LED：信号强度第四级。
- 绿色 LED：信号强度第三级。
- 绿色 LED：信号强度第二级。
- 绿色 LED：信号强度第一级。
- 绿色常亮 – SFP 端口活动。
- 绿色常亮 – 以太网端口活动。
- 绿色常亮 – 用户自定义 LED。
- 蓝色常亮 – 设备已通电。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 配置 {#configuration}

设备配置为无线客户端，需要选择要连接的 AP 并设置密码。
建议在 QuickSet 菜单中点击“Check for updates”按钮，将 RouterOS 软件更新至最新版本可确保最佳的性能和稳定性。请确保已选择设备使用所在的国家/地区，以符合当地法规。
除本文档所述内容外，RouterOS 还包含许多配置选项。建议从这里开始熟悉各项功能：https://mt.lv/help 如果无法建立 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自 Internet 端口的所有访问均被阻止）。
出于恢复目的，可以将设备引导以重新安装，详情请参阅 [Reset button](./hardware/lhg-xl-52-ac/#reset-button) 一节。

## 扩展槽和端口 {#extension-slots-and-ports}

- 千兆以太网端口，支持自动交叉/直通线序纠正（Auto MDI/X）。连接其他网络设备时，直通线或交叉线均可使用。
- SFP 端口。
- 集成无线模块，工作于 2.4 GHz，支持 802.11b/g/n 协议。
- 集成无线模块，工作于 5 GHz，支持 802.11a/n/ac 协议。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 在启动过程中按住该按钮，直到 LED 开始闪烁，然后松开按钮以重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开即可开启 CAP 模式。设备将开始查找 CAPsMAN 服务器（共 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RBLHGG-5HPacD2HPnD-XL 查找 Netinstall 服务器（共 15 秒）。
无论采用上述哪种方式，只要在设备通电前按下该按钮，系统就会加载备份 RouterBOOT 引导程序。这适用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装包含随设备附带的以下配件：

- EU 开关电源 24 V ⎓ 1.2 A 28.8 W 86.8 % VI 220 cm RA DC 插头 mod Hor 短插头。
- 千兆 PoE 注入器。
- LHG 外壳
- LHG 支腿 L、R。
- LHG XL 550mm 碟形天线
- 安装组件
- LHG 2 紧固套件。
- LHG 60 紧固套件。
请参阅 [MikroTik SFP 模块兼容性表](./docs/wired-connections/mikrotik-wired-interface-compatibility/)。

## 规格 {#specifications}

有关本产品的更多信息、规格、图片、下载和测试结果，请访问我们的网页：https://mikrotik.com/product/lhg_xl_52_ac

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

| Model | FCC ID |
| --- | --- |
| RBLHGG-5HPacD2HPnD-XL | TV7LHG5HPACD2HPD |

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备会产生、使用并可能辐射射频能量，如果未按说明安装和使用，可能会对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和开启设备来判断），建议用户尝试采取以下措施之一来纠正干扰：

- 重新调整接收天线的方向或位置。
- 增大设备与接收器之间的距离。
- 将设备连接到与接收器所在电路不同的插座上。
- 咨询经销商或有经验的无线电/电视技术人员以获取帮助。
FCC 警告：任何未经合规责任方明确批准的更改或修改，都可能导致用户失去操作该设备的权利。
本设备符合 FCC 规则第 15 部分的规定。其操作须满足以下两个条件：(1) 本设备不会造成有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致意外操作的干扰。本设备及其天线不得与任何其他天线或发射器共址放置或联合运行。
使用 CBRS 频段时，最终主机设备的 CBSD 类别取决于所使用的功率设置和天线增益。
**重要提示：射频辐射暴露。**
本设备符合 FCC 针对非受控环境规定的射频辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间的最小距离应保持为 20 cm。

## Innovation, Science and Economic Development Canada

| Model | IC |
| --- | --- |
| RBLHGG-5HPacD2HPnD-XL | 7442A-LHG5ACD2HPD |

本设备符合 Industry Canada 免许可 RSS 标准。操作须满足以下两个条件：（1）本设备不得造成干扰；（2）本设备必须接受任何干扰，包括可能导致本设备非预期操作的干扰。
本设备符合加拿大工业部适用于免许可无线电设备的 CNR。本设备的使用须满足以下两个条件：（1）本设备不得产生干扰，且（2）本设备用户必须接受所受到的任何无线电干扰，即使该干扰可能影响其正常运行。

在 5150–5250 MHz 频段内工作的设备仅限室内使用，以降低对同信道移动卫星系统产生有害干扰的可能性。

在 5 150 至 5 250 MHz 频段内工作的设备仅限室内使用，以降低对使用相同信道的移动卫星系统产生有害干扰的风险。

本 B 类数字设备符合加拿大 ICES-003 标准。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

**重要提示：射频辐射暴露。**
本设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和使用本设备时，辐射体与身体任何部位之间应保持至少 20 cm 的距离。
本设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和使用本设备时，辐射体与身体任何部位之间应保持至少 20 cm 的距离。

## UKCA marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

| Частотный каналы | Мощность передатчика |
| --- | --- |
| 2400-2483.5 МГц, 5150-5350 МГц, 5650-5850 МГц | ≤10 Вт |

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

- 该设备可能不会产生有害干扰，并且
- 该设备必须接受任何干扰，包括可能导致其非预期运行的干扰。
制造商：MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## 乌克兰国家通信与信息化监管委员会{#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

制造商：MikroTikls SIA，Brivibas gatve 214i，里加，拉脱维亚，LV1039。

Робоча частота (Максимальна вихідна потужність): 2400-2483.5 МГц (30 дБм), 5150-5250 МГц (23 дБм), 5250-5350 МГц (20 дБм), 5470-5725 МГц (27 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Mikrotīkls SIA 特此声明，无线电设备型号 RBLHGG-5HPacD2HPnD-XL 符合指令 2014/53/EU。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products

### 频段使用条款 {#frequency-bands-terms-of-use}

| 频率范围（适用于相应型号） | 使用的信道 | 最大输出功率（EIRP） | 限制 |
| --- | --- | --- | --- |
| 2412-2472 MHz | 1 - 13 | 20 dBm | 在欧盟所有成员国使用不受任何限制 |
| 5150-5250 MHz | 26 - 48 | 23 dBm | 仅限室内使用* |
| 5250-5350 MHz | 52 - 64 | 20 dBm | 仅限室内使用* |
| 5470-5725 MHz | 100 - 140 | 27 dBm | 在欧盟所有成员国使用不受任何限制 |

**客户有责任遵守当地国家法规，包括在法律允许的频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装！**

本 MikroTik 设备符合 ETSI 规定中 WLAN 最大发射功率限值。详细信息请参阅上文的《符合性声明》。 / This MikroTik device meets Maximum WLAN transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen WLAN- Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.

***BG. Инструк***
