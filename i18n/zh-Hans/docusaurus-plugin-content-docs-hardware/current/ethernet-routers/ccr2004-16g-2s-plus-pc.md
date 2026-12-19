---
title: "CCR2004-16G-2S+PC"
slug: /ccr2004-16g-2s-plus-pc
source: https://manual.mikrotik.com/hardware/ccr2004-16g-2s-plus-pc
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T14:36:35.545Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/ccr2004-16g-2s-plus-pc-75eac26336ba8bfb5005e18c1c3fd33f.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![CCR2004-16G-2S+PC](/img/ea609dae5237f4bc.jpg)

## [CCR2004-16G-2S+PC](https://mikrotik.com/product/ccr2004_16g_2s_pc)

速度比上一代 CCR1009 路由器最高提升 300%，同时保持静音运行！以可承受的价格享受您应得的奢华。配备 16 个千兆以太网端口和 2 个 10G SFP+ 笼。完整规格和产品手册请参阅 [CCR2004-16G-2S+PC 产品页面](https://mikrotik.com/product/ccr2004_16g_2s_pc)。

## 安全警告 {#safety-warnings}

- 在处理任何 MikroTik 设备之前，请了解电路相关的危险，并熟悉防止事故的标准做法。安装人员应熟悉网络结构、术语和概念。
- 仅使用制造商认可的电源和附件，可在本产品的原包装中找到。
- 本设备须由训练有素且具备资质的人员按照本安装说明进行安装。安装人员负责确保设备安装符合当地和国家的电气规范。请勿尝试拆卸、维修或改装该设备。
- 本产品仅供室内安装。请使本产品远离水、火、潮湿或高温环境。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的方法是拔下电源插座上的电源插头。
- 本产品为 A 类产品。在居住环境中，本产品可能产生无线电干扰，此时用户可能需要采取适当的措施

![Electric shock warning symbol, lightning bolt in a yellow triangle](/img/ee40bff277b50ded.webp)

 有触电危险。本设备仅可由经过培训的人员进行维修

## 快速入门 {#quickstart}

- 将 PC 连接到标有 **MGMT/BOOT** 的端口或第一个以太网端口；
- 将设备连接到电源；
- 将网卡的 IP 设置配置为 `192.168.88.2/24`；
- 应使用 Web 浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 进行配置。**提供多种配置方式以确保可访问性；**
- 在 Web 浏览器中打开 `192.168.88.1` 开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡查找设备，然后使用 MAC 地址进行连接。用户名为“**admin**”，没有密码（部分型号请查看贴纸上的用户和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性及安全更新；
- 设置路由器密码。

## 供电 {#powering}

该设备配备双内置交流电源单元 **⏦** 100-240V，带标准 IEC 兼容插座。
支持的输入电压：36-57 V（DC 插孔）、36-57（2 针接线端子）
电源适配器标称电压 48 V
电源适配器标称电流 0.9 A
最大功耗（不含配件）30 W
最大功耗 36 W

## 配置 {#configuration}

Ethernet 端口 15 具有用于连接的默认 IP 地址：192.168.88.1。用户名为 admin，没有密码。设备默认未应用任何其他配置，请设置 WAN IP 地址、用户密码并更新设备。除本文档所述内容外，RouterOS 还包含许多配置选项。建议从这里开始熟悉各种功能：https://mt.lv/help。如果无法建立 IP 连接，可以使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址。
出于恢复目的，可以引导设备进行重新安装，详情请参阅 [Reset button](./hardware/ccr2004-16g-2s-plus-pc/#reset-button)。

## 规格 {#specifications}

- 产品代码：CCR2004-16G-2S+PC
- CPU：AL32400 1.2 GHz
- CPU 架构：ARM 64 位
- CPU 核心数：4
- 内存大小：4 GB
- 内存类型：DDR4
- 存储：128 MB，NAND
- 1G 以太网端口数量：16
- 10G SFP+ 端口数量：2
- 操作系统：RouterOS v7，License 级别 6
- 交换芯片型号：88E6191X
- 交换机中的 Gbit 端口数量：8
- 尺寸：272 x 195 x 44 mm
- 工作温度：-20°C 至 +60°C

## Reset 按钮 {#reset-button}

**Reset 按钮**：

- 在启动过程中按住该按钮，直到 USER LED 指示灯开始闪烁，然后松开按钮以重置 RouterOS 配置。
- 按住 Reset 按钮并给设备通电（等待 “USER” LED 闪烁后变为稳定 “On”，当 “USER” LED 为 “Off” 时松开 Reset 按钮）——设备将以 BOOTP 模式启动，使用 [Netinstall](./docs/getting-started/installation-and-upgrade/netinstall/) 重新安装 RouterOS。**Netinstall 过程使用 MGMT/BOOT 以太网端口。** 有关使用 Netinstall 恢复工具的详情，请参阅 RouterOS 文档。

无论采用上述哪种方式，如果在设备通电之前按下按钮，系统都将加载备份 RouterBOOT 引导程序。若只想加载备份 RouterBOOT 而不进行重置，请在 LED 开始闪烁之前松开按钮。此功能适用于 RouterBOOT 调试和恢复。

## 安装 {#mounting}

该设备设计用于室内，可使用随附的机架安装件安装在机柜中，也可放置在桌面上。如果指定用途为机柜安装，请使用十字螺丝刀将机架挂耳安装到设备两侧：

![Rackmount ear attached to the side of the device with four screws](/img/27bf22aa32ecbced.webp)

- 将机架挂耳安装到设备两侧，并拧紧四颗螺钉将其固定到位，如右图所示；
- 将设备放入机柜并对齐孔位，使设备顺利装入；
- 拧紧螺钉将其固定到位。
该设备不具备防水保护。请在干燥、通风的环境中安装。使用 Cat6 网线。

## 随附部件 {#included-parts}

![Included parts: 48 V 0.95 A power adapter, rackmount bracket and fastening set](/img/13c8554043c2e142.webp)

## 操作系统支持 {#operating-system-support}

设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

### Federal Communication Commission Interference Statement

![FCC logo](/img/0097d5c5b96539f2.webp)

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限制。这些限制旨在为住宅安装提供合理的保护，防止有害干扰。

本设备会产生、使用并可能辐射射频能量，如果未按照说明进行安装和使用，可能会对无线电通信造成有害干扰。但是，不能保证在特定安装中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和打开设备来判断），建议用户尝试通过以下一项或多项措施来消除干扰：

- 调整接收天线的方向或位置。
- 增大设备与接收器之间的距离。
- 将设备连接到与接收器所连接电路不同的插座上。
- 咨询经销商或有经验的无线电/电视技术人员以寻求帮助。
FCC 警告：任何未经合规责任方明确批准的更改或修改都可能导致用户失去操作本设备的权限。

本设备符合 FCC 规则第 15 部分的规定。其运行须满足以下两个条件：(1) 本设备不得产生有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致非预期运行的干扰。

注意：本设备在测试时，外围设备使用了屏蔽电缆。为确保合规，本设备必须使用屏蔽电缆。

### 加拿大创新、科学与经济发展部 {#innovation-science-and-economic-development-canada}

本设备包含符合加拿大创新、科学与经济发展部免许可 RSS 标准的免许可发射器/接收器。其运行须满足以下两个条件：(1) 本设备不得产生干扰。(2) 本设备必须接受任何干扰，包括可能导致本设备非预期运行的干扰。

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes: 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

本 B 类数字设备符合加拿大 ICES-003 的要求。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

### UKCA marking

![UKCA mark](/img/387853c20d5a4c82.gif)

| **(EN) Technical Specifications / (DE) Technische Spezifikationen / (FR) Spécifications techniques / (IT) Specifiche tecniche / (ES) Especificaciones técnicas / (RU) Технические характеристики:** | | | | |
| --- | --- | --- | --- | --- |
| (EN) Product Power Input Options (DE) Produkt Stromquellen Optionen (FR) Options d'entrée d'alimentation du produit (IT) Opzioni di ingresso alimentazione del prodotto (ES) Opciones de entrada de energía del producto (RU) Варианты входной мощности продукта | (EN) DC Adapter Output Specification, (V/A) (DE) Ausgangsspezifikationen des Gleichstromadapters, (V/A) (FR) Spécifications de sortie de l'adaptateur de courant continu, (V/A) (IT) Specifiche di uscita dell'adattatore di corrente continua, (V/A) (ES) Especificaciones de salida del adaptador de corriente continua, (V/A) (RU) Выходные характеристики адаптера постоянного тока, (В/А) | (EN) IP class of the enclosure (DE) IP-Klasse des Gehäuses (FR) Classe IP du boîtier (IT) Classe IP della custodia (ES) Clase de IP del recinto (RU) Класс защиты корпуса IP | (EN) Operating Temperature (DE)Betriebstemperatur (FR) température de fonctionnement (IT) temperatura di esercizio (ES) Temperatura de funcionamiento (RU) Рабочая Температура | |
| Voltage, V | Current, A | | | |
| DC Jack (36 - 57 V DC) 2-pin terminal (36 - 57 V DC) | 48 | 0.9 | IP20 | ±0°..+60°C |

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。
