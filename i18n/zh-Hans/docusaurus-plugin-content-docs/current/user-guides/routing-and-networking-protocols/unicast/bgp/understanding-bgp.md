---
sidebar_key: "user-guides/routing-and-networking-protocols/unicast/bgp/understanding-bgp"
sidebar_position: 1
title: "了解 BGP"
description: "RouterOS 中 BGP 的工作原理：术语、会话和消息、BGP 菜单、ORIGIN 属性、最佳路径选择步骤，以及路由器运行多个 BGP 实例时的变化。"
tags:
  - 'routing'
  - 'bgp'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/unicast/bgp/understanding-bgp
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "了解 BGP"
---

BGP（边界网关协议）是一种外部网关协议（EGP）。它在自治系统之间交换可达性信息：哪些前缀可以通过哪些自治系统序列到达。BGP 是一种路径向量协议。它不描述网络拓扑，因此适用于自治系统之间的路由、路由策略，以及路由服务器和信息馈送等特殊场景。在一个网络内部，由 [OSPF](/docs/user-guides/routing-and-networking-protocols/unicast/ospf) 等内部网关协议（IGP）寻找路由器之间的路径，而 BGP 通常运行在其之上。

:::note
BGP 在 SMIPS 设备（hAP lite、hAP lite TC 和 hAP mini）上不可用。
:::

## Terminology

- **AS**（自治系统）：由同一技术管理域管理、使用共同路由策略的一组路由器。
- **ASN**（AS 号）：AS 的标识符。公有 ASN 在全球范围内唯一，由区域互联网注册管理机构（例如 RIPE NCC）分配。私有 ASN（[RFC 6996](https://www.rfc-editor.org/rfc/rfc6996.html)）供内部使用。
- **AS path**：路由所经过的自治系统序列。
- **Path attributes**：随路由携带的信息（AS path、下一跳、origin、local preference、MED、团体属性等）。路由策略会读取并修改这些信息。
- **Routing policy**：决定路由器接受和通告哪些路由，以及在多条路径中优先选择哪一条的规则。在 RouterOS 中，[路由过滤器](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering)承载策略。
- **NLRI**（网络层可达性信息）：BGP 更新中携带的前缀。
- **IGP**（内部网关协议）：AS 内部的路由协议，例如 OSPF 或 IS-IS。
- **EGP**（外部网关协议）：自治系统之间的路由协议，例如 BGP。
- **eBGP**：不同自治系统中的对等体之间的会话。
- **iBGP**：同一自治系统中的对等体之间的会话。
- **Route reflector**（RR）：在其 iBGP 客户端之间传递路由的 iBGP 路由器，使客户端无需建立全互联的会话网格。
- **Route server**：通常位于互联网交换中心的 BGP 路由器，在其客户端之间传递路由，而自身不在转发路径上。
- **Loopback address**：不属于某条链路的 /32（IPv4）或 /128（IPv6）地址，配置在 `lo` 接口或不带端口的网桥上。

## 协议基础 {#protocol-basics}

BGP 运行在 TCP 上，端口为 179。TCP 连接建立后，对等体之间交换 OPEN 消息，其中携带 AS 号、BGP 标识符（router ID）、保持时间以及双方各自支持的能力（多协议扩展、路由刷新、四字节 AS 号、优雅重启等）。当双方都接受 OPEN 消息后，会话即建立。

随后，对等体通过 UPDATE 消息发送路由。UPDATE 消息携带前缀（NLRI）及其路径属性，或者撤销不再可达的前缀。在首次完整交换之后，BGP 只发送变化部分，因此不会定期刷新整张表。

KEEPALIVE 消息用于表明对等体仍然存活。如果在保持时间内没有收到任何消息，路由器将关闭会话。对等体使用双方 OPEN 消息中较小的保持时间；除非设置了 `keepalive-time`，否则 RouterOS 每隔保持时间的三分之一发送一次 KEEPALIVE。保持时间默认为 3 分钟，此时每分钟发送一次 KEEPALIVE。

NOTIFICATION 消息用于报告错误（例如 OPEN 消息中的角色不匹配），或报告关闭会话的管理原因（Cease，例如接收到的前缀超过限制）。收到 NOTIFICATION 后，会话关闭。

一个拥有多台 BGP 路由器的 AS 需要在其内部保持路由视图一致。该 AS 内的 BGP 路由器要么彼此全部运行 iBGP（全互联），要么与路由反射器建立对等关系。部分属性在 eBGP 会话和 iBGP 会话上的处理方式不同：例如，LOCAL_PREF 仅发送给 iBGP 对等体。

## RouterOS 中的 BGP 菜单 {#bgp-menus-in-routeros}

| 菜单 | 内容 |
| :-- | :-- |
| [`/routing/bgp/instance`](/docs/cli-reference/routing/bgp/instance) | BGP 发言者：AS 号、路由器 ID、最佳路径设置。 |
| [`/routing/bgp/connection`](/docs/cli-reference/routing/bgp/connection) | 对等体：地址、角色、地址族、过滤器以及要发布的内容。 |
| [`/routing/bgp/template`](/docs/cli-reference/routing/bgp/template) | 多个连接共用的参数。 |
| [`/routing/bgp/session`](/docs/cli-reference/routing/bgp/session) | 每个会话的只读状态，以及停止、清除和刷新会话的命令。 |
| [`/routing/bgp/advertisements`](/docs/cli-reference/routing/bgp/advertisements) | 路由器发送给每个对等体的路由的只读列表。 |

[Peering sessions](/docs/user-guides/routing-and-networking-protocols/unicast/bgp/peering-sessions) 页面介绍了如何配置这些会话。基于 BGP 的 VPN 服务有各自的菜单：[L3VPN](/docs/user-guides/routing-and-networking-protocols/vrf) 位于 `/routing/bgp/vpn`，[EVPN](/docs/user-guides/routing-and-networking-protocols/unicast/evpn) 位于 `/routing/bgp/evpn`，[VPLS](/docs/user-guides/routing-and-networking-protocols/mpls/vpls) 位于 `/routing/bgp/vpls`。

## 路由来源 {#route-origin}

首次将路由通告到 BGP 的路由器会设置其 ORIGIN 属性。该属性有三种取值：

- `igp`（0）：路由来自 AS 内部。对于通过连接的 [`output.network`](/docs/cli-reference/routing/bgp/connection#output.network) 地址列表通告的网络，RouterOS 会将其设置为该值。
- `egp`（1）：路由来自历史 EGP 协议。
- `incomplete`（2）：来源未知。对于通过 [`output.redistribute`](/docs/cli-reference/routing/bgp/connection#output.redistribute) 通告的路由（例如重分发的直连路由），RouterOS 会将其设置为该值。

路由过滤器可以使用 `set bgp-origin` 修改该值。

## 最佳路径选择 {#best-path-selection}

路由器可以接收同一前缀的多条路径，例如来自两个上游提供商。BGP 会为每个前缀选择一条最佳路径并将其提供给路由表；当不存在距离更小的路由时，路由表会安装该路径。默认情况下，BGP 会向其对等体通告活动路由。

只有有效路由才参与选择。以下情况不使用路由：

- 下一跳不可达（路由显示 `U` 不可达标志）。请参阅
  [下一跳选择](/docs/user-guides/routing-and-networking-protocols/unicast/bgp/nexthop-selection)。
- 其 AS 路径包含接收路由器的 AS 号，除非
  [`input.allow-as`](/docs/cli-reference/routing/bgp/connection#input.allow-as) 允许。
- 输入[路由过滤器](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering)拒绝该路由。

BGP 逐步比较同一 BGP 实例的有效路径。路径首次出现差异的步骤即决定结果：

1. 优先选择 WEIGHT 最高的路径。WEIGHT 是 RouterOS 的本地值，仅在本路由器生效：由输入路由过滤器设置（`set bgp-weight`），且从不对外通告。没有权重的路径权重为 0。
2. 优先选择 LOCAL_PREF 最高的路径。LOCAL_PREF 仅在 AS 内部使用。没有 LOCAL_PREF 的路径按 100 计算。
3. 优先选择 AS_PATH 最短的路径。若实例上将
   [`ignore-as-path-len`](/docs/cli-reference/routing/bgp/instance#ignore-as-path-len) 设置为
   `yes`，则跳过此步骤。每个 AS_SET 无论大小均按 1 计算。AS_CONFED_SEQUENCE 和 AS_CONFED_SET
   不计入。
4. 优先选择 ORIGIN 最低的路径：`igp` 优先于 `egp`，`egp` 优先于 `incomplete`。
5. 优先选择多出口鉴别器（MED）最低的路径。默认情况下，路由器仅在同一邻居 AS（路径中最左侧的 AS）的路径之间比较 MED。若将
   [`always-compare-med`](/docs/cli-reference/routing/bgp/instance#always-compare-med) 设置为
   `yes`，则比较所有路径的 MED。确定邻居 AS 时不考虑联盟。没有 MED 的路径按 MED 0 计算。
6. 优先选择 eBGP 路径而非 iBGP 路径。
7. 若实例上设置了 [`multipath`](/docs/cli-reference/routing/bgp/instance#multipath)，则在此停止：仍然相等的路径全部安装为
   [ECMP](/docs/user-guides/routing-and-networking-protocols/routing-decision#multipath-ecmp-routes) 路由，数量不超过配置的上限。
8. 优先选择到下一跳的 IGP 度量值最低的路径。
9. 优先选择来自
   [router ID](/docs/cli-reference/routing/bgp/instance#router-id) 最低的 BGP 路由器的路径。若路由携带
   ORIGINATOR_ID 属性，则使用 ORIGINATOR_ID 代替 router ID。
10. 优先选择路由反射 CLUSTER_LIST 最短的路径。没有 cluster list 的路由按长度 0 计算。
11. 优先选择邻居地址最低的路径。

已安装的路径在路由表中带有 `A`（active）标志；其他路径均为候选路径。
`/routing/route/print detail where dst-address=<prefix>` 会显示这些步骤所比较的属性
（`bgp.weight`、`.local-pref`、`.as-path`、`.origin`、`.med`）。
[路由选择与过滤](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering) 页面介绍了如何通过输入过滤器修改这些
属性，以及如何通告最佳路径之外的其他路径。

## 多实例 {#multiple-instances}

路由器可以在 [`/routing/bgp/instance`](/docs/cli-reference/routing/bgp/instance) 中运行多个 BGP 实例，例如为 VPN 服务运行一个单独的实例。以下两项工作按实例分别进行：

- 最佳路径选择只比较同一实例中的路径。来自两个实例的相同前缀的路径由通用的[路由选择](/docs/user-guides/routing-and-networking-protocols/routing-decision#route-selection)进行比较：距离较小者胜出，距离相等时两条路径都作为 ECMP 路由安装。
- 连接只通告其所属实例的路由。其他实例接收到的 BGP 路由不会被发送，除非该连接的 [`output.redistribute`](/docs/cli-reference/routing/bgp/connection#output.redistribute) 设置为 `bgp`。

## 支持的标准 {#supported-standards}

- [RFC 4271](https://tools.ietf.org/html/rfc4271) Border Gateway Protocol 4
- [RFC 4456](https://tools.ietf.org/html/rfc4456) BGP 路由反射
- [RFC 5065](https://tools.ietf.org/html/rfc5065) BGP 自治系统联盟
- [RFC 1997](https://tools.ietf.org/html/rfc1997) BGP 团体属性
- [RFC 8092](https://tools.ietf.org/html/rfc8092) BGP 大团体
- [RFC 4360](https://tools.ietf.org/html/rfc4360), [5668](https://tools.ietf.org/html/rfc5668) BGP 扩展团体
- [RFC 2385](https://tools.ietf.org/html/rfc2385) BGPv4 的 TCP MD5 认证
- [RFC 5492](https://tools.ietf.org/html/rfc5492) BGP-4 能力通告
- [RFC 2918](https://tools.ietf.org/html/rfc2918) 路由刷新能力
- [RFC 4760](https://tools.ietf.org/html/rfc4760) BGP-4 多协议扩展
- [RFC 2545](https://tools.ietf.org/html/rfc2545) 将 BGP-4 多协议扩展用于 IPv6 域间路由
- [RFC 4893](https://tools.ietf.org/html/rfc4893) BGP 对四字节 AS 号空间的支持
- [RFC 4364](https://tools.ietf.org/html/rfc4364) BGP/MPLS IP 虚拟专用网络（VPN）
- [RFC 4761](https://tools.ietf.org/html/rfc4761) 使用 BGP 进行自动发现和信令的虚拟专用局域网服务（VPLS）
- draft-ietf-l2vpn-signaling-08 Cisco VPLS 基于 BGP 的自动发现
- [RFC 6286](https://tools.ietf.org/html/rfc6286) BGP-4 的全 AS 唯一 BGP 标识符
- [RFC 4273](https://tools.ietf.org/html/rfc4273) SNMP 对等体表监控（OID 1.3.6.1.2.1.15.3.1）（仅 IPv4）
- [RFC 6793](https://www.rfc-editor.org/rfc/rfc6793) 4 字节 ASN 支持和 Aggregator 属性
- [RFC 4486](https://datatracker.ietf.org/doc/html/rfc4486) BGP Cease 通知消息的子码
- [RFC 4659](https://datatracker.ietf.org/doc/html/rfc4659) IPv6 的 MPLS VPN 扩展
- [RFC 8950](https://datatracker.ietf.org/doc/html/rfc8950) 使用 IPv6 下一跳通告 IPv4 网络层可达信息（NLRI）
- [RFC 6811](https://datatracker.ietf.org/doc/html/rfc6811) BGP 前缀源验证
- [RFC 6996](https://www.rfc-editor.org/rfc/rfc6996.html) 供私有使用的自治系统（AS）保留
- [RFC 9234](https://datatracker.ietf.org/doc/rfc9234/) 使用 UPDATE 和 OPEN 消息中的角色进行路由泄漏防护与检测
- [RFC 5549](https://datatracker.ietf.org/doc/html/rfc5549) 使用 IPv6 下一跳通告 IPv4 网络层可达信息
