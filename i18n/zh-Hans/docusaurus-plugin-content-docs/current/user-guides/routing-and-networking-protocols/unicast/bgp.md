---
sidebar_key: "user-guides/routing-and-networking-protocols/unicast/bgp"
title: "BGP"
description: "RouterOS 中的 BGP（Border Gateway Protocol）：协议的工作原理、如何配置 eBGP 和 iBGP 会话、路由反射器和 BGP unnumbered、下一跳的选择方式、使用 BGP roles 防止路由泄露，以及常见问题解答。"
tags:
  - 'routing'
  - 'bgp'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/unicast/bgp
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T11:41:27.419Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

RouterOS 为 IPv4 和 IPv6 实现 BGP-4，并为运行在 BGP 之上的 VPN 服务提供多协议扩展。
路由器运行一个或多个 BGP 实例，每个实例都有自己的 AS 号和路由器 ID，并为每个对等体或对等体组建立一个连接。路由过滤器决定接受和通告哪些路由。

先从 [Understanding BGP](/docs/user-guides/routing-and-networking-protocols/unicast/bgp/understanding-bgp) 了解相关概念，再从 [Peering sessions](/docs/user-guides/routing-and-networking-protocols/unicast/bgp/peering-sessions) 了解配置。

相关页面：[Route selection and filtering](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering)（BGP 的路由过滤器）、[RPKI](/docs/user-guides/routing-and-networking-protocols/unicast/rpki)（来源和 ASPA 验证）、[EVPN](/docs/user-guides/routing-and-networking-protocols/unicast/evpn)、[VRF](/docs/user-guides/routing-and-networking-protocols/vrf)（L3VPN）和 [VPLS](/docs/user-guides/routing-and-networking-protocols/mpls/vpls)。

<DocCardList />
