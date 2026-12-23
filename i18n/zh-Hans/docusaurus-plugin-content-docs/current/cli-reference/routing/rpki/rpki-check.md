---
sidebar_key: "cli-reference/routing/rpki/rpki-check"
sidebar_position: 1
title: "rpki-check"
source: https://manual.mikrotik.com/docs/cli-reference/routing/rpki/rpki-check
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## routing/rpki/rpki-check 
**类型：** Command

检查前缀和源 AS 是否符合 RPKI 组的 ROA 数据（前缀源验证），并输出状态。请参阅 [RPKI](/docs/user-guides/routing-and-networking-protocols/unicast)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="prefix" typ="address (flags=46/)">要检查的 IPv4 或 IPv6 前缀。</ArgTableRow>
<ArgTableRow arg="group" typ="enum">用于其数据的 RPKI 组。</ArgTableRow>
<ArgTableRow arg="origin-as" typ="num">待检查的 Origin AS。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="result" typ="string">
- `valid` - ROA 覆盖该前缀，其源 AS 与该前缀一致，且最大长度不短于该前缀。
- `invalid` - 有 ROA 覆盖该前缀，但没有一个 ROA 对该源 AS 和前缀长度有效。
- `unknown` - 没有 ROA 覆盖该前缀。
当该组没有数据时，命令输出 `rpki group not ready`。
</ArgTableRow>
</ArgTable>
