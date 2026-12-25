---
sidebar_key: "user-guides/routing-and-networking-protocols/multicast"
title: "组播路由协议"
description: "RouterOS 中的组播：使用 PIM-SM 路由组播，通过 IGMP Proxy 从一个上游接口转发，并使用组管理协议加入组以进行测试。"
tags:
  - 'multicast-routing'
  - 'igmp'
  - 'pim'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/multicast
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
sidebar_label: "组播路由协议"
---

RouterOS 通过两种方式在网络之间转发 IP 组播，并且可以作为组播接收方用于测试：

| 任务 | 页面 | 菜单 |
| :-- | :-- | :-- |
| Route multicast between networks and routers, IPv4 and IPv6 | [PIM-SM](./multicast/pim-sm.md) | `/routing/pimsm` |
| Forward IPv4 multicast from one upstream interface (for example IPTV from the WAN) to the LAN | [IGMP Proxy](./multicast/igmp-proxy.md) | `/routing/igmp-proxy` |
| Make an interface join multicast groups (IGMP and MLD), to test routing or snooping | [组管理协议](./multicast/group-management-protocol.md) | `/routing/gmp` |

在同一个二层网络内，组播不需要路由。要将其限制到有接收者的网桥端口上，请参阅
[IGMP/MLD snooping](../../bridging-and-switching/user-guides/bridge-igmp-mld-snooping.md)。

<DocCardList />
