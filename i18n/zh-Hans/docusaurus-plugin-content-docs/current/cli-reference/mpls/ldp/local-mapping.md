---
sidebar_key: "cli-reference/mpls/ldp/local-mapping"
sidebar_position: 4
title: "local-mapping"
source: https://manual.mikrotik.com/docs/cli-reference/mpls/ldp/local-mapping
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## mpls/ldp/local-mapping 
**条件：** !smips
**类型：** 目录

此子菜单显示在路由器中本地绑定到路由的标签。如果无意动态使用 LDP，也可在此菜单中配置静态映射。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">绑定是否处于活动状态，以及能否将其选为转发候选。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">该条目是否为动态添加。</ArgTableRow>
<ArgTableRow arg="E" typ="egress">egress</ArgTableRow>
<ArgTableRow arg="G" typ="gateway">目标是否可通过网关到达。</ArgTableRow>
<ArgTableRow arg="L" typ="local">目标是否可在路由器本地到达。</ArgTableRow>
<ArgTableRow arg="V" typ="vpls">vpls</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="vrf" typ="enum" unset="1">此映射所属的 VRF 表名称。</ArgTableRow>
<ArgTableRow arg="dst-address" typ="address (flags=46/)" unset="1" mandatory="1">标签分配到的目标前缀。</ArgTableRow>
<ArgTableRow arg="label" typ="alt { label-enum: enum (expl-null | alert | expl-null6 | impl-null) { expl-null:0, alert:1, expl-null6:2, impl-null:3 }
, label-num: num [16 .. 1048576]
 }" mandatory="1">分配给目标的标签编号。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="adv-path" typ="string"></ArgTableRow>
<ArgTableRow arg="peers" typ="object { peer-id: composite { id: ipAddr
, namespace: num
 }
 }">此条目通告到的对等体的 IP 地址和标签空间。</ArgTableRow>
<ArgTableRow arg="pw-fec" typ="string"></ArgTableRow>
</ArgTable>
