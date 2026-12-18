---
sidebar_key: "cli-reference/routing/rip/instance"
sidebar_position: 1
title: "instance"
source: https://manual.mikrotik.com/docs/cli-reference/routing/rip/instance
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T18:50:55.895Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## routing/rip/instance 
**类型：** 目录

RIP 实例。实例用于设置地址族、RIP 通告的路由以及路由过滤器。其接口在 `/routing/rip/interface-template` 中选择。请参阅 [RIP](/docs/user-guides/routing-and-networking-protocols/unicast)。

RIP 路由的最大度量值为 15。度量值大于 15 被视为“无穷大”，具有此类度量值的路由被视为不可达。因此，RIP 不能用于任意两台路由器之间跳数超过 15 的网络；使用大于 1 的 redistribute 度量值会进一步降低该最大跳数。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">Name of the instance.</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">Name of the VRF the instance runs in. The interfaces of the templates must be in this VRF.</ArgTableRow>
<ArgTableRow arg="afi" typ="enum (ip | ipv6)">
Address family:
- `ip` (default) - RIP version 2 for IPv4.
- `ipv6` - RIPng for IPv6. Neighbors use their link-local addresses.
</ArgTableRow>
<ArgTableRow arg="in-filter-chain" typ="enum" unset="1">Routing filter chain for the routes received from neighbors. A rejected route stays in `/routing/route` with the `F` (filtered) flag and is not installed.</ArgTableRow>
<ArgTableRow arg="out-filter-select" typ="enum" unset="1"></ArgTableRow>
<ArgTableRow arg="out-filter-chain" typ="enum" unset="1">Routing filter chain for the routes RIP advertises, including the default route of `originate-default`. A route that reaches the end of the chain without `accept` is not advertised.</ArgTableRow>
<ArgTableRow arg="redistribute" typ="ubit (connected, static, rip, ospf, isis, bgp, vpn, dhcp, fantasy, modem, bgp-mpls-vpn, slaac)" unset="1">Route types RIP advertises, for example `connected,static`. A redistributed route is advertised with metric 1. RIP does not advertise the networks of its interfaces without `redistribute=connected`.</ArgTableRow>
<ArgTableRow arg="originate-default" typ="enum (never | always | if-installed)" unset="1">
Whether to advertise a default route:
- `never` - Do not advertise a default route.
- `always` - Always advertise a default route.
- `if-installed` - Advertise a default route only when the router has an active default route.
The `out-filter-chain` also applies to this route.
</ArgTableRow>
<ArgTableRow arg="route-timeout" typ="num">Time in seconds without an update after which a route is removed from the routing table and advertised with metric 16, 5 to 1800. Default: 180.</ArgTableRow>
<ArgTableRow arg="route-gc-timeout" typ="num">Time in seconds the router keeps advertising a timed-out route with metric 16 before it stops advertising it, 5 to 1800.</ArgTableRow>
<ArgTableRow arg="update-interval" typ="num">Interval between updates in seconds, 1 to 1800. By default updates are sent about every 30 seconds.</ArgTableRow>
<ArgTableRow arg="routing-table" typ="enum" unset="1">Routing table name where routes will be installed.</ArgTableRow>
</ArgTable>
