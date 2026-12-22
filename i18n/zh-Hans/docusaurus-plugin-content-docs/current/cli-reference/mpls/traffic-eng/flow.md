---
sidebar_key: "cli-reference/mpls/traffic-eng/flow"
sidebar_position: 1
title: "flow"
source: https://manual.mikrotik.com/docs/cli-reference/mpls/traffic-eng/flow
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## mpls/traffic-eng/flow
**条件：** !smips
**类型：** 目录

起始于、途经或终止于路由器的 RSVP-TE 会话。请参阅[流量工程](../../../user-guides/routing-and-networking-protocols.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="N" typ="ingress">路由器是会话的头端。</ArgTableRow>
<ArgTableRow arg="E" typ="egress">路由器是会话的尾端。</ArgTableRow>
<ArgTableRow arg="F" typ="forwarding"></ArgTableRow>
<ArgTableRow arg="R" typ="reservation">该会话具有预留。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="vrf" typ="enum"></ArgTableRow>
<ArgTableRow arg="session" typ="string">RSVP 会话：目标地址、隧道 ID 和源地址。</ArgTableRow>
<ArgTableRow arg="sender" typ="string">会话的发送方及其 LSP ID。</ArgTableRow>
<ArgTableRow arg="label" typ="num"></ArgTableRow>
<ArgTableRow arg="out-labels" typ="multi { array-id, out-label: num
 }"></ArgTableRow>
<ArgTableRow arg="out-nexthop" typ="address (flags=46i)"></ArgTableRow>
<ArgTableRow arg="bw" typ="num">保留带宽。</ArgTableRow>
<ArgTableRow arg="style" typ="enum (unknown | shared | fixed) { unknown:0, shared:1, fixed:2 }"></ArgTableRow>
<ArgTableRow arg="psb" typ="string"></ArgTableRow>
<ArgTableRow arg="blockade" typ="string"></ArgTableRow>
<ArgTableRow arg="resv" typ="string"></ArgTableRow>
<ArgTableRow arg="rsb" typ="string"></ArgTableRow>
</ArgTable>
