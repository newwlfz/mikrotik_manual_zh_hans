---
title: "MQS"
slug: /mqs
source: https://manual.mikrotik.com/hardware/mqs
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T17:59:39.669Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

本指南可下载为 <a href="/assets/files/mqs-730ca0e01348be39d48a1c6ba055c4f0.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![MQS](/img/bd620b29224a6a8f.webp)

## [MQS](https://mikrotik.com/product/mqs)

MQS（Mobile Quick Setup）是一款微型无线设备，旨在简化现场 MikroTik 设备配置。它通过 Wi-Fi 连接智能手机，并作为带 PoE-out 的 Wi-Fi 转以太网网桥工作，因此无需笔记本电脑即可管理 MikroTik 和其他设备，包括仅支持以太网的设备。完整规格和产品手册请参阅 [MQS 产品页面](https://mikrotik.com/product/mqs)。

:::info
MQS 已停产。本页面保留供已在使用该设备的用户参考。
:::

## 安全警告 {#safety-warnings}

- 在处理任何设备之前，应了解电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家法律和法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本设备用于安装在机架中。开始安装前请仔细阅读安装说明。未使用正确的硬件或未遵循正确的步骤，可能导致人员面临危险并损坏系统。
- 本产品用于室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商批准且可在本产品原始包装中找到的电源和附件。
- 在将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 设备发生故障时，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

- 使用 USB 为设备供电，例如从笔记本电脑或移动电源供电；
- 从笔记本电脑或智能手机连接到 MQS 无线网络，其名称以“**RBMQS**”开头；
- MQS 默认在无线接口上启用 DHCP Server；
- 管理接口的 IP 地址为 192.168.88.3，以避免与其他 MikroTik 设备冲突；
- 在网页浏览器中打开 `https://192.168.88.3` 开始配置。用户名为“**admin**”，默认没有密码（或者，对于某些型号，请查看标签上的用户和无线密码）；
- MQS 不运行 RouterOS，因此其配置选项有限。

## LED indicators

- PoE LED 指示 PoE 处于活动状态；
- 一个 LED 指示以太网端口有活动连接；
- 一个 LED 指示接入点模式；
- 一个 LED 指示站模式；
- 用户 LED 指示设备处于出厂固件状态。更新后该 LED 不再亮起。要将设备恢复为出厂固件，请在启动期间按住复位按钮，此时该 LED 会再次亮起；
- 电源 LED 指示设备正在接收电源。

## 安装 {#mounting}

如有需要，可使用扎带穿过设备背部的开口进行固定，也可使用随附的绑带或壁挂支架进行安装。该设备的 IP 防护等级为 IPX0。为符合健康法规要求，安装和使用该设备时应与身体保持至少 20 cm 的距离。

## 供电 {#powering}

- MicroUSB 端口接受 5 V 电源；
- Ethernet 端口接受无源 PoE 供电 5–30 V DC。需补偿线缆上的损耗，因此建议使用高于 12 V 的电压；
- 当 MQS 通过 5 V MicroUSB 输入供电时，PoE-out 提供 12 V，最大电流 400 mA。

最大负载下的功耗可达 7 W，未连接外设时为 1 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 **PoE + DATA** 端口；
- 将本地网络（LAN）的以太网线连接到 PoE 适配器；
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 配置 {#configuration}

MQS 本身只能在其 Web 界面中配置。可以使用 WinBox 和 MikroTik 移动应用通过 MQS 配置其他设备。RouterOS 文档位于 https://mt.lv/help。

## 扩展槽和端口 {#extension-slots-and-ports}

- 内置 2.4 GHz 无线接入点模块，支持 AP、station、网桥和点对点模式，配有内置 PCB 天线；
- 1 个 10/100 以太网端口，支持自动交叉/直通线缆纠正（Auto MDI/X）。连接其他网络设备时，直通线或交叉线均可使用。该以太网端口接受 5-30 V DC 供电，并支持 PoE-out；
- 1 个 micro-USB 2.0 端口，仅用于供电。

## Reset 按钮 {#reset-button}

在启动期间按住此按钮，可将软件和固件重置为出厂设置。

## 模式按钮 {#mode-button}

默认情况下，MQS 以接入点模式启动。如果在启动期间按住此按钮，MQS 会以 station 模式启动。可在 quick-set 菜单中调整这些模式。

## 配件 {#accessories}

包装中包含以下配件：

- USB-A 公头直头转 micro-USB 公头扁平线缆，L=100 mm，无数据引脚；
- 魔术贴扎带 16 × 300 mm，带橡胶背衬；
- 塑料扎带 4.8 mm（宽），157 mm（长），尼龙，黑色；
- K-33 固定套件；
- MQS 安装支架。

## 规格 {#specifications}

| Parameter | Value |
| --- | --- |
| **Product code** | RBMQS |
| **Frequency** | 2.4 GHz 802.11b/g/n |
| **Wi-Fi generation** | Wi-Fi 4 |
| **Wireless modes** | AP, station, bridge, point-to-point |
| **10/100 Ethernet ports** | 1, with PoE-out |
| **Number of DC inputs** | 2 (PoE-in, MicroUSB) |
| **MicroUSB input voltage** | 5 V |
| **PoE-in input voltage** | Passive PoE, 5-30 V |
| **PoE-out** | Passive PoE, 12 V 400 mA when the 5 V USB input is used |
| **Max power consumption** | 7 W |
| **Max power consumption without attachments** | 1 W |
| **Operating temperature** | -20 °C to +70 °C |
| **IP rating** | IPX0 |

有关本产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/mqs

## 升级 {#upgrading}

为使设备保持最新状态，请在 MQS 产品的 Support & Download 部分查看最新软件版本：

- 访问 https://mikrotik.com/product/mqs#fndtn-downloads；
- 下载“MQS current release”固件；
- 使用网页浏览器连接到 MQS；
- 选择“**Upgrade**”选项卡；
- 选择“**Choose File**”，并浏览至已下载的文件；
- 选择“**Upgrade**”，等待设置完成。

## 操作系统支持 {#operating-system-support}

MQS 不运行 RouterOS。其配置功能仅限于自带的 Web 界面。不支持其他操作系统。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

| Model | FCCID |
| --- | --- |
| RBMQS | TV7MQS |

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限制。这些限制旨在为住宅安装提供合理的有害干扰防护。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备会产生、使用并可能辐射射频能量，如果未按照说明安装和使用，可能会对无线电通信造成有害干扰。但是，不能保证在特定安装中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭并重新打开设备来确定），则建议用户尝试采取以下措施之一来纠正干扰：

- 重新调整接收天线的方向或位置。
- 增大设备与接收器之间的间隔。
- 将设备连接到与接收器所连接电路不同的插座上。
- 向经销商或经验丰富的无线电／电视技术人员寻求帮助。

**FCC 警告：** 任何未经合规责任方明确批准的变更或修改，均可能导致用户无权操作本设备。
本设备符合 FCC 规则 Part 15 的规定。操作须满足以下两个条件：（1）本设备不得造成有害干扰；（2）本设备必须接受任何接收到的干扰，包括可能导致非预期操作的干扰。本设备及其天线不得与其他任何天线或发射器共址或联合运行。

**重要提示：射频辐射暴露。**
本设备符合 FCC 针对非受控环境规定的射频辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间应保持至少 20 cm 的距离。

## Innovation, Science and Economic Development Canada

| Model | IC |
| --- | --- |
| RBMQS | 7442A-MQS |

本设备符合 Industry Canada 免许可 RSS 标准。操作须满足以下两个条件：（1）本设备不得造成干扰；（2）本设备必须接受任何干扰，包括可能导致本设备非预期操作的干扰。
本设备符合加拿大工业部适用于免许可无线电设备的 CNR。本设备的使用须满足以下两个条件：（1）本设备不得产生干扰，且（2）本设备用户必须接受所受到的任何无线电干扰，即使该干扰可能影响其正常运行。

本 B 类数字设备符合加拿大 ICES-003。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

**重要：射频辐射暴露。**
本设备符合针对非受控环境规定的 IC 辐射暴露限值。安装和使用本设备时，辐射源与身体任何部位之间应至少保持 20 cm 的距离。
本设备符合针对非受控环境规定的 IC 辐射暴露限值。本设备的安装和使用应确保辐射源与身体任何部位之间至少保持 20 cm 的距离。

## UKCA marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

| Частотный диапазон | Мощность передатчика |
| --- | --- |
| 2400-2483.5 МГц | ≤100 мВт |

*Доступные частотные каналы могут различаться в зависимости от модели продукта и сертификации.

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

频率范围（最大输出功率）：2400-2483.5 MHz（30 dBm）。可用的频率信道可能因型号和产品认证而异。

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

本设备的运行须满足以下两个条件：

- 本设备或装置可能不会造成有害干扰，并且。
- 本设备必须接受任何干扰，包括可能导致其非预期运行的干扰。

制造商：MikroTikls SIA，Brivibas gatve 214i，Riga，LV-1039，Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## 乌克兰国家通信与信息化监管委员会{#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

制造商：MikroTikls SIA，Brivibas gatve 214i，里加，拉脱维亚，LV1039。

Робоча частота (Максимальна вихідна потужність): 2400-2483.5 МГц (20 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

制造商：MikroTikls SIA，Brivibas gatve 214i，里加，拉脱维亚，LV1039。

Mikrotīkls SIA 在此声明，RBMQS 符合指令 2014/53/EU。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products

### 频段使用条款 {#frequency-bands-terms-of-use}

| 频率范围（适用型号） | 使用的信道 | 最大输出功率 (EIRP) | 限制 |
| --- | --- | --- | --- |
| 2400-2483.5 MHz | 1 - 13 | 20 dBm | 在所有欧盟成员国使用时不受任何限制 |

** 客户有责任遵守当地国家/地区的法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择 (DFS) 要求。所有 MikroTik 无线设备必须由专业人员安装！*
