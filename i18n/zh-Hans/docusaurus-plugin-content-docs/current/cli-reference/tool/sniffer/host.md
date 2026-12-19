---
sidebar_key: "cli-reference/tool/sniffer/host"
sidebar_position: 2
title: "host"
source: https://manual.mikrotik.com/docs/cli-reference/tool/sniffer/host
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T01:22:55.830Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## tool/sniffer/host
**类型：** 目录

上次捕获的流量中涉及的地址，以及各地址的速率和字节数。参阅 [数据包嗅探器](/docs/diagnostics-monitoring-and-troubleshooting/packet-sniffer)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="ipAddr">Address seen in the captured packets.</ArgTableRow>
<ArgTableRow arg="rate" typ="composite { in: num
, out: num
 }">Rate of the address's captured traffic, in bits per second, as two values: in (to the address) and out (from the address). The rates are calculated when the capture stops; while the sniffer runs, they show 0.</ArgTableRow>
<ArgTableRow arg="peak-rate" typ="composite { in: num
, out: num
 }">Highest rate of the address's captured traffic during the capture, in bits per second (in/out), calculated when the capture stops.</ArgTableRow>
<ArgTableRow arg="total" typ="composite { in: num
, out: num
 }">Captured bytes of the address's traffic: in (to the address) and out (from the address).</ArgTableRow>
</ArgTable>
