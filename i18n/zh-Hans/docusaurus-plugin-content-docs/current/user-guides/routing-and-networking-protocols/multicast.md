---
sidebar_key: "user-guides/routing-and-networking-protocols/multicast"
title: "组播路由协议"
description: "RouterOS 中的组播：使用 PIM-SM 路由组播，通过 IGMP Proxy 从一个上游接口转发，并使用组管理协议加入组以进行测试。"
tags:
  - 'multicast-routing'
  - 'igmp'
  - 'pim'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/multicast
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T11:12:45.709Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "组播路由协议"
---

RouterOS 通过两种方式在网络之间转发 IP 组播，并且可以作为组播接收方用于测试：

| Task | Page | Menu |
| :-- | :-- | :-- |
| Route multicast between networks and routers, IPv4 and IPv6 | [PIM-SM](/docs/user-guides/routing-and-networking-protocols/multicast/pim-sm) | `/routing/pimsm` |
| Forward IPv4 multicast from one upstream interface (for example IPTV from the WAN) to the LAN | [IGMP Proxy](/docs/user-guides/routing-and-networking-protocols/multicast/igmp-proxy) | `/routing/igmp-proxy` |
| Make an interface join multicast groups (IGMP and MLD), to test routing or snooping | [Group Management Protocol](/docs/user-guides/routing-and-networking-protocols/multicast/group-management-protocol) | `/routing/gmp` |

在同一个二层网络内，组播不需要路由。要将其限制到有接收者的网桥端口上，请参阅
[IGMP/MLD snooping](/docs/bridging-and-switching/user-guides/bridge-igmp-mld-snooping)。

<DocCardList />
