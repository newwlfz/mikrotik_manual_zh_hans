---
title: "R11e-LR9"
slug: /r11e-lr9
source: https://manual.mikrotik.com/hardware/r11e-lr9
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T19:30:20.324Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/r11e-lr9-43501007f1481be9eb0a4d0e5cd6fec0.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![R11e-LR9](/img/154687456007685e.webp)

R11e-LR9：LR mPCIe 网关模块。可集成到带 mPCIe 插槽的 RouterBOARD 产品中。需安装 Lora 软件包才能在 RouterOS 中配置。

## 安全警告 {#safety-warnings}

- 在进行任何设备操作前，请了解与电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵守所有国家法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 将系统连接到电源前，请阅读安装说明。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 29 厘米。

## 规格 {#specifications}

低功耗，配备 mini PCIe 接口，用于远距离数据传输：

- 接口 – Mini-PCIe；
- 工作温度 -40 / +70；
- 支持 Class A 和 Class C；
- 频率 - 902-928MHz（US）；
- 射频输出功率 - 902-928MHz（US）@ 20dBm；
- *最大接收灵敏度 - 137 dB @ SF12，取决于所使用的天线；*
- *最大功耗 2 W。*

## 在设备中安装模块 {#installing-the-module-in-your-device}

R11e-LR9 供专业使用。每张卡均采用 ESD 防护包装。处理电气设备时，请遵守以下安全预防措施：

- 拆包和操作电子元件时，请使用腕部接地带，以避免静电放电（ESD）损坏；
- 拆包后，请将板卡放置在防静电垫上；
- 安装时，请确保没有可能损坏或接触 PCB 板的物体；
- 可使用 PCB 板上出厂提供的螺孔，将板卡安装到所需的设备中；
*图片仅用于说明，设备配置和 miniPCIe 卡的放置位置可能有所不同。*

- 找到设备上的 miniPCIe 插槽；
- 拧下两颗出厂固定的螺丝；

![R11e-LR2 module in the device with arrows at the two screws and the thermal pad](/img/201e1c747cc5cacc.webp)

![Thermal pad placed over the module on the board](/img/fa01a2e5438f417c.webp)

- 可选择使用导热垫，将其放置在板卡下方；导热垫不包含在包装中；
- 将模块安装到 miniPCIe 插槽中，并用之前拆下的螺丝固定。拧紧扭矩为 0,3 Nm。

![Installing the module on the board and the board in the case](/img/92b6604db87307db.webp)

## 连接天线 {#connecting-to-the-antenna}

如果设备没有内置天线，可以通过添加线缆接头连接外部天线，产品代码 — [ACSMAUFL](https://mikrotik.com/product/acsmaufl)。请在设备关闭时连接和断开天线！

![R11e-LR9 module with an arrow at the antenna connector](/img/3d8604c8a69b38c9.webp)

- 将天线线缆连接到模块上的接头：

在户外安装时，请确保设备外壳防水且专为户外使用而设计。该设备的 IP 防护等级为 IP0。
*本设备的安装和配置应由具备资质的人员完成。*

## RouterOS 配置 {#configuration-for-routeros}

要设置 Lora 的配置，请连接到设备，并使用 Web 浏览器、WinBox 或移动应用程序登录。按以下两个简单步骤操作：
**第一步：**

- 登录后，将选中 Quick Set，请切换到屏幕右侧的 WebFig。如果通过移动应用程序进行配置，则单击屏幕右侧的齿轮符号以打开高级菜单。
- 在左侧菜单中找到并选择“Lora”选项。
- 在新打开的窗口中，选择“Servers”选项卡。
- 单击 + 添加 Lora 服务器配置。
- 将出现一个新窗口，你需要输入：
Name：（服务器名称）
Address：（服务器地址）
Up port：（通常为 1700）
Down port：（通常为 1700）

- 单击 OK 保存。
**第二步：**

- 在上一个窗口中选择 Device 选项卡。
- 双击或点击要配置的行。
- 在下拉菜单中选择之前输入的 network。
- 单击 Enable 按钮以启用网关。
- 单击 OK 保存。
- 配置完成。

## 在其他设备中使用该模块 {#using-the-module-in-other-devices}

可以将该模块安装在 miniPCIe 转 USB 适配器上，并在任何具有 USB 插槽且已安装 Lora 软件包的设备中使用。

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

## Federal Communication Commission Interference Statement

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备会产生、使用并可能辐射射频能量，如果未按说明安装和使用，可能会对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和开启设备来判断），建议用户尝试采取以下措施之一来纠正干扰：

- 调整接收天线的方向或位置。
- 增大设备与接收机之间的距离。
- 将设备连接到与接收机所连电路不同的插座上。
- 咨询经销商或有经验的无线电/电视技术人员以获取帮助。
**FCC 警示：** 任何未经合规责任方明确批准的更改或修改，都可能使用户丧失操作本设备的权限。
本设备符合 FCC 规则第 15 部分。其操作须满足以下两个条件：（1）本设备不得造成有害干扰；（2）本设备必须接受所接收的任何干扰，包括可能导致意外操作的干扰。本设备及其天线不得与任何其他天线或发射器共址放置或结合使用。

**重要：射频辐射暴露。**

天线与职业用户之间必须保持 0.29m 的最小距离，与普通公众之间必须保持 0.64m 的最小距离。在此配置下，可满足 FCC 针对人口/非受控环境规定的辐射暴露限值。

**天线安装警告**

安装人员有责任确保在美国（或适用 FCC 规则的地区）使用授权天线时，仅使用经本产品认证的天线。根据 FCC 规则 CFR47 第 15.204 节的规定，明确禁止使用任何未经本产品认证的天线。安装人员应根据所在国家/地区的法规以及天线类型，配置天线的输出功率级别。

## OEM statement

本模块仅用于 OEM 安装。因此，OEM 集成商有责任确保终端用户不会获得关于拆卸、安装或修改模块的手册说明。本模块仅限于移动或固定应用中的安装。OEM 集成商可以使用增益等于或低于本文档列表中所列增益的同类天线（有关此主题的更多信息，请参阅 47 CFR 第 15.204(c)(4) 段）。MikroTik OEM 射频模块符合 FCC 规则和法规第 15 部分的要求。
授权方将向主机
制造商提供指导，以确保符合第 15 部分 B 子部分的要求。
OEM 模块已获得 FCC 认证，可与其他产品一起使用而无需进一步认证（依据 FCC 第 2.1091 节）。对于其他工作配置（包括便携式配置，涉及 47CFR 第 2.1093 段）以及不同的天线配置，需要单独批准。OEM 必须遵守所有 47CFR 标签说明和成品要求。
未经 MikroTik 明确批准的任何更改或修改都可能使 OEM 安装或操作设备的权限失效。OEM 必须测试其最终产品，以符合无意辐射器的要求（FCC 第 15.107 和 15.109 节），然后才能声明其最终产品符合 FCC 规则第 15 部分。
**警告：** OEM 必须确保满足 FCC 标签要求。这包括在 OEM 外壳外部清晰可见的标签，标明适用于本产品的相应 MikroTik OEM 射频模块 FCC 标识符，以及下文列出的任何其他所需的 FCC 声明。
本封闭设备符合 FCC 规则和法规 47CFR 第 15 C 段的要求。操作受以下两个条件约束：(1) 本设备不得产生有害干扰，且 (2) 本设备必须接受任何接收到的干扰，包括可能导致意外操作的干扰。
标签和文字信息的字号应足够大，以便于清晰辨认，并与设备及标签的尺寸相称。
**警告：** 本设备已使用 MMCX 连接器和下表中列出的天线进行测试。集成到 OEM 产品中时，这些固定天线需要专业安装。防止终端用户将其更换为不合规的天线。
可以使用与上述类型相同且增益更低的天线，以符合认证要求。

## Innovation, Science and Economic Development Canada

This device complies with Industry Canada licence-exempt RSS standard(s). Operation is subject to the following two conditions: (1) this device may not cause interference, and (2) this device must accept any interference, including interference that may cause undesired operation of the device.
Le présent appareil est conforme aux CNR d'Industrie Canada applicables aux appareils radio exempts de licence. L'exploitation est autorisée aux deux conditions suivantes : (1) l'appareil ne doit pas produire de brouillage, et (2) l'utilisateur de l'appareil doit accepter tout brouillage radioélectrique subi, mźme si le brouillage est susceptible d'en compromettre le fonctionnement.

This Class B digital apparatus complies with Canadian ICES-003.

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

## LE-LAN device restriction

LE-LAN devices are restricted to indoor operation only in the band 5150-5250 MHz. However, original equipment manufacturer (OEM) devices, which are installed in vehicles by vehicles manufacturers, are permitted;
Users should also be advised that high-power radars are allocated as primary users (i.e. priority users) of the bands 5250-5350 MHz and 5650-5850 MHz and that these radars could cause interference and/or damage to LE-LAN devices.
les dispositifs fonctionnant dans la bande de 5 150 ą 5 250 MHz sont réservés uniquement pour une utilisation ą l'intérieur afin de réduire les risques de brouillage préjudiciable aux systčmes de satellites mobiles utilisant les mźmes canaux
Les utilisateurs devraient aussi źtre avisés, d'une part, que les utilisateurs de radars de haute puissance sont désignés utilisateurs principaux (c.-ą-d., qu'ils ont la priorité) des bandes de 5 250 ą 5 350 MHz et de 5 650 ą 5 850 MHz et, d'autre part, que ces radars pourraient causer du brouillage et/ou des dommages aux dispositifs de RL-EL
This radio transmitter (identify the device by certification number or model number if Category II) has been approved by Industry Canada to operate with the antenna types listed below with the maximum permissible gain indicated. Antenna types not included in this list, having a gain greater than the maximum gain indicated for that type, are strictly prohibited for use with this device.
