---
sidebar_key: "cli-reference/cmr/layout/rebuild-links"
sidebar_position: 4
title: "rebuild-links"
source: https://manual.mikrotik.com/docs/cli-reference/cmr/layout/rebuild-links
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T18:09:18.188Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## cmr/layout/rebuild-links
**软件包：** cmr
**类型：** 命令

如果拓扑中节点之间的链路已被删除或最初未生成，该命令将根据端口数据自动生成这些链路。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="labels" typ="object" unset="1">Select devices using labels for which links should be rebuilt. Supports + and - signs as AND and AND NOT operators, respectively; if no sign is provided, the OR operator is used. (default value: **all**)</ArgTableRow>
<ArgTableRow arg="devices" typ="multi { array-id, device: enum
 }" unset="1">Select specific devices for which links should be rebuilt.</ArgTableRow>
</ArgTable>
