---
title: "MPLS"
description: "MPLS 是一种路由技术，它使用标签而非 IP 报头分析来实现更快的数据包转发；RouterOS 支持 MPLS 交换、LDP/RSVP-TE 协议、VPLS 和 MP-BGP VPN，但不支持某些 LDP/TE 功能。"
tags:
  - 'mpls'
source: https://manual.mikrotik.com/docs/7.25/user-guides/routing-and-networking-protocols/mpls
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T09:42:25.048Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "memory"
---

MPLS 即 MultiProtocol Label Switching。MPLS 不使用 IP 路由，而是根据附加到数据包上的标签来决定数据包的转发（出接口和下一跳路由器），而不是依据 IP 头中的字段（例如目的地址）和路由表。这种方式加快了转发过程，因为下一跳查找比路由查找（查找最长匹配前缀）更简单。

转发过程的效率是 MPLS 的主要优势。但是请注意，MPLS 转发会禁用对网络层（例如 IP）头的处理。因此，无法对经 MPLS 转发的数据包应用 NAT 和过滤等基于网络层的操作。请在 MPLS 云的入口或出口处执行任何基于网络层的操作，其中入口是首选方式。这样，你打算丢弃的流量就不会经过 MPLS 骨干网。

MPLS 的工作原理是通过 LDP 协议为活动路由分发标签，带标签的数据包所走的路径与不带标签的数据包相同。当路由器沿某条路由转发未带标签的数据包，并且已从下一跳收到该路由的标签时，它会为数据包添加标签并将其发送到下一跳，由下一跳通过 MPLS 将其沿路径继续交换转发。当路由器收到一个数据包，其标签是它已分配给某条特定路由的标签时，它会将该数据包的标签替换为从该路由的下一跳收到的标签，然后把数据包发送到下一跳。标签交换路径确保数据送达 MPLS 云的出口点。MPLS 应用正是基于标签交换路径这一概念。

建立标签交换路径的另一种方式是使用 RSVP-TE 协议建立流量工程隧道（TE 隧道）。流量工程隧道允许使用显式路由的 LSP，并支持基于约束的路径选择（其中约束是接口属性和可用带宽）。

由于 MPLS 会引入复杂性并带来新协议，而且会为路由网络和桥接网络增加不同的概念，因此在生产网络中实施 MPLS 之前，应深入理解 MPLS 概念。建议阅读以下材料：

- Multiprotocol Label Switching [http://en.wikipedia.org/wiki/Multiprotocol_Label_Switching](http://en.wikipedia.org/wiki/Multiprotocol_Label_Switching)
- RFC3031 Multiprotocol Label Switching Architecture [http://www.ietf.org/rfc/rfc3031.txt](http://www.ietf.org/rfc/rfc3031.txt)
- Luc De Ghein 著的《MPLS Fundamentals》 [http://www.amazon.com/MPLS-Fundamentals-Luc-Ghein/dp/1587051974](http://www.amazon.com/MPLS-Fundamentals-Luc-Ghein/dp/1587051974)

:::info
SMIPS 设备（hAP lite、hAP lite TC 和 hAP mini）不支持此功能。
:::

## 支持的功能 {#supported-features}

RouterOS 支持以下与 MPLS 相关的功能：

- 支持倒数第二跳弹出的 MPLS 交换。
- 用于 IPv4 和 IPv6 的静态本地标签绑定。
- 用于 IPv4 和 IPv6 的静态远端标签绑定。
- 用于 IPv4 和 IPv6 的标签分发协议（[RFC 3036](https://tools.ietf.org/html/rfc3036)、[RFC 5036](https://tools.ietf.org/html/rfc5036) 和 [RFC 7552](https://tools.ietf.org/html/rfc7552)）：
  - 下游主动标签通告。
  - 独立标签分发控制。
  - 自由标签保留。
  - 定向会话建立。
  - 可选环路检测。
  - ECMP 支持。
- 虚拟专用局域网服务（VPLS）：
  - VPLS LDP 信令（[RFC 4762](https://tools.ietf.org/html/rfc4762)）。
  - Cisco 风格的静态 VPLS 伪线（[RFC 4447](https://tools.ietf.org/html/rfc4447) FEC 类型 0x80）。
  - VPLS 伪线分片与重组（[RFC 4623](https://tools.ietf.org/html/rfc4623)）。
  - 基于 MP-BGP 的 VPLS 自动发现与信令（[RFC 4761](https://tools.ietf.org/html/rfc4761)）。
  - Cisco VPLS 基于 BGP 的自动发现（[draft-ietf-l2vpn-signaling-08](https://tools.ietf.org/html/draft-ietf-l2vpn-signaling-08)）。
  - 支持基于 BGP 的 VPLS 使用多个导入/导出 route-target 扩展团体（[RFC 4761](https://tools.ietf.org/html/rfc4761) 和 [draft-ietf-l2vpn-signaling-08](https://tools.ietf.org/html/draft-ietf-l2vpn-signaling-08) 均支持）。
- RSVP-TE 隧道：
  - 隧道头端。
  - 显式路径。
  - 用于 TE 隧道的 OSPF 扩展。
  - CSPF 路径选择。
  - 在 TE 隧道上转发 VPLS 和 MPLS IP VPN 流量。
  - 入口 TE 隧道速率限制与预留带宽自动调整。详情请参阅 [Traffic Eng](/docs/user-guides/routing-and-networking-protocols/mpls/traffic-eng)。
  - 所有隧道带宽设置均以比特每秒为单位指定和显示。
- 基于 MP-BGP 的 MPLS IP VPN。
- 用于基于 MP-BGP 的 MPLS VPN 的按前缀和按 VRF 标签分发策略。
- 用于 MPLS TE 的 OSPF 扩展。
- 支持将 OSPF 用作 CE-PE 协议。
- 针对指定 VRF 的 Ping 和 Traceroute。
- 控制 MPLS 中网络层 TTL 的传播。
- 将 RIP 用作 CE-PE 协议。
- 按 VRF 的 BGP 实例重分发设置。

## RouterOS 尚不具备的 MPLS 功能 {#mpls-features-that-routeros-does-not-have-yet}

- LDP 功能：
  - 下游按需标签通告。
  - 有序标签分发控制。
  - 保守标签保留。
- TE 功能：
  - Fast-reroute。
  - 链路与节点保护。
- 支持将 BGP 用作标签分发协议。

<DocCardList />
