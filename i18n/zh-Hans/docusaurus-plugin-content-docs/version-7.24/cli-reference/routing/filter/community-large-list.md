---
title: "community-large-list"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/routing/filter/community-large-list
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-22T01:43:17.375Z"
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
<ArgTableRow arg="list" typ="enum" mandatory="1">引用名称。</ArgTableRow>
<ArgTableRow arg="communities" typ="object">大团体列表，格式如下：`admin:value1:value2`，其中每一段可以是 [0..4294967295] 范围内的整数。</ArgTableRow>
<ArgTableRow arg="regexp" typ="string">用于匹配团体的正则表达式匹配器。仅包含 regexp 参数的团体集合不能用于添加或删除团体。</ArgTableRow>
</ArgTable>
