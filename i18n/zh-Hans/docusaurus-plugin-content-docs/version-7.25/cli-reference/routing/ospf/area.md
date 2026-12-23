---
title: "area"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/routing/ospf/area
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## routing/ospf/area 
**类型：** Directory

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
<ArgTableRow arg="T" typ="transit-capable">transit-capable</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">区域名称</ArgTableRow>
<ArgTableRow arg="instance" typ="enum" mandatory="1">该区域所属的 OSPF 实例的名称。</ArgTableRow>
<ArgTableRow arg="area-id" typ="ipAddr">OSPF 区域标识符。如果路由器在多个区域中包含网络，则必须始终存在一个 `area-id=0.0.0.0` 的区域（骨干区域）。骨干区域始终包含所有区域边界路由器。骨干区域负责在非骨干区域之间分发路由信息。骨干区域必须连续，即不得存在断开的部分。但是，区域边界路由器无需与骨干区域物理连接——可通过虚链路模拟与其连接。</ArgTableRow>
<ArgTableRow arg="type" typ="enum (default | stub | nssa)">区域类型。有关区域类型的详情，请参阅 [OSPF 用户指南](/docs/user-guides/routing-and-networking-protocols/unicast/ospf/areas-and-virtual-links)。</ArgTableRow>
<ArgTableRow arg="no-summaries" typ="switch">标志参数，设置后该区域将不会在存根区域中泛洪汇总 LSA。</ArgTableRow>
<ArgTableRow arg="default-cost" typ="num" unset="1">注入到该区域的 LSA 的默认开销。如果未设置该值，则不会生成存根区域 type-3 默认 LSA。</ArgTableRow>
<ArgTableRow arg="nssa-translator" typ="enum (candidate | no | yes)" unset="1">
该参数指示哪个 ABR 将用作从 `type-7` 到 `type-5` LSA 的转换器。仅当区域类型为 NSSA 时适用。
- yes - 路由器将始终用作转换器。
- no - 路由器将永远不会用作转换器。
- candidate - OSPF 选举一个候选路由器作为转换器。
</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="transit-capable" typ="bool"></ArgTableRow>
</ArgTable>
