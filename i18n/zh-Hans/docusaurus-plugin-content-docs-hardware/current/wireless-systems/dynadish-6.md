---
title: "DynaDish 6"
slug: /dynadish-6
source: https://manual.mikrotik.com/hardware/dynadish-6
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T23:23:26.495Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![DynaDish 6](/img/b28805dc6f440e18.webp)

## [DynaDish 6](https://mikrotik.com/product/dynadish_6) (RBDynaDishG-6HnD)

Dynadish 6 采用与我们成功的 5 GHz 型号相同的有效天线设计和外壳，但这款新设备工作在需要许可的 6GHz 频段。这意味着与经常饱和的 5 GHz 频段相比干扰更少，从而带来更高的速率和更远的覆盖距离。由于工作在大多数常用 WiFi 频段之上，现在可以在繁忙的铁塔上建立无线链路，而不会受到噪声问题的困扰。

这是一款简单且完全集成的产品，具备快速安装可靠的点对点链路所需的一切。

本产品不适用于免许可的 ISM 频段。设备使用受各国法规约束。可用性可能因经销商库存和各国法规而受到限制。

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，应了解电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计为安装在室外的立杆上。未使用正确的硬件和配置，或未遵循正确的操作步骤，可能对人员造成危险并损坏系统。
- 仅使用制造商认可的电源和附件，这些电源和附件可在本产品的原包装中找到。
- 在将系统连接到电源之前，请阅读安装说明。
- 对于因不当使用设备而发生的任何事故或损坏，我们无法保证其不会发生。请谨慎使用本产品，风险自负！
- 设备发生故障时，请断开其电源。最快的方法是从电源插座上拔下电源插头。
- 客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员进行安装。

## 快速入门 {#quickstart}

按照以下简要步骤设置设备：

- 使用以太网线将设备连接到随附的 PoE 供电器的数据+供电端；
- 将 PoE 供电器的数据端连接到计算机；
- 将电源适配器连接到 PoE 供电器；
- 通过 **WebFig** 或在 [https://mt.lv/WinBox](https://mt.lv/WinBox) 处的 **WinBox** 工具使用网页浏览器配置设备；提供多种配置方法以确保可访问性；
- 打开 http://192.168.88.1 访问 **WebFig**；对于 **WinBox**，请下载该工具，进入 **Neighbors** 标签页，然后点击 MAC 地址。用户名为“**admin**”，无密码（部分型号请查看贴纸上的用户和无线密码）；
- 手动更新设备时，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件更新至最新版本可确保最佳性能、稳定性和安全更新；
- 在“Quick Set”菜单中设置以下内容：选择所在国家/地区，以应用国家/地区法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## 供电 {#powering}

设备支持来自 Passive PoE 供电器的 12-30 V DC 输入。功耗最高为 10 W。

## 启动过程 {#booting-process}

设备预配置为无线客户端（CPE），只需选择要连接的 AP 并设置设备密码。可在默认加载的 quickSET 选项卡中完成此操作。如果无法通过 IP 连接，可使用 WinBox 连接到设备的 MAC 地址。
如果需要从网络启动设备（例如使用 MikroTik Netinstall），请在启动时按住设备的 RESET 按钮，直到 LED 灯熄灭，随后设备将开始查找 Netinstall 服务器。有关使用 RouterOS 及连接此设备的更多信息，请参阅文档：+https://mt.lv/help## 扩展插槽和端口

- 一个 10/100/1000 千兆以太网端口，支持自动交叉/直通线缆纠正（Auto MDI/X），因此可使用直通线或交叉线连接其他网络设备。
- 一个集成的无线 802.11a/n 2x2 MIMO 接口，配有内置抛物面天线，最大增益 25dBi

## 按钮和跳线 {#buttons-and-jumpers}

RouterBOOT 复位按钮（RESET，前面板）具有三种功能：

- 在启动期间按住此按钮，直到 LED 指示灯开始闪烁，松开按钮可重置 RouterOS 配置（总计 5 秒）
- 或继续按住按钮，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（总计 15 秒）

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

FCC ID: TV7DYNADISHGAC

本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境提供合理保护，防止有害干扰。

本设备产生、使用并可辐射射频能量，如未按说明书安装和使用，可能对无线电通信造成有害干扰。在居住区使用本设备很可能造成有害干扰，在此情况下，用户需自行承担费用纠正干扰。

**FCC 警告：** 未经合规责任方明确批准的任何更改或修改，都可能导致用户无权操作本设备。

本设备符合 FCC 规则第 15 部分的规定。其运行须满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致意外运行的干扰。

注意：本设备已在外围设备上使用屏蔽电缆进行测试。必须使用屏蔽电缆连接本设备，以确保合规。

## Innovation, Science and Economic Development Canada

IC: 7442A-DYNADISHGAC

本设备包含符合加拿大创新、科学和经济发展部免许可 RSS 标准的免许可发射器/接收器。操作须符合以下两个条件：(1) 本设备不得造成干扰。(2) 本设备必须接受任何干扰，包括可能导致设备运行异常的干扰。

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes : 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

本 A 类数字设备符合加拿大 ICES-003。

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

## UKCA Marking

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

本设备或装置可能不会造成有害干扰，并且。
本设备必须接受任何干扰，包括可能导致其非预期操作的干扰。

制造商：MikroTikls SIA，Brivibas gatve 214i，Riga，LV-1039，Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## 乌克兰国家通信与信息化监管委员会{#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

制造商：MikroTikls SIA，Brivibas gatve 214i，里加，拉脱维亚，LV1039。

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Mikrotīkls SIA 特此声明，无线电设备型号 RBDynaDishG-6HnD 符合 Directive 2014/53/EU。欧盟符合性声明的完整文本可在以下网址获取：https://mikrotik.com/products
