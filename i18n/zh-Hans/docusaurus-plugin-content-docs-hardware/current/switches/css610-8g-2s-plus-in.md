---
title: "CSS610-8G-2S+IN"
slug: /css610-8g-2s-plus-in
source: https://manual.mikrotik.com/hardware/css610-8g-2s-plus-in
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T22:55:06.597Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![CSS610-8G-2S+IN](/img/76ea017a3909dedc.jpg)

八个 1G 以太网端口和两个 SFP+ 端口，用于 10G 光纤连接。便携、强大且极具性价比——这款交换机堪称经典！有关完整规格和宣传册，请参阅 [CSS610-8G-2S+IN 产品页面](https://mikrotik.com/product/css610_8g_2s_in)。

CSS610-8G-2S+IN

## 安全警告 {#safety-warnings}

在操作任何设备之前，请了解电路相关的危险，并熟悉防止事故的标准做法。
本产品的最终报废处理应按照所有国家和地区的法律法规执行。
设备的安装必须符合当地和国家的电气规范。
本设备设计用于安装在机架中。开始安装前，请仔细阅读安装说明。未使用正确的硬件或未遵循正确的操作步骤，可能导致人员处于危险境地并损坏系统。
本产品设计用于室内安装。请使本产品远离水、火、潮湿或高温环境。
仅使用制造商批准的电源和配件，这些均可在本产品的原包装中找到。
将系统连接到电源之前，请阅读安装说明。
我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
设备发生故障时，请断开其电源。最快的方法是拔下电源插座上的电源插头。
客户有责任遵守当地国家的法规，包括在合法频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 设备必须由专业人员安装。

## 快速入门 {#quickstart}

- 从 https://mikrotik.com/download 下载最新的 SwitchOS 软件版本；
- 将计算机连接到任意以太网端口；
- 将设备连接到电源；
- 将计算机的 IP 地址设置为 192.168.88.3；
- 打开 Web 浏览器，默认管理 IP 地址为 192.168.88.1 / 192.168.88.2，用户名为 **admin**，密码为空（部分型号请查看贴纸上的用户和无线密码）；
- 在 Web 浏览器中上传文件到 Upgrade 选项卡，升级后设备将重启；
- 设置密码以保护设备。

## 供电 {#powering}

设备可由电源插孔或第一个以太网端口（被动 PoE）供电。

- 直接输入电源插孔（外径 5.5 mm、内径 2 mm，母座，中心针为正极插头）接受 12-57V DC。
- 第一个以太网端口接受被动 PoE 输入 12-57V DC。
- 功耗 5 W，带附件时为 11 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 PoE+DATA 端口。
- 将本地网络 (LAN) 的以太网线连接到 PoE 适配器。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 配置 {#configuration}

除本文档所述内容外，SwOS 还包含许多配置选项。建议从这里开始熟悉各项功能：https://mt.lv/help。为便于恢复，可以引导设备以重新安装，请参阅“按钮和跳线”一节。

首次配置：[CSS610 系列 SwOS 手册](./docs/bridging-and-switching/swos/css610/)；

设备升级 https://mt.lv/upgrade；

## 扩展槽和端口 {#extension-slots-and-ports}

- 8 个独立千兆以太网端口，支持自动交叉/直通网线连接（Auto MDI/X），因此可使用直通网线或交叉网线连接其他网络设备；
- 2 个 SFP+ 端口，用于 10G SFP+；

## 规格 {#specifications}

请参阅 [MikroTik SFP 模块兼容性表](./docs/wired-connections/mikrotik-wired-interface-compatibility/)。

## 安装 {#mounting}

该设备设计用于室内，可使用随附的机架安装件安装在机架式机柜中，也可放置在桌面上。如果指定用途为机架式机柜，请使用十字螺丝刀将机架耳安装到设备两侧：

- 将机架耳安装到设备两侧，拧紧四颗螺钉将其固定到位，如图所示。

![Rackmount ear attached to the front of the device with two screws](/img/837a6d2bb5f312fe.webp)

- 将设备放入机架式机箱并对准孔位，使设备安装到位。
- 拧紧螺丝，将设备固定到位。
设备不具备防水防潮保护，请确保将设备放置在干燥、通风的环境中。
*设备的安装和配置应由具备资质的人员完成。* *建议为我们的设备使用 Cat6 网线。*

## 按钮和跳线 {#buttons-and-jumpers}

在启动期间按住此按钮，直到 LED 指示灯开始闪烁。松开按钮即可重置 SwOS 配置，并加载备份软件以进行重新安装和升级。

## 操作系统支持 {#operating-system-support}

该设备运行 SwOS，这是该设备唯一支持的操作系统。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境提供合理保护，防止有害干扰。

本设备会产生、使用并可能辐射射频能量，如果未按照使用说明书安装和使用，可能对无线电通信造成有害干扰。在居民区使用本设备很可能造成有害干扰，此时用户须自行承担费用来纠正该干扰。

FCC 警告：未经合规责任方明确批准的任何变更或改装，都可能导致用户失去操作本设备的权限。

本设备符合 FCC 规则第 15 部分的规定。其运行须满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致意外运行的干扰。

注意：本设备已在外围设备上使用屏蔽电缆进行测试。必须使用屏蔽电缆连接本设备，以确保合规。

## Innovation, Science and Economic Development Canada

本设备包含符合加拿大创新、科学和经济发展部免许可 RSS 标准的免许可发射器/接收器。操作须符合以下两个条件：(1) 本设备不得造成干扰。(2) 本设备必须接受任何干扰，包括可能导致设备运行异常的干扰。

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes : 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

本 A 类数字设备符合加拿大 ICES-003。

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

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
