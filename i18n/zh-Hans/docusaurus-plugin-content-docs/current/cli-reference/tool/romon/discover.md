---
sidebar_key: "cli-reference/tool/romon/discover"
sidebar_position: 1
title: "discover"
source: https://manual.mikrotik.com/docs/cli-reference/tool/romon/discover
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T01:22:55.830Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## tool/romon/discover
**类型：** 命令

发现可通过 [RoMON](/docs/management-tools) 覆盖网络访问的路由器。表格会持续刷新（按 `q` 停止）；`duration` 会在指定时间后停止。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="A" typ="active">active</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="macAddr">RoMON ID (MAC address) of the discovered router</ArgTableRow>
<ArgTableRow arg="cost" typ="num">Accumulated cost of the RoMON path to the router (sum of the port costs configured with `/tool/romon/port`)</ArgTableRow>
<ArgTableRow arg="hops" typ="num">Number of RoMON hops between this router and the discovered router</ArgTableRow>
<ArgTableRow arg="path" typ="multi { array-id, path-hop: macAddr
 }">Path of RoMON IDs (MAC addresses) through which the discovery reply passed</ArgTableRow>
<ArgTableRow arg="l2mtu" typ="num">The smallest L2 MTU on the RoMON path</ArgTableRow>
<ArgTableRow arg="identity" typ="string">The RouterOS system identity of the discovered router</ArgTableRow>
<ArgTableRow arg="version" typ="string">The RouterOS version of the discovered router</ArgTableRow>
<ArgTableRow arg="board" typ="string">The board name of the discovered router</ArgTableRow>
<ArgTableRow arg="uptime" typ="time">The uptime of the discovered router</ArgTableRow>
</ArgTable>
