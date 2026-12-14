---
title: "无线 Station 模式"
description: "本页介绍 MikroTik RouterOS 的无线站点模式，说明这些模式在 L2 地址处理方式及桥接适用性方面的差异。内容涵盖标准 station 模式、用于 WDS 连接的 station-wds，以及 pseudobridge 模式，并包含适用性矩阵和协议支持详情。"
tags:
  - 'station-modes'
  - 'l2-bridging'
  - 'wireless-protocols'
source: https://manual.mikrotik.com/docs/7.24/wireless/user-guides/wireless-station-modes
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T12:08:04.825Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "无线 Station 模式"
---

## 概述 {#overview}

*station* 模式下的无线接口会搜索可用的接入点（AP）并与之连接。station 与 AP 之间的连接行为会因所使用的 *station* 模式类型而略有不同，因此必须针对具体应用和设备选择正确的模式。本文旨在说明各种 *station* 模式之间的差异。

*station* 模式之间的主要差异在于 L2 地址在无线链路上的处理和转发方式。这直接影响无线链路能否成为 L2 桥接基础设施的一部分。

如果不需要通过无线链路进行 L2 桥接（例如在路由或 MPLS 交换网络中），建议使用基本的 **mode=station** 配置，这样可获得最高效率。

特定 *station* 模式是否可用，取决于无线网络中使用的 **wireless-protocol** 以及已安装的驱动（[`wireless` 或 `wifi-qcom`](/docs/wireless#which-section-is-for-my-device)）。有关各协议对模式支持情况的信息，请参阅[适用性矩阵](#applicability-matrix)。即使某个模式在给定协议下不受支持，station 与 AP 之间仍可能建立连接。请注意，此类连接在 L2 桥接方面的行为将不符合预期。

## 802.11 对 L2 桥接的限制 {#80211-limitations-for-l2-bridging}

过去，802.11 AP 设备应能够在有线网段与无线之间桥接帧，但站点设备不应进行 L2 桥接。

考虑以下网络：

```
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

考虑到每个帧都必须包含无线电发送地址和接收地址，显然 *3 address* 帧格式不适合通过站点进行透明 L2 桥接，因为站点无法发送源地址与其自身地址不同的帧，例如来自 Y 的帧；同时，AP 也无法以包含 Y 的地址的方式构造帧。

802.11 还包含一种额外的帧格式，即所谓的 *4 address* 帧格式，用于“无线分布式系统”（WDS）——一种以无线方式互连 AP 的系统。在此格式中会增加一个地址，从而生成包含以下地址的报头：

- 无线电接收地址；
- 无线电发送地址；
- 目的地址；
- 源地址。

该帧格式包含通过无线链路进行透明 L2 桥接所需的全部信息。遗憾的是，802.11 并未规定应如何建立和管理 WDS 连接，因此 *4 address* 帧格式（以及 WDS）的任何用法都取决于具体实现。

不同的 *station* 模式旨在弥补标准 station 模式的不足，以支持 L2 网桥。

## 适用性矩阵 {#applicability-matrix}

下表列出了每种受支持的无线协议和驱动程序可用的 *station* 模式。请注意，802.11 协议有 2 列：**802.11** 表示该模式在“纯”802.11 网络中的可用性（即连接到任意厂商的 AP 时），**ROS 802.11** 表示连接到实现了该模式所需专有扩展的 RouterOS AP 时该模式的可用性。

*下表适用于 RouterOS v5rc11 及更高版本：*

|  | 802.11 | ROS 802.11 `wireless` | nstreme `wireless` | nv2 `wireless` | ROS 802.11 `wifi-qcom` |
| :-- | :-- | :-- | :-- | :-- |  :-- |
| **station** | V | V | V | V | V |
| **station-wds** |  | V | V | V | |
| **station-pseudobridge** | V | V | V |  | V |
| **station-pseudobridge-clone** | V | V | V |  | |
| **station-bridge** |  | V | V | V | V |

## 模式 *station* {#mode-station}

这是标准模式，不支持在 station 上进行 L2 桥接——尝试将无线接口加入网桥不会得到预期结果。另一方面，该模式可视为最高效的模式，因此在不需要在 station 上进行 L2 桥接时应使用该模式，例如在路由或 MPLS 交换网络中。所有无线协议均支持该模式。

## 模式 *station-wds* {#mode-station-wds}

该模式仅适用于 RouterOS AP。协商连接后，AP 上会为指定 station 创建一个单独的 WDS 接口。可将该接口视为 AP 与指定 station 之间的点对点连接：从 WDS 接口发送出去的任何内容都会送达该 station（且仅送达该特定 station），而 station 发送给 AP 的任何内容都从 WDS 接口接收（不经过 AP 客户端之间的转发），并保留 L2 地址。

除 802.11 协议连接非 RouterOS 设备的情况外，该模式支持所有无线协议。与 802.11 协议一起使用时，该模式采用 *4 address* 帧格式；对于其他协议（如 nstreme 或 nv2），则使用协议内部机制。

该模式可安全用于 L2 桥接，并通过单独的 WDS 接口在 AP 上提供最大程度的管理控制，例如使用网桥防火墙、通过 RSTP 进行环路检测与避免等。

在 station-wds 模式下，无法连接到由 CAPsMAN 控制的 CAP。

## 模式 *station-pseudobridge* {#mode-station-pseudobridge}

从无线连接的角度来看，该模式与标准 station 模式相同。它通过 station 中实现的某些服务，对 L2 桥接提供有限支持：

- IPv4 数据包的 MAC 地址转换：station 维护一张 IPv4 到 MAC 的映射表，并在向 AP 发送帧时用自身地址替换源 MAC 地址（以便能够使用 *3 地址* 帧格式）；对于从 AP 接收的帧，则用映射表中的地址替换目的 MAC 地址。对于 VLAN 封装的帧，也会建立 IPv4 到 MAC 映射。
- 其余协议采用单一 MAC 地址转换：station 从首个转发的非 IPv4 帧中学习源 MAC 地址，并将其作为反向转换的默认地址；如果无法执行 IPv4 到 MAC 映射（例如非 IPv4 帧或缺少映射），则使用该 MAC 地址替换从 AP 接收的帧的目的 MAC 地址。

该模式仅限于对连接到 station 的单个设备进行完整的 L2 数据桥接（通过单一 MAC 地址转换），并提供一定的 IPv4 帧桥接支持；将非 IP 协议桥接到多个设备将无法正常工作。此外，MAC 地址转换会将从 AP 侧对 station 设备的访问限制为基于 IPv4 的访问；其余协议将由单一 MAC 地址转换处理，station 自身不会接收它们。

该模式适用于除 nv2 之外的所有协议，并且***应尽可能避免使用***。只有在 AP 不支持更好的 L2 桥接模式（例如使用非 RouterOS 的 AP），或仅有一个终端用户设备必须通过 station 设备连接到网络时，才有理由使用该模式。

## *station-pseudobridge-clone* 模式 {#mode-station-pseudobridge-clone}

该模式与 *station-pseudobridge* 模式相同，区别在于它使用“克隆”的 MAC 地址连接到 AP；该地址要么是 **station-bridge-clone-mac** 参数中配置的地址（如果已配置），要么是首个转发帧的源地址。在 AP 看来，这实质上就如同一个连接到 station 的终端用户设备连接到了 AP。

## *station-bridge* 模式 {#mode-station-bridge}

该模式仅适用于 RouterOS AP，可在 station 设备上支持与协议无关的透明 L2 桥接。通过 **bridge-mode** 参数启用后，RouterOS AP 可接受处于 *station-bridge* 模式的客户端。在此模式下，AP 维护一张转发表，其中记录哪些 MAC 地址可通过哪个 station 设备访问。

该模式为 MikroTik 专有模式，不能用于连接其他品牌的设备。

该模式可安全用于 L2 桥接，除非有特定理由需要使用 *station-wds* 模式，否则它是首选模式。在 station-bridge 模式下，无法连接到由 CAPsMAN 控制的 CAP。
