---
sidebar_key: "cli-reference/routing/isis/instance"
sidebar_position: 1
title: "instance"
source: https://manual.mikrotik.com/docs/cli-reference/routing/isis/instance
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## routing/isis/instance 
**类型：** Directory

IS-IS 实例。一个实例保存路由器的区域和 system ID，以及两个级别的设置。接口通过 [`/routing/isis/interface-template`](/docs/cli-reference/routing/isis/interface-template) 加入实例。更改实例的属性会重启该实例：其邻接关系会重新建立，路由也会重新计算。请参阅 [IS-IS](/docs/user-guides/routing-and-networking-protocols/unicast/is-is)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">实例的名称。接口模板会引用该名称。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum"></ArgTableRow>
<ArgTableRow arg="afi" typ="ubit (ip, ipv6)">实例路由的地址族：`ip`、`ipv6` 或两者（`afi=ip,ipv6`）。两个地址族使用相同的邻接关系。IPv6 路由使用邻居的链路本地地址作为网关。</ArgTableRow>
<ArgTableRow arg="system-id" typ="string">路由器的系统 ID：6 个字节，写作三组四位十六进制数字，例如 `0000.0000.0001`。</ArgTableRow>
<ArgTableRow arg="areas" typ="multi { area: string
 }">区域地址：AFI 字节和两字节区域 ID，例如 `49.0001`。L1 邻接关系仅在区域相同的路由器之间形成。</ArgTableRow>
<ArgTableRow arg="areas-max" typ="num"></ArgTableRow>
<ArgTableRow arg="in-filter-chain" typ="enum" unset="1">在路由器安装 IS-IS 路由之前，对其应用路由过滤链。被拒绝的路由仍保留在 `/routing/route` 中，并带有 `F` 标志。LSP 仍会泛洪，因此该过滤器只改变本路由器的路由表。</ArgTableRow>
<ArgTableRow arg="metric-type" typ="enum (old | wide | both)" unset="1">
承载 LSP 中度量值的 TLV。
- `old` - 仅窄度量（TLV 2 和 128）。
- `wide` - 仅宽度量（TLV 22 和 135）。
- `both` - 两者兼有。
未设置时，路由器同时发送两者。
</ArgTableRow>
<ArgTableRow arg="l1.redistribute" typ="ubit (connected, static, rip, ospf, bgp, vpn, dhcp, fantasy, modem, bgp-mpls-vpn, slaac)" unset="1">路由器在 Level 1 通告其路由的路由来源。</ArgTableRow>
<ArgTableRow arg="l1.out-filter-select" typ="enum" unset="1"></ArgTableRow>
<ArgTableRow arg="l1.out-filter-chain" typ="enum" unset="1"></ArgTableRow>
<ArgTableRow arg="l1.originate-default" typ="enum (never | always | if-installed)" unset="1">
路由器是否在 Level 1 通告默认路由。
- `always` - 始终通告。
- `if-installed` - 仅当路由器自身具有活动默认路由时通告。
- `never` - 从不通告。
未设置时，路由器不通告默认路由。
</ArgTableRow>
<ArgTableRow arg="l1.lsp-max-size" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="l1.lsp-max-age" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="l1.lsp-update-interval" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="l1.lsp-refresh-interval" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="l2.redistribute" typ="ubit (connected, static, rip, ospf, bgp, vpn, dhcp, fantasy, modem, bgp-mpls-vpn, slaac)" unset="1">路由器在 Level 2 通告其路由的路由源。</ArgTableRow>
<ArgTableRow arg="l2.out-filter-select" typ="enum" unset="1"></ArgTableRow>
<ArgTableRow arg="l2.out-filter-chain" typ="enum" unset="1"></ArgTableRow>
<ArgTableRow arg="l2.originate-default" typ="enum (never | always | if-installed)" unset="1">
路由器是否在 Level 2 通告默认路由。
- `always` - 始终通告。
- `if-installed` - 仅当路由器自身存在活动默认路由时通告。
- `never` - 从不通告。
未设置时，路由器不通告默认路由。
</ArgTableRow>
<ArgTableRow arg="l2.lsp-max-size" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="l2.lsp-max-age" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="l2.lsp-update-interval" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="l2.lsp-refresh-interval" typ="num" unset="1"></ArgTableRow>
</ArgTable>
