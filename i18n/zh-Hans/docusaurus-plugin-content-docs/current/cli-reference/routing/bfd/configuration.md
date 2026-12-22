---
sidebar_key: "cli-reference/routing/bfd/configuration"
sidebar_position: 2
title: "configuration"
source: https://manual.mikrotik.com/docs/cli-reference/routing/bfd/configuration
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/bfd/configuration
**类型：** 目录

用于允许或禁止 BFD 会话并设置其计时器的条目。由 BGP、OSPF、RIP 或静态路由发起的会话，仅在某个条目允许时才会运行。条目按顺序检查，由第一个匹配的条目决定。没有任何条目匹配的会话处于非活动状态。请参阅 [BFD](../../../user-guides/routing-and-networking-protocols/unicast.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="vrf" typ="enum" unset="1">该条目所匹配会话的 VRF。不带 `vrf` 的条目会匹配所有 VRF 中的会话。</ArgTableRow>
<ArgTableRow arg="interfaces" typ="object { interface: iface_enum
 }" unset="1">该条目所匹配的单跳会话的接口或接口列表，例如 `ether2` 或内置的 `static` 列表。多跳会话没有接口，因此不会匹配。</ArgTableRow>
<ArgTableRow arg="addresses" typ="object { address: alt { ipv6: ip6Prefix
, ip: ipPrefix
 }
 }" unset="1">该条目所匹配会话的邻居地址或前缀。可匹配单跳和多跳会话。</ArgTableRow>
<ArgTableRow arg="address-list" typ="enum" unset="1">包含该条目所匹配会话的邻居地址的防火墙地址列表。可匹配单跳和多跳会话。</ArgTableRow>
<ArgTableRow arg="min-tx" typ="time" unset="1">期望的发送间隔：此路由器希望发送控制数据包的频率。实际使用的间隔取该值与邻居的 `min-rx` 中的较大值。最大为 4294 秒。默认：200ms。</ArgTableRow>
<ArgTableRow arg="min-rx" typ="time" unset="1">要求的最小接收间隔：此路由器接受邻居控制数据包的最短间隔。邻居的发送速度不会快于该间隔。最大为 4294 秒。默认：200ms。</ArgTableRow>
<ArgTableRow arg="multiplier" typ="num" unset="1">发送给邻居的检测倍数。当邻居在 `multiplier` 倍其接收间隔（即其 `hold-time`）内未收到数据包时，会宣告会话失效。此路由器自身的检测时间使用邻居的倍数。1 到 255。默认：5。</ArgTableRow>
<ArgTableRow arg="forbid-bfd" typ="bool" unset="1">设为 `yes` 时，该条目匹配的会话将被禁止：这些会话保持非活动状态，并带有注释 `BFD forbidden for interface` 或 `BFD forbidden for destination address`。默认：no。</ArgTableRow>
<ArgTableRow arg="keyring" typ="enum" mandatory="1"></ArgTableRow>
</ArgTable>
