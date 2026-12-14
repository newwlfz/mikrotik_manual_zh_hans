---
title: "Wireless Station Modes"
description: 'This page describes MikroTik RouterOS wireless station modes, explaining their differences in L2 address handling and suitability for bridging. It covers standard station mode, station-wds for WDS connections, and pseudobridge modes, along with applicability matrices and protocol support details.'
tags:
  - 'station-modes'
  - 'l2-bridging'
  - 'wireless-protocols'
source: https://manual.mikrotik.com/docs/7.24/wireless/user-guides/wireless-station-modes
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T06:42:12.084Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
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

This mode works only with RouterOS APs. As a result of negotiating a connection, a separate WDS interface is created on the AP for the given station. This interface can be thought of as a point-to-point connection between the AP and the given station - whatever is sent out the WDS interface is delivered to the station (and only to the particular station) and whatever the station sends to the AP is received from the WDS interface (and not subject to forwarding between AP clients), preserving L2 addresses.

This mode is supported for all wireless protocols except when 802.11 protocol is used in connection to a non-RouterOS device. The mode uses *4 address* frame format when used with 802.11 protocol, for other protocols (such as nstreme or nv2), protocol internal means are used.

This mode is safe to use for L2 bridging and gives most administrative control on the AP by means of a separate WDS interface, for example, use of bridge firewall, RSTP for loop detection and avoidance, etc.

With station-wds mode, it is not possible to connect to CAPsMAN controlled CAP.

## Mode *station-pseudobridge*

From the wireless connection point of view, this mode is the same as standard station mode. It has limited support for L2 bridging by means of some services implemented in station:

- MAC address translation for IPv4 packets - the station maintains an IPv4-to-MAC mapping table and replaces the source MAC address with its own address when sending a frame to the AP (in order to be able to use *3 address* frame format), and replaces the destination MAC address with the address from the mapping table for frames received from the AP. IPv4-to-MAC mappings are built also for VLAN encapsulated frames.
- Single MAC address translation for the rest of the protocols - the station learns the source MAC address from the first forwarded non-IPv4 frame and uses it as the default for reverse translation - this MAC address is used to replace the destination MAC address for frames received from the AP if IPv4-to-MAC mapping can not be performed (e.g. - non-IPv4 frame or missing mapping).

This mode is limited to complete L2 bridging of data to a single device connected to the station (by means of single MAC address translation) and some support for IPv4 frame bridging - bridging of non-IP protocols to more than one device will not work. Also MAC address translation limits access to the station device from the AP side to IPv4-based access - the rest of the protocols will be translated by single MAC address translation and will not be received by the station itself.

This mode is available for all protocols except nv2 and ***should be avoided when possible***. The usage of this mode can only be justified if the AP does not support a better mode for L2 bridging (e.g. when a non-RouterOS AP is used) or if only one end-user device must be connected to the network by means of a station device.

## Mode *station-pseudobridge-clone*

This mode is the same as *station-pseudobridge* mode, except that it connects to the AP using a "cloned" MAC address - that is either the address configured in the **station-bridge-clone-mac** parameter (if configured) or the source address of the first forwarded frame. This essentially appears on the AP as if an end-user device connected to the station connected to the AP.

## Mode *station-bridge*

This mode works only with RouterOS APs and provides support for transparent protocol-independent L2 bridging on the station device. RouterOS AP accepts clients in *station-bridge* mode when enabled using the **bridge-mode** parameter. In this mode, the AP maintains a forwarding table with information on which MAC addresses are reachable over which station device.

This mode is MikroTik proprietary and cannot be used to connect to other brands of devices.

This mode is safe to use for L2 bridging and is the preferred mode unless there are specific reasons to use *station-wds* mode. With station-bridge mode, it is not possible to connect to a CAPsMAN-controlled CAP.
