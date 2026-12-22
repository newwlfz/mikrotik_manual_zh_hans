---
sidebar_key: "cli-reference/tool/romon/ping"
sidebar_position: 2
title: "ping"
source: https://manual.mikrotik.com/docs/cli-reference/tool/romon/ping
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## tool/romon/ping 
**类型：** 命令

通过 RoMON ID 在 [RoMON](../../../management-tools.md) 网络上 Ping 路由器，无需任何 IP 连通性。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="id" typ="macAddr">要 Ping 的路由器的 RoMON ID（MAC 地址）</ArgTableRow>
<ArgTableRow arg="size" typ="num">Ping 数据包负载的大小（默认值：**32**）</ArgTableRow>
<ArgTableRow arg="interval" typ="time">两次 Ping 之间的间隔（默认值：**1s**）</ArgTableRow>
<ArgTableRow arg="count" typ="num">要发送的 Ping 次数（默认值：**100**）</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="seq" typ="num">Ping 序列号</ArgTableRow>
<ArgTableRow arg="host" typ="macAddr">应答路由器的 RoMON ID（MAC 地址）</ArgTableRow>
<ArgTableRow arg="time" typ="time">应答的往返时间</ArgTableRow>
<ArgTableRow arg="size" typ="num">应答的大小</ArgTableRow>
<ArgTableRow arg="status" typ="string">失败原因（例如 `timeout`）；成功时为空</ArgTableRow>
<ArgTableRow arg="sent" typ="num">已发送 Ping 数</ArgTableRow>
<ArgTableRow arg="received" typ="num">已接收回复数</ArgTableRow>
<ArgTableRow arg="packet-loss" typ="num">Ping 丢失百分比</ArgTableRow>
<ArgTableRow arg="min-rtt" typ="time">最小往返时间</ArgTableRow>
<ArgTableRow arg="avg-rtt" typ="time">平均往返时间</ArgTableRow>
<ArgTableRow arg="max-rtt" typ="time">最大往返时间</ArgTableRow>
</ArgTable>
