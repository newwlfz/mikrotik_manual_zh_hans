---
sidebar_key: "cli-reference/tool/sniffer/connection"
sidebar_position: 1
title: "connection"
source: https://manual.mikrotik.com/docs/cli-reference/tool/sniffer/connection
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## tool/sniffer/connection 
**类型：** 目录

在上一次捕获中看到的 TCP 连接。参阅 [数据包嗅探器](../../../diagnostics-monitoring-and-troubleshooting/packet-sniffer.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="A" typ="active">活动的连接。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="src-address" typ="composite { address: ipAddr
, port: enum ()
 }">打开连接的一方的地址和端口，以及已知的服务名称。</ArgTableRow>
<ArgTableRow arg="dst-address" typ="composite { address: ipAddr
, port: enum ()
 }">另一方的地址和端口，以及已知的服务名称，例如 `192.168.88.36:80 (http)`。</ArgTableRow>
<ArgTableRow arg="bytes" typ="composite { in: num
, out: num
 }">捕获的源端和设备端发送的字节数，以源/目标形式显示。</ArgTableRow>
<ArgTableRow arg="resends" typ="composite { in: num
, out: num
 }">从源端和目的端观测到的重传次数（源端/目的端）。</ArgTableRow>
<ArgTableRow arg="mss" typ="composite { in: num
, out: num
 }">源端和目的端通告的 TCP 最大段大小（源端/目的端）。</ArgTableRow>
</ArgTable>
