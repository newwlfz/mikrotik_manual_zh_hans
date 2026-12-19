---
title: "R11e-LR8"
slug: /r11e-lr8
source: https://manual.mikrotik.com/hardware/r11e-lr8
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T19:58:53.778Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/r11e-lr8-d0ac4256b0bb1ec57c362648c9c7ec3a.pdf" target="_blank" rel="noopener">PDF 文件</a>。

R11e-LR8 - LR mPCIe 网关模块。可集成到带有 mPCIe 插槽的 RouterBOARD 产品中。需安装 LR 软件包才能在 RouterOS 中配置。

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，请了解电路可能带来的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵守所有国家法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 将系统连接到电源之前，请阅读安装说明。
- 无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，并自行承担操作风险！
- 客户有责任遵守所在国家/地区的法规，包括在法律允许的频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合欧盟针对非受控环境规定的辐射暴露限制。无论职业用户还是公众，本 MikroTik 设备在安装和操作时，与身体的距离不得小于 20 厘米。

## 规格 {#specifications}

低功耗，配备 Mini-PCIe 接口，用于长距离数据传输：

- 接口 – Mini-PCIe；
- 工作温度 -40 / +70；
- 支持 Class A 和 C；
- 频率 - 863-870MHz（EU）；
- 射频输出功率 - 862-870MHz（EU）@ 14dBm；
- *最大接收灵敏度 - 137 dB @ SF12，取决于所用天线；*
- *最大功耗 2 W。*

## 将模块安装到设备中 {#installing-the-module-in-your-device}

R11e-LR8 供专业用途使用。每张卡均采用 ESD 防护包装。处理电气设备时，请遵守以下安全注意事项：

- 拆包和操作电子元件时，请使用腕部接地带，以避免静电放电（ESD）损坏；
- 拆包后，请将卡放置在防静电垫上；
- 安装时，请确保没有可能损坏或接触 PCB 板的物体；
- 可使用 PCB 板上的原厂螺丝孔将卡安装到所需设备中；
*图片仅作示意，设备配置和 miniPCIe 卡的放置位置可能有所不同。*

- 在设备上找到 miniPCIe 插槽；
- 拧下原厂已安装的两颗螺丝；

![R11e-LR8 module, top view](/img/154687456007685e.webp)

![Thermal pad placed over the module on the board](/img/fa01a2e5438f417c.webp)

- 可选择将导热垫放在卡下方使用，包装中不包含该导热垫；
- 将模块安装到 miniPCIe 插槽中，并使用先前拆下的螺丝固定。拧紧扭矩为 0,3 Nm。

![Installing the module on the board and the board in the case](/img/92b6604db87307db.webp)

## 连接到天线 {#connecting-to-the-antenna}

如果设备没有内置天线，可以通过添加电缆接头连接外置天线，产品代码 — [ACSMAUFL](https://mikrotik.com/product/acsmaufl)。请在设备关闭时连接和断开天线！

- 将天线电缆连接到模块上的接头：

![R11e-LR8 module with an arrow at the antenna connector](/img/32c6221fae70fa2d.webp)

在户外安装时，请确保设备外壳防水且专为户外使用而设计。该设备的 IP 防护等级为 IP0。
*本设备的安装和配置应由具备资质的人员完成。*

## RouterOS 配置 {#configuration-for-routeros}

要为 LR 设置配置，请连接到设备并使用 Web 浏览器、WinBox 或移动应用登录。按以下两个简单步骤操作：
**第一步：**

- 登录后将默认选中 Quick Set，请切换到屏幕右侧的 WebFig。如果通过移动应用进行配置，则点击屏幕右侧的齿轮图标以打开高级菜单。
- 在左侧菜单中找到并选择“Lora”部分。
- 在新打开的窗口中选择 Servers 选项卡。
- 点击 + 添加新的服务器配置。
- 将出现一个新窗口，需要输入：
Name：（服务器名称）
Address：（服务器地址）
Up port：（通常为 1700）
Down port：（通常为 1700）

- 点击 OK 保存。
**第二步：**

- 在之前的窗口中选择 Device 选项卡。
- 双击或点按要配置的行。
- 在下拉菜单中选择之前输入的网络。
- 点击 Enable 按钮以启用网关。
- 点击 OK 保存。
- 配置完成。

## 在其他设备中使用该模块 {#using-the-module-in-other-devices}

该模块可安装到 miniPCIe 转 USB 适配器上，并在任何具有 USB 插槽且已安装 Lora 软件包的我们的设备中使用。

**要在其他设备中使用该模块，需要 Semtech 提供的 packet forwarder：** [packet_forwarder](https://github.com/Lora-net/packet_forwarder)

## Pinout

| Pin # | Value |
| --- | --- |
| 2 | 3V3 |
| 4 | GND |
| 9 | GND |
| 15 | GND |
| 18 | GND |
| 21 | GND |
| 22 | PERST# (not used in RouterOS) |
| 24 | 3V3 |
| 26 | GND |
| 27 | GND |
| 29 | GND |
| 34 | GND |
| 35 | GND |
| 36 | USB_D- |
| 37 | GND |
| 38 | USB_D+ |
| 39 | 3V3 |
| 40 | GND |
| 41 | 3V3 |
| 43 | GND |
| 50 | GND |
| 51 | Reserved |
| 52 | 3V3 |

## 操作系统支持 {#operating-system-support}

该模块支持 RouterOS 软件版本 v6 和 v7。其他操作系统尚未经过测试。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## UKCA marking

![UKCA mark](/img/387853c20d5a4c82.gif)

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

Mikrotīkls SIA 特此声明，无线电设备类型 R11e-LR8 符合指令 2014/53/EU。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products

### LR

| Operating Frequency / Maximum output power Betriebsfrequenz / maximale Ausgangsleistung Fréquence de fonctionnement / puissance de sortie maximale Frequenza operativa / massima potenza di uscita Frecuencia de funcionamiento / potencia de salida máxima Рабочая частота / максимальная выходная мощность | 863 - 870 MHz / 14 dBm |
| --- | --- |

该 MikroTik 设备符合 ETSI 法规规定的最大发射功率限值。更多详细信息请参阅上方的符合性声明。 / This MikroTik device meets Maximum transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen Sendeleistung Grenzwerte gemäß ETSI-Vorschriften. Weitere Informationen finden Sie oben in der Konformitätserklärung / Cet appareil MikroTik respecte les limites de puissance de transmission maximale conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti di potenza massima di trasmissione in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los valores límite de potencia máxima de transmisión de acuerdo con la normativa ETSI. Para obtener información más detallada, consulte la Declaración de conformidad anterior / Это устройство MikroTik соответствует предельным значениям максимальной мощности передачи в соответствии с правилами ETSI. Для получения более подробной информации см. Декларацию соответствия выше.
