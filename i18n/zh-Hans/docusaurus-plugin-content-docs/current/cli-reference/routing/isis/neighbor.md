---
sidebar_key: "cli-reference/routing/isis/neighbor"
sidebar_position: 5
title: "neighbor"
source: https://manual.mikrotik.com/docs/cli-reference/routing/isis/neighbor
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/isis/neighbor 
**类型：** 目录

IS-IS 邻接关系。只读。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum">邻接的实例。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum">邻接的本地接口。</ArgTableRow>
<ArgTableRow arg="level-type" typ="enum (l1 | l2)">广播链路上邻接的级别：`l1` 或 `l2`。</ArgTableRow>
<ArgTableRow arg="snpa" typ="macAddr">链路上邻居的 MAC 地址（子网连接点）。</ArgTableRow>
<ArgTableRow arg="srcid" typ="string">邻居的 System ID。</ArgTableRow>
<ArgTableRow arg="state" typ="enum (init | up)" unset="1">邻接状态：`init` 或 `up`。</ArgTableRow>
</ArgTable>
