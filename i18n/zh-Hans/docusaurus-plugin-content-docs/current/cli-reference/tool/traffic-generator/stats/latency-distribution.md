---
sidebar_key: "cli-reference/tool/traffic-generator/stats/latency-distribution"
sidebar_position: 1
title: "latency-distribution"
source: https://manual.mikrotik.com/docs/cli-reference/tool/traffic-generator/stats/latency-distribution
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## tool/traffic-generator/stats/latency-distribution 
**类型：** 目录
显示收到的数据包分别落入各延迟区间的数量，可按流或按测量序列统计。请参阅 [Traffic Generator](../../../../diagnostics-monitoring-and-troubleshooting.md) 指南。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="stream-id" typ="num">将输出筛选为单个流 ID。</ArgTableRow>
<ArgTableRow arg="port" typ="enum">将输出筛选为单个端口。</ArgTableRow>
<ArgTableRow arg="seq" typ="range">将输出筛选为单个测量序列号。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="latency" typ="string">此桶的延迟范围，例如 0-15.5us。</ArgTableRow>
<ArgTableRow arg="count" typ="num">在此延迟范围内接收到的数据包数量。</ArgTableRow>
<ArgTableRow arg="share" typ="num">落入此延迟范围的已接收数据包占比，以百分比表示。</ArgTableRow>
<ArgTableRow arg="graph" typ="meter">占比的图形表示。</ArgTableRow>
</ArgTable>
