---
title: "TG-BT5-OUT"
slug: /tg-bt5-out
source: https://manual.mikrotik.com/hardware/tg-bt5-out
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T19:58:53.778Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/tg-bt5-out-f8723a4bad0b47c3a7e7d2a6701c48df.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![TG-BT5-OUT](/img/92ad3dbf8b19a420.jpg)

TG-BT5-OUT 是预装电池的即用型 Bluetooth Tag。软件手册可在“支持与下载”部分的各个产品下找到：https://mikrotik.com/products。完整规格和宣传册请参阅 [TG-BT5-OUT 产品页面](https://mikrotik.com/product/tg_bt5_out)。

## Software-related links

有关如何使用 Android 应用配置该标签的指南，请参见以下链接：

适用于 Android 设备的 MikroTik Beacon Manager

有关如何使用 iOS 应用配置该标签的指南，请参见以下链接：

用于 iOS 设备的 MikroTik Beacon Manager

有关标签广播格式的更多信息，请参阅以下链接：

MikroTik Tag 广播格式

## 户外防水 IP69k - TG-BT5-OUT {#outdoor-water-proof-ip69k---tg-bt5-out}

![TG-BT5-OUT waterproof grey tag](/img/ad1ba1134725ff37.webp)

- 完全密封，IP69k 防护等级。
- 温度范围 -20..+85°C。
- 防震外壳。
- 内置 550mAh LiMnO2 电池。
- 适合绑扎佩戴。
- 内置温度传感器。
- 内置加速度计。
- 磁激活。
- NFC [序列号]。
- CryptoAuthentication [ATECC608A]。
- 尺寸 38x32x15mm。
- BLE 5.2，搭配 Silabs BG22。

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，请了解电路相关的危险，并熟悉防止事故的标准操作规范。
- 本产品的最终处置应按照所有国家和地方法律法规执行。
- 在任何墙面上安装接入点的所有安装方法均须经当地主管部门认可。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品用于户外立杆安装。未使用正确的硬件和配置，或未遵循正确的操作流程，可能对人员造成危险并损坏系统。
- 仅使用制造商批准的电源和附件，这些均可从本产品的原包装中获取。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 设备发生故障时，请断开其电源。最快的方法是从电源插座上拔下电源插头。
- 客户有责任遵守当地国家的法规，包括在合法频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 概述 {#overview}

TG-BT5-OUT 是 MikroTik 设备的新增产品。它是一种蓝牙标签（非常小巧的设备），可附着在其他设备或其他物品上。蓝牙标签在 IoT 拓扑中发挥着重要作用，其中蓝牙用于在短距离内广播数据。安装并配置后，标签会向网关（例如 KNOT）广播 iBeacon、Eddystone 或 MikroTik 遥测（默认数据包格式）的广播数据包。网关则使用 MQTT 或 HTTP 协议将广播数据包负载推送至远程服务器。

## 标签模式 {#tag-modes}

产品出厂时处于出厂睡眠模式。在此模式下，所有组件均尽可能关闭，MCU 处于最深睡眠状态。电流消耗降至最低，因此该模式适合在标签存放和/或不使用时采用。要退出此模式，请将磁铁贴近标签边缘（开关图标所在位置）并保持 3-10 秒，直到 LED 熄灭。之后，标签退出睡眠模式并进入广播模式。

在广播模式下，标签会广播蓝牙广播数据包。默认情况下，MikroTik 的广播数据包每 5 秒发送一次。可在配置模式下更改此设置。

只能从 advertising 模式进入配置模式，方法是将磁铁贴在与退出工厂睡眠流程相同的开关图标上。贴住磁铁 5-10 秒后 LED 将熄灭，tag 进入配置模式。如果贴住磁铁超过 15 秒，或未使用配置应用连接到 tag，则 tag 将返回 advertising 模式。

设备首次从出厂休眠中唤醒时，具有以下默认配置：

| 配置参数 | 设置值/取值 |
| --- | --- |
| 广播数据包格式 | MikroTik |
| 广播间隔 | 5.0 秒 |
| 角度阈值/倾斜触发 | 60° |
| 自由落体阈值/加速度计触发 | 156.25 mg |
| 唤醒阈值/唤醒触发 | 1.0 mg |
| 带宽滤波器 | 0.8 Hz |
| 低噪声滤波器 | 已禁用 |
| 发射功率 | 4 dBm |

磁铁用于触发簧片开关，以按上述方式更改标签的工作模式。一旦检测到磁铁（簧片开关被激活），LED 将在接下来的 5 秒内（前 5 秒）开始闪烁，随后停止。这有助于确认 5 秒已经过去，此时即可移开磁铁以进入配置模式。

![TG-BT5-OUT label with model, FCC ID, IC, serial number and regulatory marks](/img/e71c2361c897d91f.webp)

![TG-BT5-OUT tag with a magnet held on the case and the LED lit](/img/82b5a659ee237862.webp)

![TG-BT5-OUT tag with its green LED lit](/img/317ecb51aa2c59ad.webp)

## 初始步骤 {#initial-steps}

安装“MikroTik Beacon Manager”应用并运行该应用。

对于 Android 设备，可通过以下链接找到该应用。

- 首次登录时，将看到附近设备的列表（处于广播模式或配置模式的设备）：

![MikroTik Beacon Manager app main screen](/img/75cd45d644b39f1a.webp)

要将标签从出厂休眠模式“唤醒”，应触发干簧管 3-10 秒。

- 设备“唤醒”后，会立即显示在“MikroTik Beacon Manager”列表中。选择该标签，然后按“CONFIG ONLY”按钮即可开始配置：

![MikroTik Beacon Manager app list of detected tags](/img/ced59977c5443fe5.webp)

![MikroTik Beacon Manager app asking to save the device, with CONFIG ONLY, CANCEL and SAVE buttons](/img/46257b517e9bdd48.webp)

- 紧接着，需要将磁铁放在设备上方 10 秒（此步骤会将设备设置为配置模式）：

![MikroTik Beacon Manager app Connecting screen asking to hold a magnet next to the tag](/img/9e85d34e72af9de5.webp)

- 经过短暂的启动时间后，设备应准备好进行配置：

![MikroTik Beacon Manager app device info and status of a TG-BT5-IN tag](/img/4c13d17f4a24770a.webp)

该应用会在“Status”选项卡中显示标签的常规信息，并允许你使用“Settings”选项卡修改标签的设置（如上图所示）。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

| Model | FCC ID |
| --- | --- |
| TG-BT5-OUT | TV7-TB5O |

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备会产生、使用并可能辐射射频能量，如果未按照说明进行安装和使用，可能会对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和打开设备来判断），建议用户尝试通过以下一项或多项措施来纠正干扰：

- 调整接收天线的方向或位置。
- 增大设备与接收器之间的距离。
- 将设备连接到与接收器所接电路不同的插座上。
- 咨询经销商或有经验的无线电/电视技术人员以寻求帮助。
**FCC 警告：** 任何未经合规责任方明确批准的更改或修改，都可能导致用户无权操作本设备。

本设备符合 FCC 规则第 15 部分的规定。其运行须满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致意外运行的干扰。

*注：本设备已使用带屏蔽的线缆与外设进行测试。必须使用带屏蔽的线缆连接本设备，以确保符合要求。*

## Innovation, Science and Economic Development Canada

| Model | IC |
| --- | --- |
| TG-BT5-OUT | 7442A-TB5O |

本设备包含符合加拿大创新、科学和经济发展部免许可 RSS 标准的免许可发射器/接收器。操作须符合以下两个条件：(1) 本设备不得造成干扰。(2) 本设备必须接受任何干扰，包括可能导致设备运行异常的干扰。

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes: 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

本 B 类数字设备符合加拿大 ICES-003 标准。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

## UKCA marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

本设备的运行须满足以下两个条件：

- 该设备可能不会产生有害干扰，并且
- 该设备必须接受任何干扰，包括可能导致其非预期运行的干扰。
制造商：MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## 乌克兰国家通信与信息化监管委员会{#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

制造商：MikroTikls SIA，Brivibas gatve 214i，里加，拉脱维亚，LV1039。

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Mikrotīkls SIA 特此声明，无线电设备类型 TG-BT5-OUT 符合指令 2014/53/EU。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products

## WLAN / Bluetooth / LTE

| (EN) Operating Frequency / Maximum output power (DE) Betriebsfrequenz / maximale Ausgangsleistung (FR) Fréquence de fonctionnement / puissance de sortie maximale (IT) Frequenza operativa / massima potenza di uscita (ES) Frecuencia de funcionamiento / potencia de salida máxima (RU) Рабочая частота / максимальная выходная мощность | Bluetooth | 2400-2483.5 MHz / 3.5 dBm |
| --- | --- | --- |

**Bluetooth 认证合格产品

![Bluetooth logo](/img/cf3c8d2919f980e2.webp)

本产品已成功完成 Bluetooth 认证流程。有关 Bluetooth 认证合格产品的更多信息，请使用以下链接：https://launchstudio.bluetooth.com/Listings/Search
