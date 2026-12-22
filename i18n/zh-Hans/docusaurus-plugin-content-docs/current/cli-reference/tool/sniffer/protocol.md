---
sidebar_key: "cli-reference/tool/sniffer/protocol"
sidebar_position: 4
title: "protocol"
source: https://manual.mikrotik.com/docs/cli-reference/tool/sniffer/protocol
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## tool/sniffer/protocol
**类型：** 目录

按 MAC 协议、IP 协议和端口分别统计最近一次捕获的数据包数和字节数，并显示每行占全部已捕获字节数的比例。一个数据包计入其所属的每一行：对于 TCP 数据包，计入 `ip` 行、`ip`/`tcp` 行，以及该数据包的每个端口对应的一行。参见 [数据包嗅探器](../../../diagnostics-monitoring-and-troubleshooting/packet-sniffer.md)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="protocol" typ="enum ()">MAC（L2）协议，例如 `ip`、`arp`、`ipv6` 或 `802.2`。</ArgTableRow>
<ArgTableRow arg="ip-protocol" typ="enum (ip) { ip:0 }">IP 协议，例如 `icmp`、`tcp` 或 `udp`。在统计整个 MAC 协议的行上为空。</ArgTableRow>
<ArgTableRow arg="port" typ="enum ()">端口，在已知时附带其服务名称，例如 `80 (http)`。在统计整个协议的行上为空。</ArgTableRow>
<ArgTableRow arg="packets" typ="num">此行捕获的数据包数量。</ArgTableRow>
<ArgTableRow arg="bytes" typ="num">此行中捕获的字节数。</ArgTableRow>
<ArgTableRow arg="share" typ="num">此行字节数占所有捕获字节数的百分比。</ArgTableRow>
</ArgTable>
