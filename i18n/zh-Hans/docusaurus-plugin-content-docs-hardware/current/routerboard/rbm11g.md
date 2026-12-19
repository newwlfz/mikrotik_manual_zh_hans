---
title: "RBM11G"
slug: /rbm11g
source: https://manual.mikrotik.com/hardware/rbm11g
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T21:27:17.997Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![RBM11G](/img/90ba1c400fce0f3e.webp)

## [RBM11G](https://mikrotik.com/product/m11g)

带千兆以太网端口和 miniPCIe 插槽的 OEM 板，可用于安装 802.11 无线网卡或 3G/LTE 调制解调器。完整规格和宣传册请参阅 [RBM11G 产品页面](https://mikrotik.com/product/m11g)。

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，应了解与电路相关的危险，并熟悉防止事故的常规做法。
- 本产品的最终处置应按照所有国家和地区的法律法规进行。
- 在任意墙面安装接入点的所有安装方法均须获得当地管辖部门的认可。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计用于室外立杆安装，但也可在室内安装。开始安装前请仔细阅读安装说明。未使用正确的硬件和配置或未遵循正确的操作步骤，可能对人员造成危险情况并损坏系统。
- 仅使用制造商批准且可在本产品原包装中找到的电源和配件。
- 在将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 如果设备发生故障，请断开其电源。最快的方法是从电源插座上拔下电源插头。
- 客户有责任遵守当地国家/地区的法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。

## 首次使用 {#first-use}

- 插入 miniPCIe 卡（不随附）。
- （可选）将设备安装到外壳中。
- 将天线线缆连接到 miniPCIe 卡，并将网线连接到千兆以太网端口。
- 插上电源线以开启设备。
- 使用 WinBox 连接到设备，默认 IP 地址为 192.168.88.1，用户名为 `admin`，密码为空（对于某些型号，请查看贴纸上的用户密码和无线密码）。

## 安装 {#mounting}

M11G 路由器供专业用途使用。每台设备均采用 ESD 防护包装。处理电气设备时，请遵守以下安全注意事项：

- 在拆包和操作电气组件时，请使用接地腕带，以避免静电放电（ESD）损坏。
- 拆包后，将路由器放置在防静电垫上。
- 安装设备时，确保没有可能损坏或接触 PCB 板的物体。
- 注意，ETH 和 DC 插孔伸出 PCB 板边缘。
可使用 PCB 板上出厂提供的四个孔将设备安装到所需位置，这些孔位于设备两侧。

## MiniPCIe slot

安装 miniPCIe 模块应由具备资质的人员完成，操作电气设备时请遵守安全注意事项：

- 将设备放置在防静电垫上。
- 找到 miniPCIe 插槽并卸下出厂时安装的两颗螺丝。
- 将随附的厚导热垫贴到卡上，然后将卡安装到 miniPCIe 插槽中，使导热垫位于 PCB 和卡之间。
- 使用此前卸下的两颗螺丝将卡固定到位。
- 将灰色 uFL 连接器连接到调制解调器的 MAIN 天线连接器，将黑色线缆连接到辅助（或 AUX）连接器。
- 在卡的顶部贴上较薄的导热垫。
- 将设备安装到所需位置。
安装设备后，将移动运营商的 SIM 卡滑入 SIM 插槽，芯片朝下。该插槽支持 miniSIM（2FF）。

## 供电 {#powering}

设备支持以下供电方式：

- 无源 10-30 V PoE 接入以太网端口。较高电压用于补偿长线缆上的功率损耗。建议至少 18 V。
- 电源插孔直接输入 10-30 V。
最大功耗为 11 W。

## 启动过程 {#booting-process}

RouterOS 是所有 RouterBOARD 路由器的操作系统。请参阅文档：https://mt.lv/help 除以太网端口上的 IP 地址外，该设备未进行预配置。必须根据上方链接的文档手册应用其他配置。
首次连接必须通过以太网线进行，使用 MikroTik WinBox 实用程序。应使用 WinBox 连接到默认 IP 地址 192.168.88.1，用户名为 `admin`，密码为空。
如果希望从网络启动设备，例如使用 MikroTik Netinstall，请在启动设备时按住复位按钮，直到 LED 灯熄灭，设备将开始查找 Netinstall 服务器。
如果 IP 连接不可用，也可以使用 WinBox 实用程序连接到设备的 MAC 地址。更多信息请参阅文档。

## 扩展槽和端口 {#extension-slots-and-ports}

- 1 个千兆以太网端口（支持 Auto MDI/X，因此可使用直通或交叉网线连接其他网络设备）。该以太网端口可从无源 PoE 注入器接受 10-30 V DC 供电。
- 1 个 miniPCIe 插槽，可用于安装 802.11 无线网卡或 3G/LTE 调制解调器。提供 SIM 插槽，供 miniPCIe 3G/LTE 调制解调器使用，未安装调制解调器时不具备功能。

## 规格 {#specifications}

| Parameters | Description |
| --- | --- |
| **Product Code** | RBM11G |
| **Architecture** | MMIPS |
| **CPU** | MT7621A, 2 core, 880 MHz |
| **RAM** | 256 MB |
| **Storage** | 16 MB, FLASH |
| **Operating System** | RouterOS (license level 4) |
| **10/100/1000 Ethernet ports** | 1 |
| **SIM slots** | 1 × Mini SIM |
| **miniPCIe slots** | 1 |
| **Number of DC inputs** | 2 (DC jack, PoE-in) |
| **PoE-in** | Passive PoE, 10-30 V |
| **DC jack input voltage** | 10-30 V |
| **Max power consumption** | 11 W |
| **Cooling type** | Passive |
| **Dimensions** | 105 × 110 mm |
| **Operating temperature** | -40 °C to +70 °C |
| **MTBF** | Approximately 100,000 hours at 25 °C |
| **Certification** | CE, EAC, ROHS |

有关该产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/m11g

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 开机时按住此按钮，直到 LED 开始闪烁，然后松开按钮以重置 RouterOS 配置（总计 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开即可开启 CAP 模式（总计 10 秒）。
- 继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（总计 15 秒）。
无论使用上述哪种选项，如果在设备通电前按下按钮，系统都将加载备份 RouterBOOT 引导程序。适用于 RouterBOOT 调试和恢复。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## MikroTik 移动应用 {#mikrotik-mobile-app}

![Download on the App Store](/img/25f50553ffd86eaf.webp)

![MikroTik mobile app icon](/img/8d294e5cd375c591.webp)

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备会产生、使用并可能辐射射频能量，如果未按说明安装和使用，可能会对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和开启设备来判断），建议用户尝试采取以下措施之一来纠正干扰：

- 重新调整或移动接收天线。
- 增加设备与接收器之间的间隔。
- 将设备连接到与接收器所接电路不同的插座上。
- 咨询经销商或有经验的无线电/电视技术人员以获取帮助。
**FCC Caution**：任何未经合规责任方明确批准的更改或修改都可能使用户丧失操作该设备的权限。
本设备符合 FCC 规则第 15 部分的规定。操作须满足以下两个条件：(1) 本设备不得产生有害干扰；(2) 本设备必须接受接收到的任何干扰，包括可能导致非预期操作的干扰。
注意：本机已使用带屏蔽的线缆对外围设备进行测试。使用本机时必须使用屏蔽线缆以确保合规。

## Innovation, Science and Economic Development Canada

本设备符合加拿大工业部免许可 RSS 标准。其运行须满足以下两个条件：（1）本设备不得造成干扰；（2）本设备必须接受任何干扰，包括可能导致本设备工作异常的干扰。
本设备符合加拿大工业部适用于免许可无线电设备的 CNR 标准。其运行须满足以下两个条件：（1）本设备不得产生干扰；（2）本设备用户必须接受其所受到的任何无线电干扰，即使该干扰可能影响本设备的正常运行。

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

制造商：MikroTikls SIA，Brivibas gatve 214i，Riga，Latvia，LV-1039。

欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products
