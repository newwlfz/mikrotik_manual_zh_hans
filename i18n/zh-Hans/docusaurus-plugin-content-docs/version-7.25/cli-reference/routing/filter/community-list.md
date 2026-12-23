---
title: "community-list"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/routing/filter/community-list
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## routing/filter/community-list 
**类型：** Directory

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="list" typ="enum" mandatory="1">引用名称</ArgTableRow>
<ArgTableRow arg="communities" typ="object">
社区列表以 **well-known** 名称或以下格式表示：`as:number`，其中每个部分可以是 [0..65535] 范围内的整数。
接受的 **well-known** 名称：
- `accept-own`
- `graceful-shutdown`
- `no-advertise`
- `no-llgr`
- `route-filter-6`
- `accept-own-nh`
- `internet`
- `no-export`
- `no-peer`
- `route-filter-xlate-4`
- `blackhole`
- `llgr-stale`
- `local-as`
- `route-filter-4`
- `route-filter-xlate-6`
</ArgTableRow>
<ArgTableRow arg="regexp" typ="string">用于匹配 community 的正则表达式匹配器。仅包含 regexp 参数的 community 集合不能用于追加或删除 community。</ArgTableRow>
</ArgTable>
