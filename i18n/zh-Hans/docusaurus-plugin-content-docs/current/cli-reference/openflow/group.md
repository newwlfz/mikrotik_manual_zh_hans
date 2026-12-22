---
sidebar_key: "cli-reference/openflow/group"
sidebar_position: 2
title: "group"
source: https://manual.mikrotik.com/docs/cli-reference/openflow/group
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## openflow/group
**软件包：** openflow
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="I" typ="inactive">该条目处于非活动状态。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="switch" typ="enum">安装该组的控制器名称。</ArgTableRow>
<ArgTableRow arg="id" typ="num">组的标识符。</ArgTableRow>
<ArgTableRow arg="type" typ="enum (all | select | indirect | ff)">决定动作桶处理方式的组类型：all、select、indirect 或 fast failover。</ArgTableRow>
<ArgTableRow arg="bucket-count" typ="num">组中动作桶的数量。</ArgTableRow>
<ArgTableRow arg="flow-count" typ="num">引用该组的流条目数。</ArgTableRow>
<ArgTableRow arg="buckets" typ="string">组中的操作桶列表。</ArgTableRow>
<ArgTableRow arg="bytes" typ="num">该组已处理的字节数。</ArgTableRow>
<ArgTableRow arg="packets" typ="num">该组已处理的数据包数。</ArgTableRow>
<ArgTableRow arg="duration" typ="time">自该组安装以来的时间。</ArgTableRow>
<ArgTableRow arg="bucket-stats" typ="string">每个桶的数据包和数据字节统计。</ArgTableRow>
</ArgTable>
