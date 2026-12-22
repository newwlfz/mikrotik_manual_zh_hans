---
sidebar_key: "cli-reference/mpls/forwarding-table"
sidebar_position: 1
title: "forwarding-table"
source: https://manual.mikrotik.com/docs/cli-reference/mpls/forwarding-table
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## mpls/forwarding-table 
**条件：** !smips
**类型：** 目录

路由器用于收到的带标签数据包的标签交换条目。请参阅 [LDP](./ldp.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="L" typ="ldp">该条目来自 LDP。</ArgTableRow>
<ArgTableRow arg="P" typ="vpn"></ArgTableRow>
<ArgTableRow arg="T" typ="traffic-eng"></ArgTableRow>
<ArgTableRow arg="V" typ="vpls">该条目是 VPLS 接口的伪线标签。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="label" typ="enum (expl-null | alert | expl-null6 | impl-null) { expl-null:0, alert:1, expl-null6:2, impl-null:3 }">该条目的入标签。</ArgTableRow>
<ArgTableRow arg="type" typ="enum (ldp | vpn | traffic-eng | vpls)"></ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">前缀的 VRF。</ArgTableRow>
<ArgTableRow arg="prefix" typ="address (flags=46/)">标签所属的目标前缀。</ArgTableRow>
<ArgTableRow arg="nexthops" typ="object { label: enum (expl-null | alert | expl-null6 | impl-null) { expl-null:0, alert:1, expl-null6:2, impl-null:3 }
, nh: address
, interface: iface_enum
 }">该标签的下一跳：出标签（`impl-null` 表示路由器移除标签并在不带标签的情况下发送数据包）、下一跳地址和接口。</ArgTableRow>
<ArgTableRow arg="te-sender" typ="string"></ArgTableRow>
<ArgTableRow arg="te-session" typ="string"></ArgTableRow>
<ArgTableRow arg="vpls" typ="iface_enum">接收带有此标签的数据包的 VPLS 接口。</ArgTableRow>
</ArgTable>
