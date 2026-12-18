---
sidebar_key: "cli-reference/routing/igmp-proxy/mfc"
sidebar_position: 2
title: "mfc"
source: https://manual.mikrotik.com/docs/cli-reference/routing/igmp-proxy/mfc
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T16:45:06.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## routing/igmp-proxy/mfc 
**类型：** 目录

组播转发缓存（MFC）状态。

RouterOS 支持 IGMP Proxy 的静态组播转发规则。如果添加了静态规则，该组的所有动态规则都将被忽略。仅当配置了 IGMP-proxy 接口（应设置上游和下游接口）时，这些规则才会生效，否则这些规则不会生效。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="A" typ="active">active</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="group" typ="ipAddr" mandatory="1">The multicast group address this rule applies to.</ArgTableRow>
<ArgTableRow arg="source" typ="ipAddr" mandatory="1">The multicast data originator address.</ArgTableRow>
<ArgTableRow arg="upstream-interface" typ="iface_enum" mandatory="1">The interface that is receiving stream data.</ArgTableRow>
<ArgTableRow arg="downstream-interfaces" typ="multi { interface: iface_enum
 }">The received stream will be sent out to the listed interfaces only.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="active-downstream-interfaces" typ="multi { interface: iface_enum
 }">The packet stream is going out of the router through this interface.</ArgTableRow>
<ArgTableRow arg="bytes" typ="num">The total amount of received multicast traffic.</ArgTableRow>
<ArgTableRow arg="packets" typ="num">The total amount of received multicast packets.</ArgTableRow>
<ArgTableRow arg="wrong-packets" typ="num">The total amount of received multicast packets that arrived on a wrong interface, for example, a multicast stream that is received on a downstream interface instead of an upstream interface.</ArgTableRow>
</ArgTable>
