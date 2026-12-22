---
sidebar_key: "cli-reference/routing/pimsm/uib-g"
sidebar_position: 8
title: "uib-g"
source: https://manual.mikrotik.com/docs/cli-reference/routing/pimsm/uib-g
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/pimsm/uib-g
**条件：** !smips
**类型：** 目录

上游信息库：(*,G) 表项，每个接收者加入的组对应一个，并包含该组的汇聚点（RP）。(S,G) 表项位于 [`uib-sg`](./uib-sg.md) 中。这些菜单仅包含只读表项。请参阅 [PIM-SM](../../../user-guides/routing-and-networking-protocols/multicast/pim-sm.md) 页面。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="R" typ="rp-local">路由器本身即为该组的汇聚点（Rendezvous Point，RP）。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum">创建组播组所在的 PIM 实例的名称。</ArgTableRow>
<ArgTableRow arg="group" typ="address (flags=46i)">组播组地址。</ArgTableRow>
<ArgTableRow arg="rp" typ="address (flags=46i)">该组的 Rendezvous Point 地址。</ArgTableRow>
<ArgTableRow arg="rpf" typ="address (flags=46i)">反向路径转发（RPF）邻居（指向 RP），格式为 `address%interface`：本路由器向该路由器发送该组的 Join 消息，以及通向该路由器的接口。</ArgTableRow>
</ArgTable>
