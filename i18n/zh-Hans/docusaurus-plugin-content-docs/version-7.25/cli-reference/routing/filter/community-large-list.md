---
title: "community-large-list"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/routing/filter/community-large-list
captured_at: '2026-12-12T06:33:11.813Z'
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
<ArgTableRow arg="list" typ="enum" mandatory="1">参考名称。</ArgTableRow>
<ArgTableRow arg="communities" typ="object">以 `admin:value1:value2` 格式表示的大团体列表，其中每个部分可为整数 [0..4294967295]。</ArgTableRow>
<ArgTableRow arg="regexp" typ="string">用于匹配团体的正则表达式匹配器。仅包含 regexp 参数的团体集合不能用于追加或删除团体。</ArgTableRow>
</ArgTable>
