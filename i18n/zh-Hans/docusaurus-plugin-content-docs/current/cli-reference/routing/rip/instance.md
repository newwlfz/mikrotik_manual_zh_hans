---
sidebar_key: "cli-reference/routing/rip/instance"
sidebar_position: 1
title: "instance"
source: https://manual.mikrotik.com/docs/cli-reference/routing/rip/instance
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## routing/rip/instance 
**类型：** Directory

RIP 实例。实例用于设置地址族、RIP 通告的路由以及路由过滤器。其接口在 `/routing/rip/interface-template` 中选择。请参阅 [RIP](/docs/user-guides/routing-and-networking-protocols/unicast)。

RIP 路由的最大度量值为 15。度量值大于 15 被视为“无穷大”，具有此类度量值的路由被视为不可达。因此，RIP 不能用于任意两台路由器之间跳数超过 15 的网络；使用大于 1 的 redistribute 度量值会进一步降低该最大跳数。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">实例名称。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">实例运行所在的 VRF 名称。模板的接口必须位于此 VRF 中。</ArgTableRow>
<ArgTableRow arg="afi" typ="enum (ip | ipv6)">
地址族：
- `ip`（默认）- 用于 IPv4 的 RIP 版本 2。
- `ipv6` - 用于 IPv6 的 RIPng。邻居使用其链路本地地址。
</ArgTableRow>
<ArgTableRow arg="in-filter-chain" typ="enum" unset="1">用于从邻居接收的路由的路由过滤链。被拒绝的路由会保留在 `/routing/route` 中并带有 `F`（filtered）标志，但不会被安装。</ArgTableRow>
<ArgTableRow arg="out-filter-select" typ="enum" unset="1"></ArgTableRow>
<ArgTableRow arg="out-filter-chain" typ="enum" unset="1">用于 RIP 通告的路由的路由过滤链，包括 `originate-default` 的默认路由。到达链末尾仍未 `accept` 的路由不会被通告。</ArgTableRow>
<ArgTableRow arg="redistribute" typ="ubit (connected, static, rip, ospf, isis, bgp, vpn, dhcp, fantasy, modem, bgp-mpls-vpn, slaac)" unset="1">RIP 通告的路由类型，例如 `connected,static`。重分发的路由以度量值 1 通告。若未设置 `redistribute=connected`，RIP 不会通告其接口所在网络。</ArgTableRow>
<ArgTableRow arg="originate-default" typ="enum (never | always | if-installed)" unset="1">
是否通告默认路由：
- `never` - 不通告默认路由。
- `always` - 始终通告默认路由。
- `if-installed` - 仅当路由器存在活动默认路由时才通告默认路由。
`out-filter-chain` 同样适用于该路由。
</ArgTableRow>
<ArgTableRow arg="route-timeout" typ="num">在无更新情况下，路由从路由表中删除并以度量值 16 通告所经过的时间（秒），取值范围 5 到 1800。默认值：180。</ArgTableRow>
<ArgTableRow arg="route-gc-timeout" typ="num">路由器在停止通告超时路由之前，继续以度量值 16 通告该路由的时间（秒），取值范围 5 到 1800。</ArgTableRow>
<ArgTableRow arg="update-interval" typ="num">更新间隔，单位为秒，范围为 1 到 1800。默认情况下，大约每 30 秒发送一次更新。</ArgTableRow>
<ArgTableRow arg="routing-table" typ="enum" unset="1">安装路由的路由表名称。</ArgTableRow>
</ArgTable>
