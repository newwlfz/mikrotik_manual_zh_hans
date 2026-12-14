---
title: "深入理解 BGP"
description: "BGP 协议基础概述。"
tags:
  - 'routing'
  - 'bgp'
source: https://manual.mikrotik.com/docs/7.24/user-guides/routing-and-networking-protocols/unicast/bgp/understanding-bgp
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T01:15:24.423Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "深入理解 BGP"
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

只有当路由有效时，算法才会对其进行评估。通常，满足以下条件时，该路由被视为有效：

- 路由的 **NEXT_HOP** 有效且可达
- 从外部对等体收到的 **AS_PATH** 不包含本地 AS
- 该路由未被[路由过滤器](/docs/cli-reference/routing/filter/rule)拒绝

更多信息请参阅 [下一跳选择与验证](/docs/user-guides/routing-and-networking-protocols/unicast/bgp/nexthop-selection)。

最佳路径算法还会比较仅由**单个 BGP 实例**收到的路由。由不同 BGP 实例安装的路由由通用算法进行比较；即比较路由距离，距离较小的路由优先。

如果满足所有条件，则执行以下操作：

1. 收到的第一条路径自动被视为“最佳路径”。后续收到的路径会与第一条收到的路径进行比较，以判断新路径是否更优。
2. 优先选择 **WEIGHT** 最高的路径。
   该参数不属于 BGP 标准，而是为了在本地快速选择最佳路由而引入的。该参数仅在本路由器有效（在 BGP 输入中通过路由过滤器分配），并且无法对外通告。未分配 WEIGHT 的路由默认值为 0。
3. 优先选择 **LOCAL_PREF** 最高的路径。
   该属性仅在 AS 内使用。没有 LOCAL_PREF 属性的路径默认值为 100。
4. 优先选择 **AS_PATH** 最短的路径（如果 [`ignore-as-path-len`](/docs/cli-reference/routing/bgp/instance#ignore-as-path-len) 设置为 **yes**，则跳过此项）。  
   无论集合大小如何，每个 **AS_SET** 都计为 1。**AS_CONFED_SEQUENCE** 和 **AS_CONFED_SET** 不计入 **AS_PATH** 长度。
5. ~~优先选择通过聚合或 BGP 网络在本地产生的路径~~
6. 优先选择 [**ORIGIN** 类型](#route-origin) 最低的路径。

   Interior Gateway Protocol（IGP）的优先级低于 Exterior Gateway Protocol（EGP），而 EGP 的优先级低于 INCOMPLETE。

   换言之，**IGP < EGP < INCOMPLETE**。
7. 优先选择 **多出口鉴别器**（MED）最低的路径。

   路由器仅对具有相同相邻（最左侧）AS 的路径比较 MED 属性。确定相邻 AS 时不考虑联盟。  
   没有显式 MED 值的路径按 MED 值为 0 处理。
8. 优先选择 **eBGP** 路径，而非 **iBGP** 路径。
9. 如果启用了 `multipath`，则在此处停止比较，并将路径视为相等。这会安装 BGP [ECMP](/docs/user-guides/routing-and-networking-protocols/routing-decision#multipath-ecmp-routes) 路由。
10. 优先选择 **IGP 度量值** 最低的路径。
11. 优先选择来自 [**路由器 ID**](/docs/cli-reference/routing/bgp/instance#router-id) 最低的 BGP 路由器的路由。如果路由带有 **ORIGINATOR_ID** 属性，则使用 **ORIGINATOR_ID** 代替路由器 ID。
12. 优先选择 **路由反射簇列表** 最短的路由。没有簇列表的路由视为其簇列表长度为 0。
13. 优先选择来自邻居地址最小的路径。

## 多实例 {#multiple-instances}

可能需要为依赖实例的功能（例如 Layer3 VPN 和 [EVPN](/docs/user-guides/routing-and-networking-protocols/unicast/evpn)）运行多个 BGP 实例。RouterOS 允许在 [`/routing/bgp/instance`](/docs/cli-reference/routing/bgp/instance) 菜单中添加多个实例。

请注意，[最佳路径选择](#best-path-selection) 不适用于来自不同实例的路由。此外，默认重分发策略不会重分发从不属于同一实例的会话接收的 BGP 路由。在这种情况下，如果需要此类重分发，请设置 [`output.redistribute`](/docs/cli-reference/routing/bgp/connection#output.redistribute)`=bgp`。

## 支持的标准 {#supported-standards}

- [RFC 4271](https://tools.ietf.org/html/rfc4271) Border Gateway Protocol 4
- [RFC 4456](https://tools.ietf.org/html/rfc4456) BGP 路由反射
- [RFC 5065](https://tools.ietf.org/html/rfc5065) 用于 BGP 的自治系统联盟
- [RFC 1997](https://tools.ietf.org/html/rfc1997) BGP 团体属性
- [RFC 8092](https://tools.ietf.org/html/rfc8092) BGP 大型团体
- [RFC 4360](https://tools.ietf.org/html/rfc4360)、[5668](https://tools.ietf.org/html/rfc5668) BGP 扩展团体
- [RFC 2385](https://tools.ietf.org/html/rfc2385) BGPv4 的 TCP MD5 认证
- [RFC 5492](https://tools.ietf.org/html/rfc5492) 使用 BGP-4 的能力通告
- [RFC 2918](https://tools.ietf.org/html/rfc2918) 路由刷新能力
- [RFC 4760](https://tools.ietf.org/html/rfc4760) BGP-4 的多协议扩展
- [RFC 2545](https://tools.ietf.org/html/rfc2545) 将 BGP-4 多协议扩展用于 IPv6 域间路由
- [RFC 4893](https://tools.ietf.org/html/rfc4893) BGP 对四字节 AS 号空间的支持
- [RFC 4364](https://tools.ietf.org/html/rfc4364) BGP/MPLS IP 虚拟专用网络（VPN）
- [RFC 4761](https://tools.ietf.org/html/rfc4761) 使用 BGP 进行自动发现和信令的虚拟专用局域网服务（VPLS）
- draft-ietf-l2vpn-signaling-08 Cisco VPLS 基于 BGP 的自动发现
- [RFC 6286](https://tools.ietf.org/html/rfc6286) BGP-4 的全 AS 唯一 BGP 标识符
- [RFC 4273](https://tools.ietf.org/html/rfc4273) SNMP 对等体表监控（OID 1.3.6.1.2.1.15.3.1）（仅 IPv4）
- [RFC 6793](https://www.rfc-editor.org/rfc/rfc6793) 4 字节 ASN 支持和 Aggregator 属性。
- [RFC 4486](https://datatracker.ietf.org/doc/html/rfc4486) BGP Cease 通知消息的子代码
- [RFC 4659](https://datatracker.ietf.org/doc/html/rfc4659) IPv6 的 MPLS VPN 扩展
- [RFC 8950](https://datatracker.ietf.org/doc/html/rfc8950) 使用 IPv6 下一跳通告 IPv4 网络层可达信息（NLRI）
- [RFC 6811](https://datatracker.ietf.org/doc/html/rfc6811) BGP 前缀源验证
- [RFC 6996](https://www.rfc-editor.org/rfc/rfc6996.html) 为私有用途保留自治系统（AS）
- [RFC 9234](https://datatracker.ietf.org/doc/rfc9234/) 在 UPDATE 和 OPEN 消息中使用角色进行路由泄漏预防和检测
- [RFC 5549](https://datatracker.ietf.org/doc/html/rfc5549) 使用 IPv6 下一跳通告 IPv4 网络层可达信息
