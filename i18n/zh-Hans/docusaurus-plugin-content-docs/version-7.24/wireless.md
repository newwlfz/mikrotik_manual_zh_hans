---
title: "Wireless"
description: 'This section introduces MikroTik RouterOS wireless configuration, covering package selection for different CPU types and frequency bands (2.4GHz, 5GHz, 60GHz), use cases for home access points and industrial links, and considerations like client count and range optimization.'
tags:
  - 'wireless'
source: https://manual.mikrotik.com/docs/7.24/wireless
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T07:39:57.582Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

本节将介绍 802.11 无线协议的配置以及最佳使用示例。

路由器的无线功能可以显著提升家庭或办公网络的可用性，也可为工业环境提供解决方案。对于经验不足的用户而言，选择合适的设备进行设置可能并非易事。本指南旨在解释各项参数，并提供一种思路，帮助您在众多 MikroTik 路由器中做出选择而不致迷失方向。

### 哪一节适用于我的设备？ {#which-section-is-for-my-device}

MikroTik 无线设备分为多个产品系列，每个系列均通过特定的 RouterOS 菜单进行配置。请在下方找到您的设备，然后跳转到相应章节：

| 产品系列 | RouterOS 菜单 | 驱动软件包 |
| :-- | :-- | :-- |
| [Wi-Fi 6 / 7 (802.11 ax/be)](/docs/wifi) | `/interface/wifi` | `wifi-qcom`, `wifi-qcom-be`, `wifi-mediatek` |
| [Wi-Fi 5 (802.11ac)](/docs/wireless/wifi-ac) | `/interface/wifi` *或* `/interface/wireless` | `wifi-qcom-ac` *或* `wireless` |
| [802.11 a/b/g/n](/docs/wireless/abgn) | `/interface/wireless` | `wireless` |
| [60 GHz (W60G)](/docs/w60g) | `/interface/w60g` *或* `/interface/wifi` | `wireless` |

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

Currently, there are very few client devices (phones, laptops) that support the 60GHz band. However, it offers cutting-edge solutions for industrial links. For example, if you have 2 points that must be connected at distances up to 1500 meters you will get a 1 Gbps duplex link. For example, one of the MikroTik products is called the *Wireless Wire* because it provides the same speed as a 1Gbps wired connection, but you will need a clear line of sight to establish the link.

---

### Use case

RouterOS software on MikroTik devices provides broad and coherent configuration possibilities. RouterOS software allows you to use MikroTik devices in many ways, for example, if needed, a "home access point" device can be easily reconfigured to act as a client or form a point-to-point link, if needed. The "home AP" is simply the default configuration, but it can be changed to whatever configuration you wish. That being said, it is best to use hardware for its intended purpose.

#### Home AP for phones and laptops

Before you determine the most optimal choice for your setup, you should answer questions like how many clients you want to connect, what range you should cover and what speeds you want to get.

#### Client count

More connected clients mean higher latency and smaller throughput. We recommend 20-50 clients per interface to reach the peak performance, depending on conditions, the number of clients can go up to 100 and still work stably. If clients need high throughput or data traffic is time sensitive it is advised to plan fewer clients per access point. Often it is beneficial to choose simpler access points but place them more densely.

#### Range

The range of wireless connections depends on many conditions. Some of those are antenna gain, transmit power of the router and the client device, interference from other devices, obstacles (walls, metal objects), router placement. An important factor to note is that all involved devices affect the achievable distance, meaning that no matter how strong and sensitive your AP is, a small phone will be limited by its own transmit power and sensitivity. One device is unable to cover large areas if the client devices are mobile phones. Usually, only a few hundred meters can be achieved and more AP devices are required to cover bigger areas.

- **Antenna gain** is measured in dBi and determines how narrow the beam is. The radiation pattern of 0 dBi (practically impossible) is of the shape of a sphere, 1.5 dBi - 5 dBi radiates to all directions almost equally but has some dents and sides where the signal will be stronger. > 9 dBi has an obvious directional radiation pattern. Antennas with higher antenna gain if properly positioned will reach further in the necessary direction.
- **Transmit power** measured in dBm or mW determines signal strength that is coming out of a wireless interface. Mobile devices usually have low transmit power to save battery power. Even if, for example, the phone reports an OK received signal strength, the router may receive a weak signal from the phone.

- **Interference** from other devices increases the noise floor and it gets harder for the router to distinguish signal from noise, therefore, the signal must be stronger and the client closer to the access point. Access points in the same frequency occupy the same air time decreasing throughput and increasing latency.

- Some **objects** decrease (attenuate) signal strength while others reflect the signal. Usually, in buildings, you have to keep in mind walls and their thickness, floor, and ceiling, metallic objects. Glass and wood also attenuate the signal.

- **Placement** of access point also affects range. The access point shouldn't be covered by metallic objects or surfaces so the signal can have space to spread.

#### Speed

If speed is important, then you should choose a 5GHz wireless router with 802.11 ac support.

### For other wireless antennas to connect (CPE to AP)

Often it is necessary to connect two or more points, such as connecting buildings on campus or connecting client homes to the network, or establishing a long link. MikroTik provides solutions in these situations too. In order to choose, you must know the distance, whether you have to connect two points (point to point - PtP) or multiple points (point to multipoint - PtMP) and what speeds you need.

#### Distance

Because in these situations we are dealing with directional antennas and big distances, you must keep in mind that alignment and line of sight are crucial. For small distances up to 1500 meters, we advise using 60 GHz devices which will provide stability and great speed. Also, in small distances, 2.4 GHz or 5 GHz devices with small antenna gain will do just fine, although you won't get such speeds as with 60 GHz devices. For longer links antenna gain and transmit power should be taken into consideration. Higher signal strength will allow higher data rates which mean higher throughput. Choose your frequency wisely to escape interference with other wireless links. Keep in mind that in cities even above the roof there often is interference from neighboring 2.4 GHz and 5 GHz links.

#### PtP or PtMP

PtP and PtMP links differ in some areas. For PtMP you most probably will want an antenna with a wider beam also called - a sector antenna. Such an antenna covers a wider angle but also has less gain, therefore, less distance. Also in PtMP the access point must have at least level 4 RouterOS software license. Clients or devices that are connected to the access point and devices in a PtP link can have license level 3 and narrower beamwidth.

#### Speed

For higher speeds in short links, you must choose 60 GHz devices, for longer distances - 5GHz ac devices.

---

#### Note

For controlling large networks of access points you can use CAPsMAN — a controller that provisions many access points from one place. Use the controller that matches your devices' menu: [WiFi CAPsMAN](/docs/wifi/capsman) for `/interface/wifi` devices (`wifi-qcom` / `wifi-qcom-ac`), or [CAPsMAN](/docs/wireless/abgn/capsman) for legacy `/interface/wireless` devices. For controlling hundreds of access points, we advise using our CCR series devices. For controlling thousands of access points you might want to try using CHR or an x86 machine.
