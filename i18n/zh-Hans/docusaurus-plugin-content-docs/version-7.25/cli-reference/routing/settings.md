---
title: "settings"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/routing/settings
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/settings
**类型：** 设置目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="single-process" typ="bool">启用后，所有与路由相关的进程会合并为一个路由进程，以减少 RAM 使用量。禁用后，与路由相关的进程会分别运行，在某些环境中可以提高性能和稳定性。默认情况下，仅 RAM 不超过 64 MB 的设备启用单进程模式。此更改需要重启才能生效。</ArgTableRow>
<ArgTableRow arg="dynamic-in-chain" typ="enum" unset="1">用于处理所有动态添加的路由的链名称。</ArgTableRow>
<ArgTableRow arg="connected-in-chain" typ="enum" unset="1">用于处理 `connected` 路由的链名称。</ArgTableRow>
<ArgTableRow arg="check-gateway-ping-interval" typ="time"></ArgTableRow>
<ArgTableRow arg="check-gateway-ping-timeout" typ="time"></ArgTableRow>
<ArgTableRow arg="check-gateway-ping-count" typ="num"></ArgTableRow>
<ArgTableRow arg="policy-rules" typ="object { chain: enum
 }">定义路由决策规则的顺序。默认情况下，`user` 是添加用户定义的 `/routing/rule` 条目所在的链。可以在列表中的任意位置添加自定义链。</ArgTableRow>
</ArgTable>
