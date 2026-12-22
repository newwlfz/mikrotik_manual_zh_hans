---
sidebar_key: "cli-reference/routing/bgp/advertisements"
sidebar_position: 1
title: "advertisements"
source: https://manual.mikrotik.com/docs/cli-reference/routing/bgp/advertisements
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/bgp/advertisements 
**条件：** !smips
**类型：** 目录

路由器向其 BGP 对等体发送的路由（只读），每条路由和每个会话各占一个条目。`print` 显示前缀、会话和下一跳，`print detail` 还会显示已发送的属性。该列表不需要 `output.keep-sent-attributes`。请参阅[对等会话](../../../user-guides/routing-and-networking-protocols/unicast/bgp/peering-sessions.md)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="peer" typ="enum">路由发送到的会话，例如 `toR2-1`。</ArgTableRow>
<ArgTableRow arg="dst" typ="address (flags=46/R)">目标前缀。</ArgTableRow>
<ArgTableRow arg="afi" typ="enum (ip | ipv6 | l2vpn | l2vpn-cisco | vpnv4 | vpnv6)">路由的地址族。</ArgTableRow>
<ArgTableRow arg="local-pref" typ="num">发送的 LOCAL_PREF。仅 iBGP 会话会收到该值。</ArgTableRow>
<ArgTableRow arg="med" typ="num"></ArgTableRow>
<ArgTableRow arg="nexthop" typ="multi { prefix: address (flags=46)
 }">发送到对等体的 NEXT_HOP。</ArgTableRow>
<ArgTableRow arg="nlri" typ="multi { prefix: address (flags=46i/SR)
 }"></ArgTableRow>
<ArgTableRow arg="withdrawn" typ="multi { prefix: address (flags=46i/SR)
 }"></ArgTableRow>
<ArgTableRow arg="origin" typ="num">发送的 ORIGIN：0（IGP）、1（EGP）或 2（incomplete）。</ArgTableRow>
<ArgTableRow arg="as-path" typ="multi { value: string
 }">发送的 AS_PATH，例如 `sequence 65531`。</ArgTableRow>
<ArgTableRow arg="as4-path" typ="multi { value: string
 }"></ArgTableRow>
<ArgTableRow arg="communities" typ="multi { value: string
 }"></ArgTableRow>
<ArgTableRow arg="ext-communities" typ="multi { value: string
 }"></ArgTableRow>
<ArgTableRow arg="large-communities" typ="multi { value: string
 }"></ArgTableRow>
<ArgTableRow arg="atomic-aggregate" typ="bool"></ArgTableRow>
<ArgTableRow arg="aggregator" typ="string"></ArgTableRow>
<ArgTableRow arg="as4-aggregator" typ="string"></ArgTableRow>
<ArgTableRow arg="originator-id" typ="ipAddr">在反射路由上发送的 ORIGINATOR_ID。</ArgTableRow>
<ArgTableRow arg="cluster-list" typ="multi { value: ipAddr
 }">反射路由上发送的 CLUSTER_LIST。</ArgTableRow>
<ArgTableRow arg="igp-metric" typ="num"></ArgTableRow>
<ArgTableRow arg="otc" typ="num">发送 Only to Customer (OTC) 属性（RFC 9234）：如果路由器在此会话上添加了本地 AS 号（面向客户、横向对等体或路由服务器客户端），则发送该本地 AS 号；否则发送该路由原有的值。</ArgTableRow>
</ArgTable>
