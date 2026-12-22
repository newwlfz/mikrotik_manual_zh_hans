---
title: "evpn"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/routing/bgp/evpn
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## routing/bgp/evpn
**条件：** !smips
**类型：** 目录

请参阅 EVPN 文档。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" unset="1"></ArgTableRow>
<ArgTableRow arg="instance" typ="enum" mandatory="1">此 EVPN 所分配的 BGP 实例。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum" unset="1">此 EVPN 实例将使用的 VRF 表名称。</ArgTableRow>
<ArgTableRow arg="rd" typ="address (flags=R)" unset="1">指定附加到路由上的值，以便接收路由器能够区分否则可能看起来相同的通告。用于区分使用重叠 IP 范围的租户。还可用于简化 Virtual Network 内的收敛和冗余。MLAG 对的 RD 也应保持唯一。</ArgTableRow>
<ArgTableRow arg="vni" typ="object { range: range
 }" unset="1">虚拟网络标识符的范围。</ArgTableRow>
<ArgTableRow arg="import.route-targets" typ="object { route-target: address (flags=R)
 }" unset="1">用于导入 EVPN 路由的路由目标列表。</ArgTableRow>
<ArgTableRow arg="export.route-targets" typ="object { route-target: address (flags=R)
 }" unset="1">导出时将添加到 EVPN 路由的路由目标列表。</ArgTableRow>
</ArgTable>
