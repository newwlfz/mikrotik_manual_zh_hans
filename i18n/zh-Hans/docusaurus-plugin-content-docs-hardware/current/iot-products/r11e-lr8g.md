---
title: "R11e-LR8G"
slug: /r11e-lr8g
source: https://manual.mikrotik.com/hardware/r11e-lr8g
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T19:30:20.324Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/r11e-lr8g-bcf6bf714f70c7ec6186cd954670291d.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![R11e-LR8G](/img/b38508f74dc49f8c.jpg)

R11e-LR8G - LR mPCIe 网关模块。可集成到带 mPCIe 插槽的 RouterBOARD 产品中。需安装 LR 软件包才能在 RouterOS 中配置。

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，请了解电路相关的危险，并熟悉防止事故的标准做法。
- 本产品不带外壳，须由经过培训的合格人员安装到 MikroTik 主机设备中。安装说明请参阅所选 MikroTik 主机产品的《快速指南》。请勿尝试拆卸、维修或改装设备。
- 开始安装前，请仔细阅读安装说明。如果未使用正确的硬件和配置，或未遵循正确的操作步骤，可能会对人员造成危险并损坏系统。
- 本产品的最终处置应遵循所有国家法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 在将系统连接到电源之前，请阅读安装说明。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 请使此 mini PCIe 卡远离水、火、潮湿或高温环境。
- 客户有责任遵守当地国家的法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员进行安装。

**射频辐射暴露：** 本 MikroTik 设备符合欧盟针对非受控环境规定的辐射暴露限制。无论职业用户还是公众，本 MikroTik 设备在安装和操作时，与身体的距离不得小于 20 厘米。

## 规格 {#specifications}

低功耗，采用 mini PCIe 接口，用于远距离数据传输：

- 接口 – Mini-PCIe；
- 工作温度 -40 / +70；
- 支持 Class A 和 Class C；
- 频率 - 863-870MHz（EU）；
- 射频输出功率 - 863-870MHz，最高 27dBm（取决于地区，EU 限制为最高 14dBm）；
- *最大接收灵敏度 - 141 dB @ SF12，取决于所用天线；*
- *最大功耗 1.3 W；*
- GPS 接收器 U.FL 插槽（用于连接外部 GPS 天线）。支持 GPS（不支持 GLONASS、BeiDou、Galileo）。

## 在设备中安装模块 {#installing-the-module-in-your-device}

R11e-LR8G 用于专业用途。每张卡均采用 ESD 防护包装。操作电气设备时，请遵守以下安全注意事项：

- 拆箱和处理电子元件时，请使用腕部接地带，以避免静电放电（ESD）损坏；
- 拆箱后，请将卡放在防静电垫上；
- 安装时，确保没有会损坏或接触 PCB 板的物体；
- 可以使用 PCB 板上出厂时提供的螺丝孔，将卡安装到所需设备中；
*图片仅供参考，设备配置和 miniPCIe 卡的放置位置可能有所不同。*

- 在设备上找到 miniPCIe 插槽；
- 拧下两颗出厂时已安装的螺丝；

![R11e-LR2 module in the device with arrows at the two screws and the thermal pad](/img/201e1c747cc5cacc.webp)

![Thermal pad placed over the module on the board](/img/fa01a2e5438f417c.webp)

- 可以选择使用导热垫，将其放在卡下方；包装中不包含导热垫；
- 将模块安装到 miniPCIe 插槽，并用之前拆下的螺丝固定。拧紧力矩为 0,3 Nm。

![Installing the module on the board and the board in the case](/img/92b6604db87307db.webp)

## 连接天线 {#connecting-to-the-antenna}

如果设备没有内置天线，可以通过添加线缆接头连接外置天线，产品代码 — [ACSMAUFL](https://mikrotik.com/product/acsmaufl)。请在设备关闭时连接和断开天线！

将 LoRa 天线线缆连接到标有“RFIO”的接头上以使用 LoRa，将 GPS 天线线缆连接到标有“GPS”的接头上以使用 GPS：

![R11e-LR8G module with red arrows at the two antenna connectors](/img/6c286454f503a4a7.webp)

在户外安装时，请确保设备外壳防水且专为户外使用而设计。该设备的 IP 防护等级为 IP0。
*本设备的安装和配置应由具备相应资质的人员完成。*

## RouterOS 配置 {#configuration-for-routeros}

要设置 LR 的配置，请连接到设备，并使用 Web 浏览器、WinBox 或移动应用程序登录。按照以下两个简单步骤操作：
**第一步：**

- 登录后，默认会选中 Quick Set，请切换到屏幕右侧的 WebFig。如果通过移动应用程序进行配置，请在屏幕右侧点击齿轮符号以打开高级菜单。
- 在左侧菜单中找到并选择 “IoT>Lora” 部分。
- 在新打开的窗口中选择 Servers 选项卡。
- 点击 + 添加新的服务器配置。
- 将出现一个新窗口，你需要输入：
Name：（服务器名称）
Address：（服务器地址）
Up port：（对于 LoRa UDP，为 1700）
Down port：（对于 LoRa UDP，为 1700）

- 点击 OK 保存。
**第二步：**

- 在之前的窗口中选择 Device 选项卡。
- 双击或轻点该行以进行配置。
- 在下拉菜单中选择之前输入的网络。
- 点击 Enable 按钮以启用网关。
- 点击 OK 保存。
- 配置完成。

## 在其他设备中使用该模块 {#using-the-module-in-other-devices}

该模块可安装在 miniPCIe 转 USB 适配器上，并用于我们任何带有 USB 插槽且已安装 Lora 软件包的设备。

**要在其他设备中使用该模块，需要 Semtech 的 packet forwarder：** [packet_forwarder](https://github.com/Lora-net/packet_forwarder)

此警告仅适用于已预装在 MikroTik 网关设备（如 WAP LR8）中的 mPCIe 卡。此处需要注意，**引脚 39** 和 **引脚 41** 是必须连接的。如果要将该卡用于其他位置，请注意某些 USB 转 mPCIe 适配器未连接上述引脚，缺少这些引脚时 LoRa 卡将无法工作。有关更详细的**引脚定义**，请参阅下文对应章节。

## Pinout

![R11e-LR8G module pinout of connector J300 with pin numbers and signal names](/img/6df4c73924b16c0d.webp)

## 框图 {#block-diagram}

![R11e-LR8G block diagram with the miniPCIe interface, processors, transceivers and DC/DC](/img/584644264f82120d.webp)

## 操作系统支持 {#operating-system-support}

该模块支持 RouterOS 软件版本 v7。其他操作系统尚未经过测试。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。
