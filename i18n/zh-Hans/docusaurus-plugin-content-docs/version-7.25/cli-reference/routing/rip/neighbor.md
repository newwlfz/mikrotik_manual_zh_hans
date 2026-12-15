---
title: "neighbor"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/routing/rip/neighbor
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T20:19:00.164Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "tm"
---

-----------

## routing/rip/neighbor
**类型：** 目录

该子菜单用于定义要与其交换路由信息的邻居路由器。通常，如果网络内的组播工作正常，则无需添加邻居。如果交换路由信息时出现问题，可以将邻居路由器添加到列表中。这会强制路由器使用常规单播数据包与邻居交换路由信息。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum"></ArgTableRow>
<ArgTableRow arg="address" typ="address (flags=46i)"></ArgTableRow>
<ArgTableRow arg="routes" typ="num"></ArgTableRow>
<ArgTableRow arg="packets-total" typ="num"></ArgTableRow>
<ArgTableRow arg="packets-bad" typ="num"></ArgTableRow>
<ArgTableRow arg="entries-bad" typ="num"></ArgTableRow>
<ArgTableRow arg="last-update" typ="time">Time from last update.</ArgTableRow>
</ArgTable>
