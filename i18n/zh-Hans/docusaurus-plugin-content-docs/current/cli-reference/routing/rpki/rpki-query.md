---
sidebar_key: "cli-reference/routing/rpki/rpki-query"
sidebar_position: 2
title: "rpki-query"
source: https://manual.mikrotik.com/docs/cli-reference/routing/rpki/rpki-query
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/rpki/rpki-query 
**类型：** 命令

列出 RPKI 组中覆盖某前缀的 ROA：ROA 前缀、其最大长度及其源 AS。请参阅 [RPKI](../../../user-guides/routing-and-networking-protocols/unicast.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="group" typ="enum">使用其数据的 RPKI 组。</ArgTableRow>
<ArgTableRow arg="prefix" typ="address (flags=46/)">IPv4 或 IPv6 前缀。未指定 `exact` 时，命令会列出该前缀本身以及包含该前缀的更短前缀的 ROA。</ArgTableRow>
<ArgTableRow arg="exact" typ="switch">仅列出与该前缀完全匹配的 ROA。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="results" typ="string">找到的 ROA。当该组没有数据时，命令会输出 `rpki group not ready`。</ArgTableRow>
</ArgTable>
