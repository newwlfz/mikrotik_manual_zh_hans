---
sidebar_key: "cli-reference/routing/filter/community-large-list"
sidebar_position: 3
title: "community-large-list"
source: https://manual.mikrotik.com/docs/cli-reference/routing/filter/community-large-list
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/filter/community-large-list 
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="list" typ="enum" mandatory="1">引用名称</ArgTableRow>
<ArgTableRow arg="communities" typ="object">大团体列表，格式如下：`admin:value1:value2`，其中每一段可以是 [0..4294967295] 范围内的整数。</ArgTableRow>
<ArgTableRow arg="regexp" typ="string">用于匹配 community 的正则表达式匹配器。正则表达式条目用于匹配，也供 `delete`/`filter` 使用。`append`/`set` 只使用具体的 community 值。</ArgTableRow>
</ArgTable>
