---
sidebar_key: "cli-reference/routing/rip/neighbor"
sidebar_position: 5
title: "neighbor"
source: https://manual.mikrotik.com/docs/cli-reference/routing/rip/neighbor
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/rip/neighbor
**类型：** 目录

此路由器从中接收 RIP 更新的路由器。只读。要以单播方式向路由器发送更新，请在 `/routing/rip/static-neighbor` 中添加该路由器。请参阅 [RIP](../../../user-guides/routing-and-networking-protocols/unicast.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="D" typ="dynamic">邻居是动态的：当收到某台路由器的更新时，该路由器就会作为邻居出现。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum">接收邻居更新的 RIP 实例。</ArgTableRow>
<ArgTableRow arg="address" typ="address (flags=46i)">邻居的地址及其接口，例如 `10.0.12.2%ether2`。</ArgTableRow>
<ArgTableRow arg="routes" typ="num">从邻居接收到的路由数量。可以为 0，例如当邻居没有可通告的路由时。</ArgTableRow>
<ArgTableRow arg="packets-total" typ="num">从邻居接收到的 RIP 数据包数量。</ArgTableRow>
<ArgTableRow arg="packets-bad" typ="num"></ArgTableRow>
<ArgTableRow arg="entries-bad" typ="num"></ArgTableRow>
<ArgTableRow arg="last-update" typ="time">距上次更新的时间。</ArgTableRow>
</ArgTable>
