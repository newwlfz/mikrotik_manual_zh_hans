---
title: "Understanding BGP"
description: 'Overview of BGP protocol basics.'
tags:
  - 'routing'
  - 'bgp'
source: https://manual.mikrotik.com/docs/7.24/user-guides/routing-and-networking-protocols/unicast/bgp/understanding-bgp
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T00:45:15.804Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

**Border Gateway Protocol**（**BGP**）是一种外部网关协议（**EGP**）。它允许你建立域间动态路由系统。当网络拓扑发生变化时，该系统会自动更新 BGP 路由器上的路由表。

BGP 是一种基于 **path-vector** 算法的自治系统间路由协议。它在 Internet 上交换路由信息，是唯一一个为在 Internet 规模下运行并处理与不相关路由域之间多条连接而设计的协议。

BGP 旨在让管理员实施精细的路由策略。它交换的不是网络拓扑信息，而是可达性信息。因此，BGP 更适合 **inter-AS** 环境和信息源等特殊场景。如果需要在网络中启用动态路由，请改用 OSPF。

:::info
SMIPS 设备（hAP lite、hAP lite TC 和 hAP mini）不支持 BGP。
:::

## Terminology

- **AS** - 自治系统（Autonomous System）是指在单一技术管理下、具有共同度量指标的一组路由器。
- **ASN** - 自治系统编号（Autonomous System Number）是自治系统的唯一标识符。ASN 可以是私有或公有的。公有 ASN 在全球范围内唯一，由 RIPE 等监管机构分配。
- **AS 路径** - 路由所经过的自治系统序列。
- **路径属性** - 包含有关 AS 路径的附加信息，用于路由策略。
- **路由策略** - 一组规则，用于控制路由信息的重分发，并在多条可用路径中选择最佳路径。
- **NLRI** - 网络层可达信息（Network Layer Reachability Information）是在 BGP 对等体之间交换的信息，表示如何到达各前缀。
- **IGP** - 内部网关协议，例如 OSPF 或 ISIS。
- **EGP** - 外部网关协议，例如 BGP。
- **RR** - 路由反射器是一种 BGP 路由器，它在 **iBGP** 对等体之间反射路由信息，从而无需全互联连接。
- **路由服务器** - 不参与流量转发的 BGP 路由器。路由通常甚至不会安装到 FIB 中。
- **环回地址** - 在虚拟网桥接口上配置的 /32（IPv4）或 /128（IPv6）地址，可作为环回地址使用。

BGP 连接有两种类型：

- **iBGP** - 连接同一 AS 中对等体的“内部”链路。
- **eBGP** - 连接属于两个不同 AS 的对等体的“外部”链路。

## 协议基础 {#protocol-basics}

BGP 路由器通过传输协议交换可达性信息；就 BGP 而言，该协议为 TCP（端口 179）。建立 TCP 连接后，这些路由器交换 **OPEN** 消息，以协商并确认所支持的能力。

在就所要使用的能力达成一致后，会话即进入 **established** 状态，对等体便可开始通过 **UPDATE** 消息交换 NLRI。这些消息指明路由到达目标网络（NLRI 前缀）所需经过的 AS 序列（AS Path）。

对等体最初交换各自完整的路由表，在初始交换之后，随着路由表的变化，将以增量更新的方式发送。因此，BGP 不需要周期性刷新整个 BGP 路由表。

BGP 维护路由表版本号，在连接存续期间，任意两个给定对等体之间的该版本号必须一致。

**KEEPALIVE** 消息会定期发送，以确保连接保持正常运行。如果在 **Hold Time** 间隔内未收到这些消息，连接将关闭。

为响应错误或特殊情况，可以生成 **NOTIFICATION** 消息并发送给远端对等体；该消息类型还指示连接是否应立即关闭。

一个 AS 可能包含多个 BGP 发言者，并向其他 AS 提供中转服务。这意味着 BGP 发言者必须对 AS 内的路由保持一致视图。AS 外部路由的一致视图可通过以下方式实现：让 AS 内的所有 BGP 路由器彼此建立直接的 **iBGP** 连接（全互联），或采用**路由反射器**方案。

AS 内的 BGP 发言者使用一组管理策略（路由策略），就特定目标应使用哪个入口或出口点达成一致。该信息通过内部路由协议（**IGP**）传达给 AS 的内部路由器，例如 OSPF、RIP 或静态路由。在某些配置中，iBGP 也可以承担 IGP 协议的角色。

对于某些 BGP 属性，处理行为可能因连接类型而异；例如，**LOCAL-PREF** 属性不会通告给 **eBGP** 对等体。

RouterOS 将配置和会话监控划分为四个菜单：

- instance 菜单（[`/routing/bgp/instance`](/docs/cli-reference/routing/bgp/instance)）
- connection 菜单（[`/routing/bgp/connection`](/docs/cli-reference/routing/bgp/connection)）
- sessions 菜单（[`/routing/bgp/session`](/docs/cli-reference/routing/bgp/session)）
- template 菜单（[`/routing/bgp/template`](/docs/cli-reference/routing/bgp/template)）

## 路由来源 {#route-origin}

BGP 路由器首次通告路由时，会指定其来源，并写入 **ORIGIN** 属性。  
来源类型共有三种：

- 0 - 路由器最初通过 **IGP** 学习到该路由。如果路由通过 BGP [`output.network`](/docs/cli-reference/routing/bgp/connection#output.network) 学习到，RouterOS 会分配该值。
- 1 - 路由器最初通过 **EGP** 学习到该路由。
- 2 - 来源未知或不完整。如果路由通过 BGP [`output.redistribute`](/docs/cli-reference/routing/bgp/connection#output.redistribute) 学习到，RouterOS 会分配该值。

## 最佳路径选择 {#best-path-selection}

BGP 路由器可以从多个提供商接收全局路由表的多份副本，但默认情况下 BGP 只能有一条最佳路径。为选择最佳路由，BGP 使用 **最佳路径选择算法**。

The route is evaluated by the algorithm only if it is valid. In general, the route is considered valid if:

- The **NEXT_HOP** of the route is valid and reachable
- The **AS_PATH** received from external peers does not contain the local AS
- The route is not rejected by [routing filters](/docs/cli-reference/routing/filter/rule)

For more information read [nexthop selection and validation](/docs/user-guides/routing-and-networking-protocols/unicast/bgp/nexthop-selection).

The best path algorithm also compares routes received only by a **single BGP instance**. Routes installed by different BGP instances are compared by the general algorithm; i.e., route distances are compared, and the route with a lower distance is preferred.

If all the criteria are met, then the following actions take place:

1. The first path received is automatically considered the 'best path'. Any further received paths are compared to the first received to determine if the new path is better.
2. Prefer the path with the highest **WEIGHT**.
   This parameter is not a part of the BGP standard, it is invented to quickly locally select the best route. A parameter is local to the router (assigned with routing filters in the BGP input) and cannot be advertised. A route without assigned WEIGHT has a default value of 0.
3. Prefer the path with the highest **LOCAL_PREF**.
   This attribute is used only within an AS. A path without the LOCAL_PREF attribute has a value of 100 by default.
4. Prefer the path with the shortest **AS_PATH** (skipped if [`ignore-as-path-len`](/docs/cli-reference/routing/bgp/instance#ignore-as-path-len) is set to **yes**).  
   Each **AS_SET** counts as 1, regardless of the set size. The **AS_CONFED_SEQUENCE** and **AS_CONFED_SET** are not included in the **AS_PATH** length.
5. ~~Prefer the path that was locally originated via aggregate or BGP network~~
6. Prefer the path with the lowest [**ORIGIN** type](#route-origin).

   Interior Gateway Protocol (IGP) is lower than Exterior Gateway Protocol (EGP), and EGP is lower than INCOMPLETE.

   In other words, **IGP < EGP < INCOMPLETE**.
7. Prefer the path with the lowest **multi-exit discriminator** (MED).

   The router compares the MED attribute only for paths that have the same neighboring (leftmost) AS. Confederations are not considered when determining the neighboring AS.  
   Paths without an explicit MED value are treated with a MED of 0.
8. Prefer **eBGP** over **iBGP** paths.
9. If `multipath` is enabled, break here and consider paths equal. This will install BGP [ECMP](/docs/user-guides/routing-and-networking-protocols/routing-decision#multipath-ecmp-routes) routes.
10. Prefer the lowest **IGP metric**.
11. Prefer the route that comes from the BGP router with the lowest [**router ID**](/docs/cli-reference/routing/bgp/instance#router-id). If a route carries the **ORIGINATOR_ID** attribute, then the **ORIGINATOR_ID** is used instead of the router ID.
12. Prefer the route with the shortest **route reflection cluster list**. Routes without a cluster list are considered to have a cluster list of length 0.
13. Prefer the path that comes from the lowest neighbor address.

## Multiple instances

There might be a need to run multiple instances of BGP for instance‑dependent features like Layer3 VPN and [EVPN](/docs/user-guides/routing-and-networking-protocols/unicast/evpn). RouterOS allows you to add more than one instance in the [`/routing/bgp/instance`](/docs/cli-reference/routing/bgp/instance) menu.

Keep in mind that [best path selection](#best-path-selection) does not work on routes from different instances. Also, the default redistribution policy does not redistribute BGP routes received from sessions that do not belong to the same instance. In such cases, set [`output.redistribute`](/docs/cli-reference/routing/bgp/connection#output.redistribute)`=bgp` if such redistribution is needed.

## Supported standards

- [RFC 4271](https://tools.ietf.org/html/rfc4271) Border Gateway Protocol 4
- [RFC 4456](https://tools.ietf.org/html/rfc4456) BGP Route Reflection
- [RFC 5065](https://tools.ietf.org/html/rfc5065) Autonomous System Confederations for BGP
- [RFC 1997](https://tools.ietf.org/html/rfc1997) BGP Communities Attribute
- [RFC 8092](https://tools.ietf.org/html/rfc8092) BGP Large Communities
- [RFC 4360](https://tools.ietf.org/html/rfc4360), [5668](https://tools.ietf.org/html/rfc5668) BGP Extended Communities
- [RFC 2385](https://tools.ietf.org/html/rfc2385) TCP MD5 Authentication for BGPv4
- [RFC 5492](https://tools.ietf.org/html/rfc5492) Capabilities Advertisement with BGP-4
- [RFC 2918](https://tools.ietf.org/html/rfc2918) Route Refresh Capability
- [RFC 4760](https://tools.ietf.org/html/rfc4760) Multiprotocol Extensions for BGP-4
- [RFC 2545](https://tools.ietf.org/html/rfc2545) Use of BGP-4 Multiprotocol Extensions for IPv6 Inter-Domain Routing
- [RFC 4893](https://tools.ietf.org/html/rfc4893) BGP Support for Four-octet AS Number Space
- [RFC 4364](https://tools.ietf.org/html/rfc4364) BGP/MPLS IP Virtual Private Networks (VPNs)
- [RFC 4761](https://tools.ietf.org/html/rfc4761) Virtual Private LAN Service (VPLS) Using BGP for Auto-Discovery and Signalling
- draft-ietf-l2vpn-signaling-08 Cisco VPLS BGP-based auto-discovery
- [RFC 6286](https://tools.ietf.org/html/rfc6286) AS-wide Unique BGP Identifier for BGP-4
- [RFC 4273](https://tools.ietf.org/html/rfc4273) SNMP peer table monitoring (OID 1.3.6.1.2.1.15.3.1) (IPv4 only)
- [RFC 6793](https://www.rfc-editor.org/rfc/rfc6793) 4-byte ASN support and Aggregator attribute.
- [RFC 4486](https://datatracker.ietf.org/doc/html/rfc4486) Subcodes for BGP Cease Notification Message
- [RFC 4659](https://datatracker.ietf.org/doc/html/rfc4659) MPLS VPN Extension for IPv6
- [RFC 8950](https://datatracker.ietf.org/doc/html/rfc8950) Advertising IPv4 Network Layer Reachability Information (NLRI) with an IPv6 Next Hop
- [RFC 6811](https://datatracker.ietf.org/doc/html/rfc6811) BGP Prefix Origin Validation
- [RFC 6996](https://www.rfc-editor.org/rfc/rfc6996.html) Autonomous System (AS) Reservation for Private Use
- [RFC 9234](https://datatracker.ietf.org/doc/rfc9234/) Route Leak Prevention and Detection Using Roles in UPDATE and OPEN Messages
- [RFC 5549](https://datatracker.ietf.org/doc/html/rfc5549) Advertising IPv4 Network Layer Reachability Information with an IPv6 Next Hop
