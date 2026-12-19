---
title: "R11e-LR9G"
slug: /r11e-lr9g
source: https://manual.mikrotik.com/hardware/r11e-lr9g
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T19:30:20.324Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/r11e-lr9g-53967cbc5df54a2266a0515317a062b3.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![R11e-LR9G](/img/271bd67e61e17ec9.jpg)

R11e-LR9G - LR mPCIe 网关模块。可集成到带 mPCIe 插槽的 RouterBOARD 产品中。需安装 LR 软件包才能在 RouterOS 中配置。

## 安全警告 {#safety-warnings}

- 在处理任何设备之前，请了解与电路相关的危险，并熟悉防止事故的标准做法。
- 本产品不含外壳，设计为由经过培训且具备资质的人员安装到 MikroTik 主机设备中。安装说明请参阅所选 MikroTik 主机产品的快速指南。请勿尝试拆卸、维修或改装该设备。
- 开始安装前，请仔细阅读安装说明。使用错误的硬件和配置，或未遵循正确程序，可能导致人员面临危险并损坏系统。
- 本产品的最终处置应按照所有国家法律和法规进行。
- 设备的安装必须符合当地和国家电气规范。
- 将系统连接到电源之前，请阅读安装说明。
- 因设备使用不当，无法保证不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 请使此 mini PCIe 卡远离水、火、潮湿或高温环境。
- 客户有责任遵守当地国家法规，包括在合法频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员进行安装。

**射频辐射暴露：** 本 MikroTik 设备符合欧盟针对非受控环境规定的辐射暴露限制。无论职业用户还是公众，本 MikroTik 设备在安装和操作时，与身体的距离不得小于 20 厘米。

## 规格 {#specifications}

低功耗，带 mini PCIe 接口，用于远距离数据传输：

- 接口 – Mini-PCIe；
- 工作温度 -40 / +70；
- 支持 Class A 和 C；
- 频率 - 902-928MHz (US)；
- 射频输出功率 - 902-928MHz (US) 最高 27dBm；
- *最大接收灵敏度 - 141 dB @ SF12，取决于所用天线；*
- *最大功耗 1.3 W。*
- GPS 接收器 U.FL 插槽（用于连接外置 GPS 天线）。支持 GPS（不支持 GLONASS、BeiDou、Galileo）。

## 在设备中安装模块 {#installing-the-module-in-your-device}

R11e-LR9G 供专业用途使用。每张卡均采用 ESD 防护包装。处理电气设备时，请遵守以下安全注意事项：

- 拆包和处理电气组件时，请使用防静电腕带，以避免静电放电（ESD）损坏；
- 拆包后，请将卡放置在防静电垫上；
- 安装时，请确保没有可能损坏或接触 PCB 板的物体；
- 可使用 PCB 板上出厂提供的螺丝孔，将卡安装到所需设备中；
*图片仅供参考，设备配置和 miniPCIe 卡的安装位置可能有所不同。*

- 找到设备上的 miniPCIe 插槽；
- 拧下两颗出厂时固定的螺丝；

![R11e-LR2 module in the device with arrows at the two screws and the thermal pad](/img/201e1c747cc5cacc.webp)

![Thermal pad placed over the module on the board](/img/fa01a2e5438f417c.webp)

- 可选：将导热垫放在卡下方使用，导热垫不包含在包装内；
- 将模块安装到 miniPCIe 插槽，并用之前拆下的螺丝固定。拧紧力矩为 0,3 Nm。

![Installing the module on the board and the board in the case](/img/92b6604db87307db.webp)

## 连接天线 {#connecting-to-the-antenna}

如果你的设备没有内置天线，可以通过添加线缆接头连接外置天线，产品代码 — [ACSMAUFL](https://mikrotik.com/product/acsmaufl)。请在设备关闭时连接和断开天线！

使用 LoRa 时，将 LoRa 天线线缆连接到标有 “RFIO” 的连接器；使用 GPS 时，将 GPS 天线线缆连接到标有 “GPS” 的连接器：

![R11e-LR8G module with red arrows at the two antenna connectors](/img/6c286454f503a4a7.webp)

室外安装时，请确保设备外壳防水，并且专为户外使用而设计。本设备的 IP 防护等级为 IP0。
*本设备的安装和配置应由具备资质的人员完成。*

## RouterOS 配置 {#configuration-for-routeros}

要为 Lora 设置配置，请连接到设备，并使用网页浏览器、WinBox 或移动应用程序登录。按以下两个简单步骤操作：
**第一步：**

- 登录后，系统将选中 Quick Set，请切换到屏幕右侧的 WebFig。如果通过移动应用程序进行配置，则点击屏幕右侧的齿轮图标以打开高级菜单。
- 在左侧菜单中找到并选择“IoT>Lora”部分。
- 在新打开的窗口中选择 Servers 选项卡。
- 点击 + 添加新的服务器配置。
- 将出现一个新窗口，需要输入：
Name：（服务器名称）
Address：（服务器地址）
Up port：（对于 LoRa UDP，为 1700）
Down port：（对于 LoRa UDP，为 1700）

- 点击 OK 保存。
**第二步：**

- 在之前的窗口中选择 Device 选项卡。
- 双击或轻触该行以进行配置。
- 在下拉菜单中选择之前输入的网络。
- 点击 Enable 按钮以启用网关。
- 点击 OK 保存。
- 配置完成。

## 在其他设备上使用该模块 {#using-the-module-in-other-devices}

该模块可安装在 miniPCIe 转 USB 适配器上，并用于任何带 USB 插槽且已安装 Lora 软件包的设备。

**要在其他设备上使用该模块，需要 Semtech 的 packet forwarder：** [packet_forwarder](https://github.com/Lora-net/packet_forwarder)

此警告仅适用于已预装在 MikroTik 网关设备（如 WAP LR9）中的 mPCIe 卡。此处需要重点注意，使用 **pins 39** 和 **41** 是必需的。如果要在其他位置使用该卡，请注意某些 USB 转 mPCIe 适配器未连接上述引脚，缺少这些引脚时 LoRa 卡将无法工作。有关更详细的 **pinout**，请参阅下面的章节。

## Pinout

![R11e-LR8G module pinout of connector J300 with pin numbers and signal names](/img/6df4c73924b16c0d.webp)

## 框图 {#block-diagram}

![R11e-LR8G block diagram with the miniPCIe interface, processors, transceivers and DC/DC](/img/584644264f82120d.webp)

## 操作系统支持 {#operating-system-support}

该模块支持 RouterOS 软件版本 v7。其他操作系统尚未经过测试。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。
