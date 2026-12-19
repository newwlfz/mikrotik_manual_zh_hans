---
sidebar_key: "user-guides/routing-and-networking-protocols"
title: "路由和网络协议"
description: "RouterOS 中的路由：路由器如何选择路由、路由过滤器、策略路由、VRF 和 L3VPN、单播、MPLS 和组播协议、多核路由，以及从 RouterOS v6 到 v7 的变化。"
tags:
  - 'routing'
  - 'bgp'
  - 'ospf'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T11:41:27.419Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "路由和网络协议"
---

这些页面说明 RouterOS 如何选择和安装路由，以及如何配置路由协议。

| 任务 | 页面 | 菜单 |
| :-- | :-- | :-- |
| 了解路由器如何选择路由并解析其网关 | [路由决策](/docs/user-guides/routing-and-networking-protocols/routing-decision) | `/ip/route`, `/routing/route` |
| 接受、拒绝或更改协议接收和发送的路由 | [路由选择与过滤](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering) | `/routing/filter/rule` |
| 按源地址、接口或标记将流量通过另一个网关发送 | [策略路由](/docs/user-guides/routing-and-networking-protocols/policy-routing) | `/routing/table`, `/routing/rule` |
| 隔离开客户或服务的路由，并构建 L3VPN | [VRF](/docs/user-guides/routing-and-networking-protocols/vrf) | `/ip/vrf`, `/routing/bgp/vpn` |
| 为 VPN 服务选择路由标识符和路由目标 | [路由标识符与路由目标](/docs/user-guides/routing-and-networking-protocols/route-distinguisher-and-route-target) | `/routing/bgp/vpn` |
| 运行 BGP、OSPF、RIP、IS-IS、BFD、RPKI 或 EVPN | [单播](/docs/user-guides/routing-and-networking-protocols/unicast) | `/routing` |
| 使用 LDP 或 RSVP-TE 按标签交换数据包，并构建 VPLS | [MPLS](/docs/user-guides/routing-and-networking-protocols/mpls) | `/mpls` |
| 使用 PIM-SM 或 IGMP Proxy 路由组播 | [组播](/docs/user-guides/routing-and-networking-protocols/multicast) | `/routing/pimsm`, `/routing/igmp-proxy` |
| 查看路由进程并将 BGP 会话分散到各个 CPU 核心 | [路由协议多核支持](/docs/user-guides/routing-and-networking-protocols/routing-protocol-multi-core-support) | `/routing/stats/process` |
| 从 RouterOS v6 迁移路由配置 | [从 ROSv6 迁移到 ROSv7](/docs/user-guides/routing-and-networking-protocols/moving-from-rosv6-to-rosv7) | |

<DocCardList />
