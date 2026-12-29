---
sidebar_key: "user-guides/routing-and-networking-protocols/unicast/bgp"
title: "BGP"
description: "RouterOS 中的 BGP（Border Gateway Protocol）：协议的工作原理、如何配置 eBGP 和 iBGP 会话、路由反射器和 BGP unnumbered、下一跳的选择方式、使用 BGP roles 防止路由泄露，以及常见问题解答。"
tags:
  - 'routing'
  - 'bgp'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/unicast/bgp
captured_at: '2026-12-29T08:34:11.736Z'
translated_at: "2026-12-29T09:01:57.171Z"
translation_provider: "opencode-go"
translation_model: "beam-contributor"
translation_source: "llm"
---

RouterOS 为 IPv4 和 IPv6 实现 BGP-4，并为运行在 BGP 之上的 VPN 服务提供多协议扩展。
路由器运行一个或多个 BGP 实例，每个实例都有自己的 AS 号和路由器 ID，并为每个对等体或对等体组建立一个连接。路由过滤器决定接受和通告哪些路由。

先从 [了解 BGP](./bgp/understanding-bgp.md) 了解相关概念，再从 [对等会话](./bgp/peering-sessions.md) 了解配置。

要将网络连接到两个互联网提供商，请参阅 [使用 BGP 连接两个提供商](/docs/user-guides/routing-and-networking-protocols/unicast/bgp/two-providers)。

相关页面：[路由选择与过滤](../route-selection-and-filtering.md)（BGP 的路由过滤器）、[RPKI](./rpki.md)（来源和 ASPA 验证）、[EVPN](./evpn.md)、[VRF](../vrf.md)（L3VPN）和 [VPLS](../mpls/vpls.md)。

<DocCardList />
