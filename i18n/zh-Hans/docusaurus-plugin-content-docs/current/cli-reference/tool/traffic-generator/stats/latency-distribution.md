---
sidebar_key: "cli-reference/tool/traffic-generator/stats/latency-distribution"
sidebar_position: 1
title: "latency-distribution"
source: https://manual.mikrotik.com/docs/cli-reference/tool/traffic-generator/stats/latency-distribution
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T01:52:23.961Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## tool/traffic-generator/stats/latency-distribution 
**类型：** 目录
显示收到的数据包分别落入各延迟区间的数量，可按流或按测量序列统计。请参阅 [Traffic Generator](/docs/diagnostics-monitoring-and-troubleshooting) 指南。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="stream-id" typ="num">Filter the output to one stream ID.</ArgTableRow>
<ArgTableRow arg="port" typ="enum">Filter the output to one port.</ArgTableRow>
<ArgTableRow arg="seq" typ="range">Filter the output to one measurement sequence number.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="latency" typ="string">Latency range of this bucket, for example 0-15.5us.</ArgTableRow>
<ArgTableRow arg="count" typ="num">Number of packets received in this latency range.</ArgTableRow>
<ArgTableRow arg="share" typ="num">Share of received packets falling into this latency range, in percent.</ArgTableRow>
<ArgTableRow arg="graph" typ="meter">Graphical representation of the share.</ArgTableRow>
</ArgTable>
