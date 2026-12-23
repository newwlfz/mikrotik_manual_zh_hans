---
sidebar_key: "cli-reference/routing/ospf/lsa"
sidebar_position: 5
title: "lsa"
source: https://manual.mikrotik.com/docs/cli-reference/routing/ospf/lsa
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## routing/ospf/lsa 
**类型：** Directory

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="S" typ="self-originated">该 LSA 是否由路由器自身发起。</ArgTableRow>
<ArgTableRow arg="F" typ="flushing">flushing</ArgTableRow>
<ArgTableRow arg="W" typ="wraparound">wraparound</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum">此 LSA 所属的 OSPF 实例。</ArgTableRow>
<ArgTableRow arg="area" typ="enum">该 LSA 所属的区域。</ArgTableRow>
<ArgTableRow arg="link" typ="address (flags=4i)">对于 OSPFv3 链路 LSA，表示该 LSA 所属的接口。</ArgTableRow>
<ArgTableRow arg="link-instance-id" typ="num"></ArgTableRow>
<ArgTableRow arg="type" typ="string">
LSA 类型。
- `router` - 路由器 LSA（类型 1）。
- `network` - 网络 LSA（类型 2）。
- `inter-area-prefix` - 区域间前缀（汇总）LSA（类型 3）。
- `inter-area-router` - 区域间路由器（ASBR 汇总）LSA（类型 4）。
- `external` - AS 外部 LSA（类型 5）。
- `nssa` - NSSA 外部 LSA（类型 7）。
- `opaque-area` - 区域范围不透明 LSA，例如 MPLS 流量工程路由器地址（参见 `mpls-te-address`）。
- `intra-area-prefix` - OSPFv3 区域内前缀 LSA。
- `link` - OSPFv3 链路 LSA。
</ArgTableRow>
<ArgTableRow arg="originator" typ="ipAddr">LSA 记录的发起者。</ArgTableRow>
<ArgTableRow arg="id" typ="ipAddr">LSA 记录 ID</ArgTableRow>
<ArgTableRow arg="sequence" typ="num">该 LSA 实例的序列号。其起始值为 `0x80000001`，发起者每次生成该 LSA 的新版本时都会递增该值。以十六进制显示。</ArgTableRow>
<ArgTableRow arg="age" typ="num">上次更新发生于多久之前（以秒为单位）。</ArgTableRow>
<ArgTableRow arg="checksum" typ="num">LSA 的校验和，以十六进制显示。</ArgTableRow>
<ArgTableRow arg="body" typ="string">LSA 解码后的内容。</ArgTableRow>
</ArgTable>
