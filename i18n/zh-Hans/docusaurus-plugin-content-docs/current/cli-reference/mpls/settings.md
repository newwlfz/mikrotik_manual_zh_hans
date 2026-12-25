---
sidebar_key: "cli-reference/mpls/settings"
sidebar_position: 5
title: "settings"
source: https://manual.mikrotik.com/docs/cli-reference/mpls/settings
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## mpls/settings 
**条件：** !smips
**类型：** 设置目录

全局 MPLS 设置：动态分配标签的范围、TTL 传播和快速路径。请参阅 [MPLS](../../user-guides/routing-and-networking-protocols.md)。

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="dynamic-label-range" typ="range">用于动态分配的标签编号范围，范围为 16..1048575。标签 0 到 15 保留用于特殊用途（RFC 3032）。如果配置了静态标签，请更改该范围，使其不包含这些标签。默认值：16-1048575。</ArgTableRow>
<ArgTableRow arg="propagate-ttl" typ="enum (yes | no)">路由器在添加标签时是否将 IP TTL 复制到标签中。在入口路由器上设置为 `no` 时，从该路由器开始的 Traceroute 中不会显示 MPLS 网络内部的路由器。默认值：yes。</ArgTableRow>
<ArgTableRow arg="allow-fast-path" typ="enum (yes | no)">启用或禁用 MPLS 快速路径支持。默认值：yes。</ArgTableRow>
</ArgTable>

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="mpls-fast-path-packets" typ="num"></ArgTableRow>
<ArgTableRow arg="mpls-fast-path-bytes" typ="num"></ArgTableRow>
</ArgTable>
