---
title: "connection"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/tool/sniffer/connection
captured_at: '2026-12-12T06:33:11.813Z'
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
<ArgTableRow arg="A" typ="active">活动连接。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="src-address" typ="composite { address: ipAddr
, port: enum ()
 }">发起连接一方的地址和端口；如果已知，还包括服务名称。</ArgTableRow>
<ArgTableRow arg="dst-address" typ="composite { address: ipAddr
, port: enum ()
 }">另一方的地址和端口；如果已知，还包括服务名称，例如 `192.168.88.36:80 (http)`。</ArgTableRow>
<ArgTableRow arg="bytes" typ="composite { in: num
, out: num
 }">源和目的发送的已捕获字节数，按源/目的显示。</ArgTableRow>
<ArgTableRow arg="resends" typ="composite { in: num
, out: num
 }">从源和目的端看到的重传次数（源/目的）。</ArgTableRow>
<ArgTableRow arg="mss" typ="composite { in: num
, out: num
 }">由源和目的端通告的 TCP 最大分段大小（源/目的）。</ArgTableRow>
</ArgTable>
