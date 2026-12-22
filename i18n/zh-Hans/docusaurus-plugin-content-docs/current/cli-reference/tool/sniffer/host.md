---
sidebar_key: "cli-reference/tool/sniffer/host"
sidebar_position: 2
title: "host"
source: https://manual.mikrotik.com/docs/cli-reference/tool/sniffer/host
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## tool/sniffer/host
**类型：** 目录

上次捕获的流量中涉及的地址，以及各地址的速率和字节数。参阅 [数据包嗅探器](../../../diagnostics-monitoring-and-troubleshooting/packet-sniffer.md)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="ipAddr">在捕获的数据包中看到的地址。</ArgTableRow>
<ArgTableRow arg="rate" typ="composite { in: num
, out: num
 }">该地址捕获流量的速率，单位为比特每秒，以两个值表示：入（到该地址）和出（从该地址）。速率在捕获停止时计算；在嗅探器运行期间，它们显示为 0。</ArgTableRow>
<ArgTableRow arg="peak-rate" typ="composite { in: num
, out: num
 }">捕获期间该地址捕获流量的最高速率，单位为比特每秒（入/出），在捕获停止时计算。</ArgTableRow>
<ArgTableRow arg="total" typ="composite { in: num
, out: num
 }">该地址流量的捕获字节数：入（到该地址）和出（从该地址）。</ArgTableRow>
</ArgTable>
