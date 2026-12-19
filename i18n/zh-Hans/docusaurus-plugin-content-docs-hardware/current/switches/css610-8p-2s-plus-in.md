---
title: "CSS610-8P-2S+IN"
slug: /css610-8p-2s-plus-in
source: https://manual.mikrotik.com/hardware/css610-8p-2s-plus-in
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T22:55:06.597Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![CSS610-8P-2S+IN](/img/fd085e20cc2dad2e.jpg)

紧凑、高性价比的 PoE 强大设备，配备 8 个千兆 PoE-out 端口和 2 个 10 千兆 SFP+ 端口。完整规格和宣传册请参阅 [CSS610-8P-2S+IN 产品页面](https://mikrotik.com/product/css610_8p_2s_in)。

## 安全警告 {#safety-warnings}

操作任何设备前，应了解电路相关危险，并熟悉防止事故的标准做法。
本产品的最终处置应依照所有国家法律法规进行。
设备的安装必须符合当地和国家电气规范。
本设备设计用于安装在机架中。开始安装前，请仔细阅读安装说明。未使用正确的硬件或未遵循正确的操作步骤，可能导致人员处于危险境地并损坏系统。
本产品设计用于室内安装。请使本产品远离水、火、潮湿或高温环境。
仅使用制造商认可的电源和配件，这些可在本产品的原始包装中找到。
将系统连接到电源前，请阅读安装说明。
无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，风险自负！
设备发生故障时，请断开其电源。最快的方法是从电源插座中拔出电源插头。
客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 设备必须由专业人员安装。

## 快速入门 {#quickstart}

- 从 https://mikrotik.com/download 下载最新的 SwitchOS 软件版本；
- 将计算机连接到任意一个以太网端口；
- 将设备连接到电源；
- 将计算机的 IP 地址设置为 192.168.88.3；
- 打开 Web 浏览器，默认管理 IP 地址为 192.168.88.1，用户名为 **admin**，无密码（或者，对于某些型号，请查看贴纸上的用户名和无线密码）；
- 在 Web 浏览器中将文件上传到 Upgrade 标签页，升级后设备将重启；
- 设置密码以保护设备。

## 供电 {#powering}

设备可通过电源插孔或交流电源供电。

- 直流输入电源插孔（外径 5.5mm、内径 2mm，母头，中心正极插头）接受 48-57V DC。
- 交流输入范围 100-240 V。
- 最大功耗（不含附件）12 W。
- 最大功耗 162 W。

## PoE-Out

- PoE-Out 802.3 af/at 和被动 PoE
- PoE-Out 端口 ether1-ether8：PoE-Out 电压：低压 28V；
- 高压 54V（交流输入）或 48-57V（直流输入）
- 最大低压 PoE-Out 输出电流：1000 mA（每端口）。
- 最大高压 PoE-Out 输出电流：625 mA（每端口）。
- 总输出功率 140 W。
PoE-Out 高压随电源不同而变化：使用交流电源时，PoE-Out 高压始终约为 54V；使用 DC Jack 电源时，PoE-Out 高压将与 DC Jack 的输入电压一致。PoE-Out 低压恒定约为 28V。
**若同时使用交流和直流电源，PoE-Out 高压取决于较高的输入电压。仅当 DC Jack 输入超过 54 V 时才会发生变化。*

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 PoE+DATA 端口。
- 将本地网络 (LAN) 的以太网线连接到 PoE 适配器。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## LED

电源将由设备决定并提供相应的电压：如果需求较低，LED 会亮绿色；如果需求较高，LED 会亮红色；如果客户端设备不需要供电，则 LED 不亮。

![CSS610-8P-2S+IN Ethernet ports 1 to 8 with PoE out LEDs for 49-57 V and 28 V](/img/8d30a7fd88abb559.webp)

## 配置 {#configuration}

SwOS 除本文档所述内容外还包含许多配置选项。建议从这里开始熟悉各项功能：https://mt.lv/help。为便于恢复，可以引导设备以重新安装，请参阅“按钮和跳线”一节。

首次配置：[CSS610 系列 SwOS 手册](./docs/bridging-and-switching/swos/css610/);

设备升级 https://mt.lv/upgrade；

## 扩展槽和端口 {#extension-slots-and-ports}

- 产品代码 CSS610-8P-2S+IN。
- 1G 以太网端口数量 8。
- 10G SFP+ 端口数量 2。
- 交换芯片型号 88E6193X。
- 尺寸 272 x 216 x 50 mm。
- 工作温度 -40°C 至 +70°C。

## 规格 {#specifications}

请参阅 [MikroTik SFP 模块兼容性表](./docs/wired-connections/mikrotik-wired-interface-compatibility/)。

## 安装 {#mounting}

该设备设计用于室内，可使用随附的机架安装件安装在机架式机柜中，也可放置在桌面上。如果指定用途为机架式机柜，请使用十字螺丝刀将机架耳安装到设备两侧：

- 将机架耳安装到设备两侧，拧紧四颗螺钉将其固定到位，如图所示。

![Rackmount ear attached to the front of the device with two screws](/img/837a6d2bb5f312fe.webp)

- 将设备放入机架式机箱并对准孔位，以便顺利安装到位。
- 拧紧螺钉以固定设备。
设备不具备防水保护，请确保将设备放置在干燥、通风的环境中。
*本设备的安装和配置应由具备资质的人员完成。* *建议为设备使用 Cat6 网线。*

## 按钮和跳线 {#buttons-and-jumpers}

在启动过程中按住此按钮，直到 LED 灯开始闪烁。松开按钮即可重置 SwOS 配置，并加载备份软件以进行重新安装和升级。

## 操作系统支持 {#operating-system-support}

该设备运行 SwOS，这是该设备唯一支持的操作系统。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请了解将设备妥善运送至所在地区指定处置场所的相关流程。

### Federal Communication Commission Interference Statement

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。

本设备会产生、使用并可能辐射射频能量，如果未按照说明进行安装和使用，可能会对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和打开设备来判断），建议用户尝试通过以下一项或多项措施来纠正干扰：

- 调整接收天线的方向或位置。
- 增大设备与接收器之间的距离。
- 将设备连接到与接收器所连接电路不同的插座上。
- 咨询经销商或有经验的无线电/电视技术人员以寻求帮助。
FCC 警告：任何未经合规责任方明确批准的更改或修改都可能导致用户失去操作本设备的权限。

本设备符合 FCC 规则第 15 部分的规定。其运行须满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致意外运行的干扰。

注意：本设备已在外围设备上使用屏蔽电缆进行测试。必须使用屏蔽电缆连接本设备，以确保合规。

### Innovation, Science and Economic Development Canada

本设备包含符合加拿大创新、科学和经济发展部免许可 RSS 标准的免许可发射器/接收器。操作须符合以下两个条件：(1) 本设备不得造成干扰。(2) 本设备必须接受任何干扰，包括可能导致设备运行异常的干扰。

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes : 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

本 B 类数字设备符合加拿大 ICES-003 标准。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

### UKCA marking

![UKCA mark](/img/387853c20d5a4c82.gif)

| **(EN) Technical Specifications / (DE) Technische Spezifikationen / (FR) Spécifications techniques/ (IT) Specifiche tecniche / (ES) Especificaciones técnicas / (RU) Технические характеристики:** | | |
| --- | --- | --- |
| (EN) Product Power Input Options (DE) Produkt Stromquellen Optionen (FR) Options d'entrée d'alimentation du produit (IT) Opzioni di ingresso alimentazione del prodotto (ES) Opciones de entrada de energía del producto (RU) Варианты входной мощности продукта | (EN) IP class of the enclosure (DE) IP-Klasse des Gehäuses (FR) Classe IP du boîtier (IT) Classe IP della custodia (ES) Clase de IP del recinto (RU) Класс защиты корпуса IP | (EN) Operating Temperature (DE)Betriebstemperatur (FR) température de fonctionnement (IT) temperatura di esercizio (ES) Temperatura de funcionamiento (RU) Рабочая Температура |
| AC input (100 - 240 V AC) DC Jack (48 - 57 V DC) | IP20 | ±0°..+60°C |
