---
sidebar_key: "user-guides/routing-and-networking-protocols/unicast"
title: "单播路由协议"
description: "RouterOS 中的单播路由协议：BGP、OSPF、RIP 和 IS-IS，用于快速故障检测的 BFD，RPKI 路由源验证，以及基于 VXLAN 的 BGP EVPN。"
tags:
  - 'routing'
  - 'bgp'
  - 'ospf'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/unicast
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
sidebar_label: "单播路由协议"
---

RouterOS 支持以下单播路由协议及相关服务：

| 任务 | 页面 | 菜单 |
| :-- | :-- | :-- |
| 与其他网络和提供商交换路由，并承载 VPN 路由 | [BGP](./unicast/bgp.md) | `/routing/bgp` |
| 在您的网络内使用链路状态协议进行路由，支持 IPv4（OSPFv2）和 IPv6（OSPFv3） | [OSPF](./unicast/ospf.md) | `/routing/ospf` |
| 在小型网络内使用距离矢量协议进行路由 | [RIP](./unicast/rip.md) | `/routing/rip` |
| 在您的网络内使用 IS-IS 进行路由 | [IS-IS](./unicast/is-is.md) | `/routing/isis` |
| 快速检测 BGP、OSPF、RIP 和静态路由的邻居或路径故障 | [BFD](./unicast/bfd.md) | `/routing/bfd` |
| 拒绝源 AS 无效的 BGP 路由 | [RPKI](./unicast/rpki.md) | `/routing/rpki` |
| 使用 BGP EVPN 和 VXLAN 在路由网络上扩展二层网络 | [EVPN](./unicast/evpn.md) | `/routing/bgp/evpn` |

路由器如何在来自这些协议的路由之间进行选择，在[路由决策](./routing-decision.md)中说明；如何过滤这些路由，在[路由选择与过滤](./route-selection-and-filtering.md)中说明。

<DocCardList />
