---
sidebar_key: "cli-reference/tool/sniffer/connection"
sidebar_position: 1
title: "connection"
source: https://manual.mikrotik.com/docs/cli-reference/tool/sniffer/connection
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## tool/sniffer/connection 
**类型：** 目录

在上一次捕获中看到的 TCP 连接。参阅 [数据包嗅探器](../../../diagnostics-monitoring-and-troubleshooting/packet-sniffer.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="A" typ="active">Active connection.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="src-address" typ="composite { address: ipAddr
, port: enum ()
 }">Address and port of the side that opened the connection, with the service name where known.</ArgTableRow>
<ArgTableRow arg="dst-address" typ="composite { address: ipAddr
, port: enum ()
 }">Address and port of the other side, with the service name where known, for example `192.168.88.36:80 (http)`.</ArgTableRow>
<ArgTableRow arg="bytes" typ="composite { in: num
, out: num
 }">Captured bytes sent by the source and by the destination, shown as source/destination.</ArgTableRow>
<ArgTableRow arg="resends" typ="composite { in: num
, out: num
 }">Retransmissions seen from the source and from the destination (source/destination).</ArgTableRow>
<ArgTableRow arg="mss" typ="composite { in: num
, out: num
 }">TCP maximum segment size announced by the source and by the destination (source/destination).</ArgTableRow>
</ArgTable>
