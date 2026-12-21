---
sidebar_key: "user-guides/routing-and-networking-protocols/mpls"
title: "MPLS"
description: "RouterOS 中 MPLS 的工作原理：由 LDP 或 RSVP-TE 构建的标签交换路径，标签交换对防火墙和队列带来的变化，MPLS 菜单，支持和不支持的 MPLS 功能，以及指向 LDP、流量工程、EXP 和 VPLS 页面的链接。"
tags:
  - 'mpls'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/mpls
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

MPLS（多协议标签交换）通过附加在数据包上的标签转发数据包，而不是通过 IP 首部中的目的地址。转发决策（出接口和下一跳路由器）是对标签的查找，比路由查找（最长匹配前缀）更简单。

对数据包进行标签交换的路由器不会处理其网络层首部。作用于 IP 数据包的防火墙规则和队列看不到标签交换的数据包：中转路由器 `forward` 链中的过滤规则不会匹配该路由器使用标签接收和发送的数据包，简单队列也不会对其计数。在 MPLS 网络的边缘（数据包进入或离开的位置）应用基于 IP 的操作，例如过滤和 NAT。入口是更合适的位置：在那里丢弃的流量不会经过 MPLS 骨干网。MPLS 数据包可以通过 EXP 位进行标记，并使用队列树排队，请参阅 [EXP 位和 MPLS 排队](/docs/user-guides/routing-and-networking-protocols/mpls/exp-bit-and-mpls-queuing)。

## 标签交换路径 {#label-switched-paths}

标签交换路径（LSP）将数据包从 MPLS 网络的一端传输到另一端。RouterOS 通过两种方式建立 LSP：

- [LDP](/docs/user-guides/routing-and-networking-protocols/mpls/ldp) 为活动路由分发标签。带标签的数据包沿路由表所走的路径与不带标签的数据包相同。当路由器沿某条路由转发不带标签的数据包，且已从下一跳获得该路由的标签时，它会添加该标签并将数据包发送至下一跳。当路由器收到带有其为某条路由分配的标签的数据包时，它会将该标签替换为该路由下一跳的标签，并继续转发数据包。默认情况下，出口路由器通告隐式空标签，出口前的最后一台路由器会移除该标签（倒数第二跳弹出）。在出口路由器上以及 TE 隧道上使用 `use-explicit-null=yes` 时，数据包会一直保留标签（显式空标签，标签 0）直至出口路由器。
- [流量工程隧道](/docs/user-guides/routing-and-networking-protocols/mpls/traffic-eng)（RSVP-TE）沿显式路径或沿头端路由器根据链路约束（如可用带宽）计算出的路径（CSPF）建立 LSP。

服务运行在 LSP 之上：[VPLS](/docs/user-guides/routing-and-networking-protocols/mpls/vpls) 在站点之间承载以太网段，MPLS IP VPN 承载客户 VRF 的路由，详情请参阅 [VRF](/docs/user-guides/routing-and-networking-protocols/vrf)。

MPLS 为路由网络和桥接网络增加了协议与概念。在生产网络中使用 MPLS 之前，请先了解 MPLS 概念，例如可参考以下资料：

- 维基百科上的 [Multiprotocol Label Switching](https://en.wikipedia.org/wiki/Multiprotocol_Label_Switching)。
- [RFC 3031](https://www.rfc-editor.org/rfc/rfc3031)，Multiprotocol Label Switching Architecture。
- Luc De Ghein 所著的 MPLS Fundamentals（Cisco Press）。

:::info
SMIPS 设备（hAP lite、hAP lite TC 和 hAP mini）不支持 MPLS。
:::

## MPLS 菜单 {#mpls-menus}

| 菜单 | 用途 |
| :-- | :-- |
| [`/mpls/settings`](/docs/cli-reference/mpls/settings) | 动态标签范围和 TTL 传播。 |
| [`/mpls/interface`](/docs/user-guides/routing-and-networking-protocols/docs/cli-reference/mpls/interface) | 接口的 MPLS MTU。 |
| [`/mpls/forwarding-table`](/docs/cli-reference/mpls/forwarding-table) | LDP、VPLS、VPN 和 TE 的标签交换条目。 |
| [`/mpls/ldp`](/docs/user-guides/routing-and-networking-protocols/mpls/ldp) | LDP 实例、接口、邻居、标签映射和过滤器，详见 [LDP](/docs/user-guides/routing-and-networking-protocols/mpls/ldp)。 |
| [`/mpls/traffic-eng`](/docs/user-guides/routing-and-networking-protocols/mpls/traffic-eng) | RSVP-TE 接口、路径、隧道和流，详见 [流量工程](/docs/user-guides/routing-and-networking-protocols/mpls/traffic-eng)。 |
| [`/mpls/mangle`](/docs/cli-reference/mpls/mangle) | 数据包标记和 EXP 重写，详见 [EXP 位与 MPLS 队列](/docs/user-guides/routing-and-networking-protocols/mpls/exp-bit-and-mpls-queuing)。 |
| [`/interface/vpls`](/docs/user-guides/routing-and-networking-protocols/mpls/vpls) | LDP 信令和动态 VPLS 接口，详见 [VPLS](/docs/user-guides/routing-and-networking-protocols/mpls/vpls)。 |
| [`/routing/bgp/vpls`](/docs/user-guides/routing-and-networking-protocols/mpls/vpls) | BGP 信令 VPLS，详见 [VPLS](/docs/user-guides/routing-and-networking-protocols/mpls/vpls)。 |

## 标签与 TTL 设置 {#label-and-ttl-settings}

动态标签来自 `/mpls/settings` 中的 `dynamic-label-range`，默认值为 16-1048575。标签 0 到 15 为保留标签。如果配置静态标签，请调整该范围，使其不包含这些标签。

当 `propagate-ttl=yes`（默认）时，路由器在添加标签时会将 IP TTL 复制到标签中，Traceroute 会显示 LSP 中的每台路由器。在入口路由器上设置 `propagate-ttl=no` 时，从该处发起的 Traceroute 不会显示 MPLS 网络内部的路由器。

## 支持的功能 {#supported-features}

RouterOS 支持以下 MPLS 功能：

- 带倒数第二跳弹出的 MPLS 交换。
- 用于 IPv4 和 IPv6 的静态本地和远程标签绑定。
- Label Distribution Protocol（[RFC 3036](https://www.rfc-editor.org/rfc/rfc3036)、[RFC 5036](https://www.rfc-editor.org/rfc/rfc5036) 和 [RFC 7552](https://www.rfc-editor.org/rfc/rfc7552)）用于 IPv4 和 IPv6：
  - 下游非请求标签通告。
  - 独立标签分发控制。
  - 自由标签保留。
  - 定向会话。
  - LDP 会话的 TCP MD5 认证（[RFC 2385](https://www.rfc-editor.org/rfc/rfc2385)）。
  - 可选环路检测。
  - ECMP。
- Virtual Private LAN Service（VPLS）：
  - VPLS LDP 信令（[RFC 4762](https://www.rfc-editor.org/rfc/rfc4762)）。
  - Cisco 风格的静态 VPLS 伪线（[RFC 4447](https://www.rfc-editor.org/rfc/rfc4447) FEC 类型 0x80）。
  - VPLS 伪线分片和重组（[RFC 4623](https://www.rfc-editor.org/rfc/rfc4623)）。
  - VPLS MP-BGP 自动发现和信令（[RFC 4761](https://www.rfc-editor.org/rfc/rfc4761)）。
  - Cisco VPLS 基于 BGP 的自动发现（[draft-ietf-l2vpn-signaling-08](https://datatracker.ietf.org/doc/html/draft-ietf-l2vpn-signaling-08)）。
  - 基于 BGP 的 VPLS 的多个导入和导出路由目标（RFC 4761 和 draft-ietf-l2vpn-signaling-08）。
- RSVP-TE 隧道：
  - 隧道头端。
  - 显式路径。
  - 用于 TE 隧道的 OSPF 扩展。
  - CSPF 路径选择。
  - 通过 TE 隧道传输的 VPLS 和 MPLS IP VPN 流量。
  - 入口速率限制和隧道预留带宽的自动调整。
  - 以比特/秒为单位的带宽设置。
- 基于 MP-BGP 的 MPLS IP VPN，支持按前缀和按 VRF 分配标签。
- 将 OSPF 和 RIP 用作 CE-PE 协议。
- 在 VRF 中使用 Ping 和 Traceroute。
- TTL 传播控制。
- 每个 VRF 的 BGP 重分发设置。

## 不支持的功能 {#unsupported-features}

RouterOS 不支持以下 MPLS 功能：

- LDP：下游按需标签通告、有序标签分发控制和保守标签保留。
- 流量工程：快速重路由、链路保护和节点保护。
- 将 BGP 用作标签分发协议（标签单播）。

<DocCardList />
