---
sidebar_key: "cli-reference/routing/igmp-proxy/mfc"
sidebar_position: 2
title: "mfc"
source: https://manual.mikrotik.com/docs/cli-reference/routing/igmp-proxy/mfc
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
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
<ArgTableRow arg="group" typ="ipAddr" mandatory="1">该规则适用的组播组地址。</ArgTableRow>
<ArgTableRow arg="source" typ="ipAddr" mandatory="1">组播数据源地址。</ArgTableRow>
<ArgTableRow arg="upstream-interface" typ="iface_enum" mandatory="1">接收流数据的接口。</ArgTableRow>
<ArgTableRow arg="downstream-interfaces" typ="multi { interface: iface_enum
 }">接收到的流将仅发送到列出的接口。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="active-downstream-interfaces" typ="multi { interface: iface_enum
 }">数据包流通过该接口从路由器发出。</ArgTableRow>
<ArgTableRow arg="bytes" typ="num">接收到的组播流量总量。</ArgTableRow>
<ArgTableRow arg="packets" typ="num">接收到的组播数据包总量。</ArgTableRow>
<ArgTableRow arg="wrong-packets" typ="num">接收到的组播数据包中到达错误接口的总量，例如，组播流从下游接口而非上游接口接收。</ArgTableRow>
</ArgTable>
