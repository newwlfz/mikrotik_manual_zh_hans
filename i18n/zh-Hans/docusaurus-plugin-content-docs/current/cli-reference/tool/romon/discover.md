---
sidebar_key: "cli-reference/tool/romon/discover"
sidebar_position: 1
title: "discover"
source: https://manual.mikrotik.com/docs/cli-reference/tool/romon/discover
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## tool/romon/discover
**类型：** 命令

发现可通过 [RoMON](../../../management-tools.md) 覆盖网络访问的路由器。表格会持续刷新（按 `q` 停止）；`duration` 会在指定时间后停止。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="A" typ="active">active</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="macAddr">发现的 RoMON ID（MAC 地址）</ArgTableRow>
<ArgTableRow arg="cost" typ="num">到该路由器的 RoMON 路径累计开销（通过 `/tool/romon/port` 配置的端口开销之和）</ArgTableRow>
<ArgTableRow arg="hops" typ="num">本路由器与发现的路由器之间的 RoMON 跳数</ArgTableRow>
<ArgTableRow arg="path" typ="multi { array-id, path-hop: macAddr
 }">发现应答经过的 RoMON ID（MAC 地址）路径</ArgTableRow>
<ArgTableRow arg="l2mtu" typ="num">RoMON 路径上的最小 L2 MTU</ArgTableRow>
<ArgTableRow arg="identity" typ="string">发现的路由器的 RouterOS 系统标识</ArgTableRow>
<ArgTableRow arg="version" typ="string">发现的路由器的 RouterOS 版本</ArgTableRow>
<ArgTableRow arg="board" typ="string">发现的路由器的板卡名称</ArgTableRow>
<ArgTableRow arg="uptime" typ="time">已发现路由器的运行时间</ArgTableRow>
</ArgTable>
