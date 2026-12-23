---
sidebar_key: "cli-reference/tool/graphing/resource"
sidebar_position: 3
title: "resource"
source: https://manual.mikrotik.com/docs/cli-reference/tool/graphing/resource
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## tool/graphing/resource 
**类型：** Directory

CPU、内存和磁盘使用率图表（`/graphs/cpu/`、`/graphs/ram/` 和 `/graphs/hdd/`，位于路由器的 Web 页面上）的规则，以及哪些客户端可查看这些图表。添加规则前，不会绘制任何图表。可以添加多个规则，每条规则都有其自己的 `allow-address`；当任意规则允许客户端的地址时，该客户端即可查看这些图表。资源规则不会开放接口或队列图表。参阅 [图表绘制](/docs/diagnostics-monitoring-and-troubleshooting)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">禁用规则：不显示其图表。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="allow-address" typ="alt { ip-prefix: ipPrefix
, ipv6-prefix: ip6Prefix
 }">可在路由器的 `/graphs/` 网页上查看 CPU、内存和磁盘图表的客户端的 IPv4 或 IPv6 前缀。这些页面无需登录。更改立即生效。如需允许多个前缀，请为每个前缀添加一条规则。默认：0.0.0.0/0（所有 IPv4 地址）。</ArgTableRow>
<ArgTableRow arg="store-on-disk" typ="bool">
- `yes`（默认） - 将收集的数据保存在系统存储中：重启后图表仍然存在。数据每隔 [`store-every`](/docs/cli-reference/tool/graphing/docs/cli-reference/tool/graphing) 写入一次。
- `no` - 仅将数据保存在 RAM 中：重启后图表从空数据开始。
</ArgTableRow>
</ArgTable>
