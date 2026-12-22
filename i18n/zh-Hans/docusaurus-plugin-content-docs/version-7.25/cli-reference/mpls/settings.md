---
title: "settings"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/mpls/settings
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## mpls/settings 
**条件：** !smips
**类型：** 设置目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="dynamic-label-range" typ="range">用于动态分配的标签编号范围。前 16 个标签保留用于特殊用途（如 RFC 中所定义）。如果要静态配置标签，请调整动态默认范围，使其不包含静态配置中将使用的编号。</ArgTableRow>
<ArgTableRow arg="propagate-ttl" typ="enum (yes | no)">是否将 TTL 值从 IP 报头复制到 MPLS 报头。如果该选项设置为 **no**，则 MPLS 云内部的跳数对 Traceroute 不可见。</ArgTableRow>
<ArgTableRow arg="allow-fast-path" typ="enum (yes | no)">启用/禁用 MPLS fast-path 支持。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="mpls-fast-path-packets" typ="num"></ArgTableRow>
<ArgTableRow arg="mpls-fast-path-bytes" typ="num"></ArgTableRow>
</ArgTable>
