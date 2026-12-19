---
sidebar_key: "cli-reference/tool/sniffer/protocol"
sidebar_position: 4
title: "protocol"
source: https://manual.mikrotik.com/docs/cli-reference/tool/sniffer/protocol
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T01:22:55.830Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## tool/sniffer/protocol
**类型：** 目录

按 MAC 协议、IP 协议和端口分别统计最近一次捕获的数据包数和字节数，并显示每行占全部已捕获字节数的比例。一个数据包计入其所属的每一行：对于 TCP 数据包，计入 `ip` 行、`ip`/`tcp` 行，以及该数据包的每个端口对应的一行。参见 [数据包嗅探器](/docs/diagnostics-monitoring-and-troubleshooting/packet-sniffer)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="protocol" typ="enum ()">MAC (L2) protocol, for example `ip`, `arp`, `ipv6` or `802.2`.</ArgTableRow>
<ArgTableRow arg="ip-protocol" typ="enum (ip) { ip:0 }">IP protocol, for example `icmp`, `tcp` or `udp`. Empty on the row that counts a whole MAC protocol.</ArgTableRow>
<ArgTableRow arg="port" typ="enum ()">Port, with its service name where known, for example `80 (http)`. Empty on the rows that count a whole protocol.</ArgTableRow>
<ArgTableRow arg="packets" typ="num">Number of captured packets in this row.</ArgTableRow>
<ArgTableRow arg="bytes" typ="num">Number of captured bytes in this row.</ArgTableRow>
<ArgTableRow arg="share" typ="num">Share of this row's bytes in all captured bytes, in percent.</ArgTableRow>
</ArgTable>
