---
title: "RB260-series"
slug: /rb260-series
source: https://manual.mikrotik.com/hardware/rb260-series
captured_at: '2026-12-21T07:33:13.116Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![RB260-series switch with five Ethernet ports and one SFP port, angled view](/img/fe10609610848792.jpg) ![RB260-series switch, angled view](/img/bef265ac73043df8.webp)

:::info[本文涵盖]

- **[RB260GS](https://mikrotik.com/product/RB260GS)**
- **[RB260GSP](https://mikrotik.com/product/RB260GSP)**
:::

CSS106 是一款带五个以太网端口和一个 SFP 端口的网络交换机，运行 SwOS 操作系统。设备已预先配置，所有端口均已桥接在一起。建议设置密码以保护设备安全。CSS106-1G-4P-1S 的其中四个以太网端口支持 PoE 输出。

经测试，建议搭配以下 MikroTik SFP 模块使用：S-85DLC05D、S-31DLC20D 和 S-35/53LC20D（不随附）。

## 安全警告 {#safety-warnings}

在处理任何设备之前，应了解电路可能带来的危险，并熟悉防止事故的标准做法。
本产品的最终处置应遵循所有国家和地区的法律法规。
设备的安装必须符合当地和国家的电气规范。
本产品仅设计用于室内安装。请远离水、火、潮湿或高温环境。
仅使用制造商认可的电源和配件，这些电源和配件可在本产品的原始包装中找到。
在将系统连接至电源之前，请阅读安装说明。
无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
设备发生故障时，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
客户有责任遵守所在国家/地区的法规，包括在合法频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 设备必须由专业人员安装。

## 供电 {#powering}

该设备在最大负载下的功耗最高可达 11 W。设备支持以下供电方式：

- 直接输入电源插孔（外径 5.5 mm、内径 2 mm，母座，内正外负插头）支持 11-30 V DC。
- combo 以太网端口支持无源 PoE（Passive PoE）11-30 V DC，不随附 PoE 注入器。

## 首次使用 {#first-use}

请参阅 SwOS 手册中的[连接到交换机](./docs/bridging-and-switching/swos/css106/#connecting-to-the-switch)。

- 可以通过电源插孔（支持 11-30 V，设备随附电源适配器）供电，也可以通过第一个端口使用 Passive PoE（11-30 V）供电。
- 从 https://mikrotik.com/download 下载最新版本的 SwitchOS 软件；
- 将计算机连接到其中一个以太网端口；
- 将设备接通电源；
- 将计算机的 IP 地址设置为 192.168.88.2；
- 打开 Web 浏览器，默认管理 IP 地址为 192.168.88.1，用户名为 **admin**，密码为空（部分型号请查看贴纸上的用户和无线密码）；
- 在 Upgrade 选项卡中通过 Web 浏览器上传文件，升级完成后设备将重新启动；
- 设置密码以保护设备。

## 配置 {#configuration}

设备已设置为交换机模式，并以 192.168.88.1 作为主接口的管理 IP。

SwOS 是专为管理 MikroTik 交换机产品而设计的操作系统。

SwOS 可通过 Web 浏览器进行配置。它提供受管交换机所需的全部基本功能以及更多功能：管理端口到端口的转发、广播风暴控制、应用 MAC 过滤、配置 VLAN、镜像流量、应用带宽限制，甚至可以调整部分 MAC 和 IP 报头字段。

有关配置详情，请参阅 [CSS106 (RB260) 系列 SwOS 手册](./docs/bridging-and-switching/swos/css106/)。

## 电源输出 {#power-output}

CSS106-1G-4P-1S 型号可通过其以太网端口向外部设备提供 PoE 供电。这样无需额外的 PoE 注入器即可为其他设备供电，十分方便。输出电压与输入电压相同。默认设置为“auto”，因此可以安全地将任意设备接入供电端口。此模式下每个以太网端口的最大输出功率为 1 A，所有端口总计 2 A。在 RouterOS 中启用 Power Output 后，以太网 LED 指示灯会由绿色变为红色。红色 LED 表示该端口当前正在提供 PoE 供电。为获得最佳的 PoE 输出效果，请使用电源插孔为 CSS 设备供电。

## 按钮和跳线 {#buttons-and-jumpers}

在启动期间按住此按钮，待 LED 指示灯停止闪烁后松开，即可重置 SwOS 配置并加载主备份固件。
访问主固件可重新安装主固件。

详情请参阅 SwOS 手册中的 [重置](./docs/bridging-and-switching/swos/css106/#reset)。

## 操作系统支持 {#operating-system-support}

CSS 运行 SwOS，这是该设备唯一支持的操作系统。详情请参阅 [SwOS 手册](./docs/bridging-and-switching/swos/)。

![RB260-series included parts: 12V 1A power adapter](/img/8d9ce79c77ac5eb2.webp)

### GSP 型号 {#gsp-models}

![24V 2.5A power adapter shown for the RB260 series GSP models](/img/8a35955d5856e1f3.webp)

## Federal Communication Commission Interference Statement

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。

本设备会产生、使用并可能辐射射频能量，如果未按说明安装和使用，可能会对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和开启设备来判断），建议用户尝试采取以下措施之一来纠正干扰：

- 重新调整接收天线的方向或位置。
- 增大设备与接收器之间的距离。
- 将设备连接到与接收器所接电路不同的插座上。
- 向经销商或有经验的无线电/电视技术人员咨询。
FCC 警告：任何未经合规责任方明确批准的更改或修改，都可能导致用户失去操作本设备的权限。
本设备符合 FCC 规则第 15 部分的规定。其运行需满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受收到的任何干扰，包括可能导致意外运行的干扰。
注意：本设备已使用屏蔽线缆连接外围设备进行测试。为确保合规，必须使用屏蔽线缆连接本设备。

## Innovation, Science and Economic Development Canada

本设备符合加拿大工业部免许可 RSS 标准。其运行需满足以下两个条件：(1) 本设备不得造成干扰；(2) 本设备必须接受任何干扰，包括可能导致设备意外运行的干扰。
本设备符合加拿大工业部适用于免许可无线电设备的相关 CNR 要求。其使用须满足以下两个条件：(1) 设备不得产生干扰；(2) 用户必须接受设备所承受的任何无线电干扰，即使该干扰可能影响设备的正常运行。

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

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products
