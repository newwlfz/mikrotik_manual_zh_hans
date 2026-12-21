---
title: "无线"
description: "本节介绍 MikroTik RouterOS 的无线配置，涵盖针对不同 CPU 类型和频段（2.4GHz、5GHz、60GHz）的软件包选择、家庭接入点与工业链路的应用场景，以及客户端数量和覆盖范围优化等注意事项。"
tags:
  - 'wireless'
source: https://manual.mikrotik.com/docs/7.25/wireless
captured_at: '2026-12-12T06:33:11.813Z'
sidebar_label: "无线"
translated_at: "2026-12-17T10:51:50.529Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

本节将介绍 802.11 无线协议的配置以及最佳使用示例。

路由器的无线功能可以显著提升家庭或办公网络的可用性，也可为工业环境提供解决方案。对于经验不足的用户而言，选择合适的设备进行设置可能并非易事。本指南旨在解释各项参数，并提供一种思路，帮助您在众多 MikroTik 路由器中做出选择而不致迷失方向。

### 哪一节适用于我的设备？ {#which-section-is-for-my-device}

MikroTik 无线设备分为多个产品系列，每个系列均通过特定的 RouterOS 菜单进行配置。请在下方找到您的设备，然后跳转到相应章节：

| Product family | RouterOS menu | Driver package |
| :-- | :-- | :-- |
| [Wi-Fi 6 / 7 (802.11 ax/be)](/docs/wifi) | `/interface/wifi` | `wifi-qcom`, `wifi-qcom-be`, `wifi-mediatek` |
| [Wi-Fi 5 (802.11ac)](/docs/wireless/wifi-ac) | `/interface/wifi` *or* `/interface/wireless` | `wifi-qcom-ac` *or* `wireless` |
| [802.11 a/b/g/n](/docs/wireless/abgn) | `/interface/wireless` | `wireless` |
| [60 GHz (W60G)](/docs/w60g) | `/interface/w60g` *or* `/interface/wifi` | `wireless` |

802.11ac 设备是唯一可以选择菜单的设备，具体选择方法请参阅 [Wi-Fi 5 (802.11ac)](/docs/wireless/wifi-ac) 章节。下文的软件包表格对此提供了更详细的说明。

:::tip[不确定您的设备属于哪个产品系列？]
无线标准通常体现在型号名称中。例如，**wAP ax** 和 **hAP ax³** 是 802.11ax (Wi-Fi 6)，**hAP be lite** 是 802.11be (Wi-Fi 7)，**hAP ac²** 和 **wAP ac** 是 802.11ac (Wi-Fi 5)，而 Cube **60Pro** 是 60 GHz (W60G) 设备。
:::

### RouterOS 软件包类型 {#routeros-package-type}

某些 MikroTik 设备可根据所需功能和设备类型，在两类无线 NPK 软件包（即无线驱动程序）之间进行选择。更多详细信息请参阅相应的文档章节。CAPsMAN 功能包含在 routeros 捆绑软件包中，无论 CPU 架构如何，也不依赖无线驱动程序，也就是说，可以在任何型号上运行 CAPsMAN。

简要说明：

- CAPsMAN 可在任何 MikroTik 设备上运行。在大多数情况下，可以同时运行新版和旧版 CAPsMAN（在 AX 路由器上同时运行两者时，无法使用内置网卡）。
- MIPS 类型设备无法选择驱动程序，仅支持旧版驱动程序。
- 配备 ARM CPU 的 802.11AC 无线设备可以选择无线驱动程序：wireless.npk 或 wifi-qcom-ac.npk。

下表可帮助你在这种情况下进行选择：

#### 旧款 802.11ac ARM CPU 设备\* {#old-80211ac-arm-cpu-devices}

| **功能** | **所需软件包** | **备注** |
| :-- | :-- | :-- |
| 新驱动（WPA3、快速漫游） | routeros + wifi-qcom-ac |  |
| 旧版驱动（Nstreme、Nv2） | routeros + wireless |  |
|  |  |  |
| 新 Capsman 与自有真实接口 | routeros + wifi-qcom-ac | *内置网卡可与新驱动配合工作* |
| 仅作控制器的全新 Capsman | routeros | *完全不使用内置网卡* |
| 旧版 Capsman | routeros + wireless | *实际上旧版 = 双驱动。内置网卡将使用旧版驱动工作* |
| 同时运行两个 Capsman | routeros + wireless | *内置网卡只能使用旧版驱动工作* |

***\* wifi-qcom-ac**：Audience、Audience LTE kit、Chateau（D53 的所有型号）、hAP ac<sup>2</sup>、hAP ac<sup>3</sup>、cAP ac、cAP XL ac、LDF 5 ac、LHG XL 5 ac、LHG XL 52 ac、NetMetal ac<sup>2</sup>、mANTBox 52 15s、wAP ac（RBwAPG-5HacD2HnD）、SXTsq 5 ac*

#### 新款 802.11ax 设备 {#new-80211ax-devices}

| **功能** | **所需软件包** | **备注** |
| :-- | :-- | :-- |
| 新驱动程序（WPA3、快速漫游） | routeros + wifi-qcom |  |
| 旧版驱动程序（Nstreme、Nv2） | - | *不可行* |
|  |  |  |
| 新版 Capsman 加自有实际接口 | routeros + wifi-qcom | *内置网卡可在新驱动下工作* |
| 新版 Capsman 仅作控制器 | routeros | *完全不使用内置网卡* |
| 旧版 Capsman | routeros + wireless | *实际上，旧版 = 双重。会失去内置网卡* |
| 同时运行两个 Capsman | routeros + wireless | *会失去内置网卡* |

### Frequencies

MikroTik 提供的路由器，其接口覆盖 3 个频段：2.4GHz、5GHz 和 60GHz。每个频段各有优势与适用场景。

#### 2.4GHz

2.4GHz 频段如今因过度使用而被视为传统频段，但它仍是支持范围最广的频段。如果你的无线客户端是手机、笔记本电脑或其他设备，它极有可能支持该频段。甚至 IoT 设备也常常支持 2.4GHz 频段。由于频率较低，2.4GHz 频段更能克服障碍物，因此覆盖范围比 5GHz 设备更大，但通常吞吐量（上网速度）也更小。此外，它还容易受到其他 2.4GHz 无线设备的严重干扰（噪声），因为几乎每个家用接入点都支持 2.4GHz 频段，而且它穿墙和大距离传输的表现也不错；同时，可选频率更少（3 个互不重叠）。如果你周围邻居很多（公寓、共享办公楼），2.4GHz 频段很可能已经饱和，性能也会下降。该频段也可用于工业链路。

#### 5GHz

通常，新款的手机和笔记本电脑也支持 5GHz 频段。如果你的客户端设备和路由器支持 802.11ac（有时简称为“ac”），速度将比 2.4GHz 频段更快。5GHz 频段可选频率更多，但覆盖范围通常比 2.4GHz 频段更小。如果你有较新的客户端设备，网络将从 ac 路由器中获益。由于频率范围大，5GHz 频段也常用于工业链路。

#### 60GHz

目前，支持 60GHz 频段的客户端设备（手机、笔记本电脑）非常少。不过，该频段为工业链路提供了前沿解决方案。例如，如果两个点必须在最远 1500 米的距离上连接，则可获得 1 Gbps 全双工链路。例如，MikroTik 有一款产品名为 *Wireless Wire*，因为它提供与 1Gbps 有线连接相同的速度，但建立链路需要无遮挡的视距。

---

### 使用场景 {#use-case}

MikroTik 设备上的 RouterOS 软件提供广泛且一致的配置能力。RouterOS 软件让您可以多种方式使用 MikroTik 设备，例如，如有需要，“家庭接入点”设备可以轻松重新配置为客户端，或在需要时组成点对点链路。“家庭 AP”只是默认配置，但可以更改为您想要的任何配置。话虽如此，最好按硬件的预期用途使用硬件。

#### 面向手机和笔记本电脑的家庭 AP {#home-ap-for-phones-and-laptops}

在为你的设置确定最优方案之前，应先回答以下问题：要连接多少客户端、需要覆盖多大范围，以及希望达到多高速度。

#### 客户端数量 {#client-count}

连接的客户端越多，延迟越高，吞吐量越低。为达到峰值性能，建议每个接口接入 20-50 个客户端；视具体条件而定，客户端数量最多可达到 100 个并仍能稳定工作。如果客户端需要高吞吐量，或数据流量具有时间敏感性，建议为每个接入点规划较少的客户端。通常，选择更简单的接入点但更密集地部署它们会更有益。

#### Range

无线连接的覆盖范围取决于多种条件，其中包括天线增益、路由器和客户端设备的发射功率、其他设备的干扰、障碍物（墙壁、金属物体）以及路由器的摆放位置。需要注意的一个重要因素是，所有涉及的设备都会影响可达到的距离；也就是说，无论你的 AP 多强、多灵敏，小型手机仍会受到自身发射功率和灵敏度的限制。如果客户端设备是手机，单个设备无法覆盖较大区域。通常只能覆盖几百米，要覆盖更大区域则需要更多 AP 设备。

- **天线增益**以 dBi 为单位测量，决定波束的窄度。0 dBi（实际上不可能）的辐射方向图呈球形；1.5 dBi - 5 dBi 几乎向各个方向均匀辐射，但存在一些凹陷和侧面，信号在这些位置更强。> 9 dBi 具有明显的定向辐射方向图。天线增益更高的天线，如果位置摆放得当，将在所需方向上覆盖更远。
- **发射功率**以 dBm 或 mW 为单位测量，决定无线接口发出的信号强度。移动设备通常发射功率较低，以节省电量。例如，即使手机报告接收信号强度良好，路由器也可能从手机收到较弱的信号。

- 来自其他设备的**干扰**会抬高噪声底，路由器更难从噪声中区分信号，因此信号必须更强，客户端也必须更靠近接入点。同一频率上的接入点占用相同的空口时间，会降低吞吐量并增加延迟。

- 某些**物体**会削弱（衰减）信号强度，另一些则会反射信号。在建筑物中，通常需要考虑墙壁及其厚度、地板和天花板、金属物体。玻璃和木材也会衰减信号。

- 接入点的**位置**也会影响覆盖范围。接入点不应被金属物体或表面遮挡，以便信号有空间传播。

#### Speed

如果速度很重要，则应选择支持 802.11 ac 的 5GHz 无线路由器。

### 连接其他无线天线（CPE 到 AP）{#for-other-wireless-antennas-to-connect-cpe-to-ap}

经常需要连接两个或多个点，例如连接园区内的建筑、将客户端家庭接入网络，或建立长距离链路。MikroTik 在这些场景中同样提供解决方案。选择设备时，必须了解距离、需要连接两个点（点对点 - PtP）还是多个点（点对多点 - PtMP），以及所需的速率。

#### Distance

由于这些场景涉及定向天线和较远距离，必须牢记对准和视距至关重要。对于 1500 米以内的小距离，建议使用 60 GHz 设备，可获得稳定性和出色的速度。在小距离场景中，使用天线增益较小的 2.4 GHz 或 5 GHz 设备也完全够用，尽管速度不及 60 GHz 设备。对于更长的链路，应考虑天线增益和发射功率。更高的信号强度可支持更高的数据速率，即更高的吞吐量。请明智地选择频率，以避免与其他无线链路产生干扰。请注意，在城市中，即使位于屋顶之上，也常常受到邻近 2.4 GHz 和 5 GHz 链路的干扰。

#### PtP 或 PtMP {#ptp-or-ptmp}

PtP 和 PtMP 链路在某些方面有所不同。对于 PtMP，你很可能需要波束更宽的天线，也称为扇形天线。这种天线覆盖的角度更大，但增益也更低，因此传输距离更短。此外，在 PtMP 中，接入点必须至少拥有 license level 4 的 RouterOS 软件许可证。连接到接入点的客户端或设备以及 PtP 链路中的设备可以拥有 license level 3 和更窄的波束宽度。

#### Speed

对于短距离链路中的更高速率，你必须选择 60 GHz 设备；对于更长距离，则选择 5GHz ac 设备。

---

#### Note

要控制大型接入点网络，可以使用 CAPsMAN —— 一个可以从一处配置众多接入点的控制器。请使用与设备菜单相匹配的控制器：对于 `/interface/wifi` 设备（`wifi-qcom` / `wifi-qcom-ac`），使用 [WiFi CAPsMAN](/docs/wifi/capsman)；对于旧版 `/interface/wireless` 设备，使用 [CAPsMAN](/docs/wireless/abgn/capsman)。要控制数百个接入点，我们建议使用 CCR 系列设备。要控制数千个接入点，你可以尝试使用 CHR 或 x86 机器。
