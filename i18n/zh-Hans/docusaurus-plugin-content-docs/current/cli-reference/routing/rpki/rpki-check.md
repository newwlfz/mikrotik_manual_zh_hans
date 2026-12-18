---
sidebar_key: "cli-reference/routing/rpki/rpki-check"
sidebar_position: 1
title: "rpki-check"
source: https://manual.mikrotik.com/docs/cli-reference/routing/rpki/rpki-check
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T18:50:55.895Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## routing/rpki/rpki-check
**类型：** 命令

检查前缀和源 AS 是否符合 RPKI 组的 ROA 数据（前缀源验证），并输出状态。请参阅 [RPKI](/docs/user-guides/routing-and-networking-protocols/unicast)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="prefix" typ="address (flags=46/)">IPv4 or IPv6 prefix to check.</ArgTableRow>
<ArgTableRow arg="group" typ="enum">RPKI group whose data is used.</ArgTableRow>
<ArgTableRow arg="origin-as" typ="num">Origin AS to check.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="result" typ="string">
- `valid` - A ROA covers the prefix with this origin AS and a maximum length that is not shorter than the prefix.
- `invalid` - ROAs cover the prefix, and none of them is valid for this origin AS and prefix length.
- `unknown` - No ROA covers the prefix.

When the group has no data, the command prints `rpki group not ready`.
</ArgTableRow>
</ArgTable>
