---
sidebar_key: "cli-reference/routing/rpki/rpki-query"
sidebar_position: 2
title: "rpki-query"
source: https://manual.mikrotik.com/docs/cli-reference/routing/rpki/rpki-query
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## routing/rpki/rpki-query 
**类型：** 命令

列出 RPKI 组中覆盖某前缀的 ROA：ROA 前缀、其最大长度及其源 AS。请参阅 [RPKI](../../../user-guides/routing-and-networking-protocols/unicast.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="group" typ="enum">RPKI group whose data is used.</ArgTableRow>
<ArgTableRow arg="prefix" typ="address (flags=46/)">IPv4 or IPv6 prefix. Without `exact`, the command lists the ROAs for the same prefix and for shorter prefixes that contain it.</ArgTableRow>
<ArgTableRow arg="exact" typ="switch">List only the ROAs for exactly this prefix.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="results" typ="string">The ROAs found. When the group has no data, the command prints `rpki group not ready`.</ArgTableRow>
</ArgTable>
