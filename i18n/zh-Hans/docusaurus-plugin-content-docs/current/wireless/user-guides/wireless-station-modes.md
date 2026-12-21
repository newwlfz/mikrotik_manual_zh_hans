---
sidebar_key: "wireless/user-guides/wireless-station-modes"
sidebar_position: 2
title: "无线站点模式"
description: "RouterOS 无线接口的 station 模式，以及每种模式如何处理二层地址：station、station-wds、station-pseudobridge、station-pseudobridge-clone 和 station-bridge，桥接的 802.11 限制，以及哪些模式可与哪些协议和接入点配合使用。"
tags:
  - 'station-modes'
  - 'l2-bridging'
  - 'wireless-protocols'
source: https://manual.mikrotik.com/docs/wireless/user-guides/wireless-station-modes
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T13:11:40.428Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
sidebar_label: "无线站点模式"
---

## 概述 {#overview}

任意 *station* 模式下的无线接口会搜索匹配的接入点（AP）并连接到它。station 与 AP 之间的连接在每个 *station* 模式下表现不同，因此请根据应用和设备选择模式。本页介绍各 *station* 模式之间的差异。

*station* 模式之间的主要差异在于它们如何处理和转发跨越无线链路的二层地址。这决定了无线链路能否作为桥接二层网络的一部分。

如果无线链路不需要二层桥接，例如在路由或 MPLS 交换网络中，请使用 `mode=station`。它是最有效的模式。

可用的 *station* 模式取决于无线网络的 `wireless-protocol` 和已安装的软件包（[`wireless` 或 `wifi-qcom`](/docs/wireless/user-guides/docs/wireless#which-section-is-for-my-device)）。适用性矩阵显示每种协议支持哪些模式。即使 station 的模式不受该协议支持，它仍可连接到 AP，但此类连接不会按预期桥接二层流量。

## 802.11 对 L2 桥接的限制 {#80211-limitations-for-l2-bridging}

过去，802.11 AP 设备应能够在有线网段与无线之间桥接帧，但站点设备不应进行 L2 桥接。

考虑以下网络：

```text
[X]---[AP]-(     )-[STA]---[Y]
```

其中 X-to-AP 和 STA-to-Y 是以太网链路，但 AP-to-STA 通过无线连接。根据 802.11，AP 可以在 X 和 STA 之间透明桥接流量，但无法在 AP 与 Y 之间，或 X 与 Y 之间桥接流量。

802.11 标准规定，站点与 AP 设备之间的帧必须以所谓的*三地址*帧格式传输，也就是说，帧头中包含 3 个 MAC 地址。从 AP 发送到站点的帧具有以下地址：

- 目的地址：站点设备的地址，同时也是无线电接收地址；
- 无线电发射地址：AP 的地址；
- 源地址：特定帧的发起者的地址。

从站点发送到 AP 的帧具有以下地址：

- 无线电接收地址：AP 的地址；
- 源地址：站点设备的地址，同时也是无线电发射地址；
- 目的地址。

考虑到每个帧都必须包含无线发送方和接收方地址，显然 *3 address* 帧格式不适合通过 station 进行透明 L2 网桥转发，因为 station 无法发送源地址与其自身地址不同的帧，例如来自 Y 的帧，同时 AP 也无法以包含 Y 地址的方式构造帧。

802.11 还包含一种额外的帧格式，即所谓的 *4 address* 帧格式，用于“无线分布式系统”（WDS）——一种以无线方式互连 AP 的系统。在此格式中会增加一个地址，从而生成包含以下地址的报头：

- 无线电接收地址；
- 无线电发送地址；
- 目的地址；
- 源地址。

该帧格式包含通过无线链路进行透明 L2 桥接所需的全部信息。遗憾的是，802.11 并未规定应如何建立和管理 WDS 连接，因此 *4 address* 帧格式（以及 WDS）的任何用法都取决于具体实现。

不同的 *station* 模式旨在弥补标准 station 模式的不足，以支持 L2 网桥。

## 适用性矩阵 {#applicability-matrix}

该矩阵显示每种无线协议和软件包可用的 *station* 模式。802.11 协议有两类列：**802.11** 表示该模式在“纯” 802.11 网络中的可用性（连接任意厂商的 AP 时）；**ROS 802.11** 表示连接到实现该模式所需专有扩展的 RouterOS AP 时该模式的可用性。

|  | 802.11 | ROS 802.11 `wireless` | nstreme `wireless` | nv2 `wireless` | ROS 802.11 `wifi-qcom` |
| :-- | :-- | :-- | :-- | :-- |  :-- |
| **station** | V | V | V | V | V |
| **station-wds** |  | V | V | V | |
| **station-pseudobridge** | V | V | V |  | V |
| **station-pseudobridge-clone** | V | V | V |  | |
| **station-bridge** |  | V | V | V | V |

`wifi-qcom` 列适用于均使用 `wifi` 软件包的 station 和 AP。`wireless` 软件包的 station 可通过 `station` 和 `station-pseudobridge` 模式连接到 `wifi` 软件包（`/interface/wifi`）的 AP。`wifi` AP 在 `station-bridge` 或 `station-wds` 模式下不接受该 station。

## 模式 *station* {#mode-station}

这是标准模式。它不支持在 station 上进行二层桥接：该模式下的无线接口在网桥中无法按预期工作。这是效率最高的模式，因此当 station 不需要二层桥接时使用该模式，例如在路由或 MPLS 交换网络中。所有无线协议均支持该模式。

## 模式 *station-wds* {#mode-station-wds}

该模式仅适用于采用 `wireless` 软件包的 RouterOS AP。当 station 连接时，AP 会为其创建一个独立的 WDS 接口。可以将该接口视为 AP 与指定 station 之间的点对点连接：从 WDS 接口发出的任何内容都会送达该 station（且仅送达该特定 station），而 station 发送到 AP 的任何内容都会从 WDS 接口接收（且不会在 AP 客户端之间转发），同时保留 L2 地址。

除 802.11 协议连接非 RouterOS 设备的情况外，该模式支持所有无线协议。与 802.11 协议一起使用时，该模式采用 *4 address* 帧格式；对于其他协议（如 nstreme 或 nv2），则使用协议内部机制。

该模式可安全用于 L2 桥接，并通过单独的 WDS 接口对 AP 提供大部分管理控制，例如网桥防火墙或用于环路检测与避免的 RSTP。

处于 station-wds 模式的 station 无法连接到由 CAPsMAN 控制的 CAP。

## 模式 *station-pseudobridge* {#mode-station-pseudobridge}

从无线连接的角度来看，该模式与标准 station 模式相同。它通过 station 中实现的某些服务，对 L2 桥接提供有限支持：

- IPv4 数据包的 MAC 地址转换 - 站点维护 IPv4 到 MAC 的映射表，在向 AP 发送帧时将源 MAC 地址替换为其自身地址（以便能够使用 *3 地址*帧格式），并对从 AP 接收的帧将目的 MAC 地址替换为映射表中的地址。对于 VLAN 封装的帧也会建立 IPv4 到 MAC 的映射。
- 其余协议的单 MAC 地址转换 - 站点从第一个转发的非 IPv4 帧中学习源 MAC 地址，并将其用作反向转换的默认值 - 如果无法执行 IPv4 到 MAC 的映射（对于非 IPv4 帧或缺少映射），则使用该 MAC 地址替换从 AP 接收的帧的目的 MAC 地址。

该模式仅限于对连接到 station 的单个设备进行完整的 L2 数据桥接（通过单一 MAC 地址转换），并提供一定的 IPv4 帧桥接支持；将非 IP 协议桥接到多个设备将无法正常工作。此外，MAC 地址转换会将从 AP 侧对 station 设备的访问限制为基于 IPv4 的访问；其余协议将由单一 MAC 地址转换处理，station 自身不会接收它们。

此模式适用于除 nv2 以外的所有协议，且***应尽可能避免使用***。仅当 AP 不支持更适合 L2 网桥的模式（例如非 RouterOS 的 AP），或只需通过 station 设备将一台终端用户设备连接到网络时，使用此模式才是合理的。

## *station-pseudobridge-clone* 模式 {#mode-station-pseudobridge-clone}

该模式与 *station-pseudobridge* 模式相同，区别在于它使用“克隆”的 MAC 地址连接到 AP；该地址要么是 **station-bridge-clone-mac** 参数中配置的地址（如果已配置），要么是首个转发帧的源地址。在 AP 看来，这实质上就如同一个连接到 station 的终端用户设备连接到了 AP。

## *station-bridge* 模式 {#mode-station-bridge}

此模式仅适用于 RouterOS AP，并在 station 设备上提供透明的、与协议无关的二层桥接。`wireless` 软件包的 RouterOS AP 在启用 `bridge-mode` 参数后接受处于 *station-bridge* 模式的客户端。`bridge-mode` 默认启用。在两端将无线接口和以太网端口加入同一个网桥。在此模式下，AP 维护一张转发表，记录通过哪个 station 设备可到达哪些 MAC 地址。

该模式为 MikroTik 专有模式，不能用于连接其他品牌的设备。

该模式可安全用于 L2 网桥，除非有特定原因需要使用 *station-wds* 模式，否则推荐使用该模式。处于 station-bridge 模式的 station 无法连接到由 CAPsMAN 控制的 CAP。
