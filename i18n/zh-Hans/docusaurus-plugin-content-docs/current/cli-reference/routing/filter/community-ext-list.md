---
sidebar_key: "cli-reference/routing/filter/community-ext-list"
sidebar_position: 2
title: "community-ext-list"
source: https://manual.mikrotik.com/docs/cli-reference/routing/filter/community-ext-list
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## routing/filter/community-ext-list 
**类型：** Directory

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="list" typ="enum" mandatory="1">引用名称</ArgTableRow>
<ArgTableRow arg="communities" typ="object">
以 **raw** 整数值或类型格式 `type:value` 表示的扩展团体列表，其中类型可为：
- `rt` - 路由目标
- `soo` - 源站点。
值取决于类型。
</ArgTableRow>
<ArgTableRow arg="regexp" typ="string">用于匹配 community 的正则表达式匹配器。正则表达式条目用于匹配，并供 `delete`/`filter` 使用。`append`/`set` 仅使用具体的 community 值。</ArgTableRow>
</ArgTable>
