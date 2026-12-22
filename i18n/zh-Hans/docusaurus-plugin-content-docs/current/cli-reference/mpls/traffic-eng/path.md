---
sidebar_key: "cli-reference/mpls/traffic-eng/path"
sidebar_position: 3
title: "path"
source: https://manual.mikrotik.com/docs/cli-reference/mpls/traffic-eng/path
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## mpls/traffic-eng/path
**条件：** !smips
**类型：** 目录

TE 隧道路径：由头端使用 CSPF 计算的动态路径，或显式跳列表。请参阅[流量工程](../../../user-guides/routing-and-networking-protocols.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">路径的名称，用于隧道的 `primary-path` 和 `secondary-paths`。</ArgTableRow>
<ArgTableRow arg="use-cspf" typ="bool" unset="1">头端是否根据 OSPF 的 TE 信息使用 CSPF 计算路径。</ArgTableRow>
<ArgTableRow arg="setup-priority" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="holding-priority" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="record-route" typ="bool" unset="1">隧道是否记录路由以及每一跳的标签（隧道 `primary` 字段中的 `RecRoute`）。</ArgTableRow>
<ArgTableRow arg="affinity-include-all" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="affinity-include-any" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="affinity-exclude" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="reoptimize-interval" typ="time" unset="1">头端重新计算 CSPF 路径并将隧道迁移到更优路径的频率。如果未设置，已处于 up 状态的隧道将保持在其当前路径上。</ArgTableRow>
<ArgTableRow arg="hops" typ="multi { array-id, array-id, hop: super { address: address (flags=46)
, [strict] /enum (loose | strict)
 }
 }" unset="1">显式跃点，每项为一个地址后跟 `/strict`（下一跳必须是该直连地址）或 `/loose`，例如 `10.0.12.1/strict,10.0.14.2/strict`。</ArgTableRow>
</ArgTable>
