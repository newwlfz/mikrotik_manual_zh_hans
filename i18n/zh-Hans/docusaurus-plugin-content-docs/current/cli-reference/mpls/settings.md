---
sidebar_key: "cli-reference/mpls/settings"
sidebar_position: 5
title: "settings"
source: https://manual.mikrotik.com/docs/cli-reference/mpls/settings
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## mpls/settings 
**条件：** !smips
**类型：** 设置目录

全局 MPLS 设置：动态分配标签的范围、TTL 传播和快速路径。请参阅 [MPLS](../../user-guides/routing-and-networking-protocols.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="dynamic-label-range" typ="range">用于动态分配的标签编号范围，范围为 16..1048575。标签 0 到 15 保留用于特殊用途（RFC 3032）。如果配置了静态标签，请更改该范围，使其不包含这些标签。默认值：16-1048575。</ArgTableRow>
<ArgTableRow arg="propagate-ttl" typ="enum (yes | no)">路由器在添加标签时是否将 IP TTL 复制到标签中。在入口路由器上设置为 `no` 时，从该路由器开始的 Traceroute 中不会显示 MPLS 网络内部的路由器。默认值：yes。</ArgTableRow>
<ArgTableRow arg="allow-fast-path" typ="enum (yes | no)">启用或禁用 MPLS 快速路径支持。默认值：yes。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="mpls-fast-path-packets" typ="num"></ArgTableRow>
<ArgTableRow arg="mpls-fast-path-bytes" typ="num"></ArgTableRow>
</ArgTable>
