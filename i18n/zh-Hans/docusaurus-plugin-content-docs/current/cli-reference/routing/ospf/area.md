---
sidebar_key: "cli-reference/routing/ospf/area"
title: "area"
source: https://manual.mikrotik.com/docs/cli-reference/routing/ospf/area
captured_at: '2026-12-21T10:04:37.938Z'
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
<ArgTableRow arg="no-summaries" typ="switch">标志参数，若设置，则该区域不会在 stub 区域中泛洪 summary LSA。在 stub 区域的 ABR 上设置后，该区域不会接收区域间路由，仅接收其区域内路由以及 ABR 在设置了 `default-cost` 时生成的默认路由（即 totally stubby 区域）。</ArgTableRow>
<ArgTableRow arg="default-cost" typ="num" unset="1">注入该区域的 LSA 的默认开销。如果未设置该值，则不会生成 stub 区域的 type-3 默认 LSA。当 `default-cost=10` 时，ABR 会向 stub 区域生成一条 type-3 `0.0.0.0/0` LSA，度量值为 10。</ArgTableRow>
<ArgTableRow arg="nssa-translator" typ="enum (candidate | no | yes)" unset="1">
该参数指示将使用哪个 ABR 作为从 `type-7` 到 `type-5` LSA 的转换器。仅当区域类型为 NSSA 时适用。
- `yes` - 路由器始终执行转换。在多个 ABR 上设置为 `yes` 时，每个 ABR 都会执行转换。
- `no` - 路由器从不执行转换。
- `candidate` - OSPF 从候选 ABR 中选举一个执行转换：即 Router ID 最高的那个。
如果未设置，ABR 将充当候选者。
</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="transit-capable" typ="bool"></ArgTableRow>
</ArgTable>
