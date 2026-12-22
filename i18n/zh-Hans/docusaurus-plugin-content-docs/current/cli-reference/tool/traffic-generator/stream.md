---
sidebar_key: "cli-reference/tool/traffic-generator/stream"
sidebar_position: 10
title: "stream"
source: https://manual.mikrotik.com/docs/cli-reference/tool/traffic-generator/stream
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## tool/traffic-generator/stream
**类型：** Directory
定义生成的流量流：速率、数据包大小、数据包模板和 CPU 核心绑定。请参阅 [Traffic Generator](../../../diagnostics-monitoring-and-troubleshooting.md) 指南。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">invalid</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">流的描述性名称。</ArgTableRow>
<ArgTableRow arg="port" typ="enum">流传输所经过的端口名称（来自 port 菜单）。通常取自数据包模板；可在此处覆盖。</ArgTableRow>
<ArgTableRow arg="id" typ="num">用于在统计信息和 start/quick 命令中标识流的流 ID。省略时，RouterOS 会分配最小的空闲 ID。值 TOT 保留用于总计。</ArgTableRow>
<ArgTableRow arg="packet-size" typ="range">生成的数据包的 L2 大小（字节）；范围（例如 64-1518）会生成随机大小的数据包。</ArgTableRow>
<ArgTableRow arg="pps" typ="num">流尝试生成的每秒数据包数。</ArgTableRow>
<ArgTableRow arg="mbps" typ="num">流尝试生成的每秒兆比特数。</ArgTableRow>
<ArgTableRow arg="packet-count" typ="num">要发送的数据包数量；`unlimited` 表示持续发送直到流停止。</ArgTableRow>
<ArgTableRow arg="cpu-core" typ="range">流所绑定的 CPU 核心（0-255），或多核流的核心范围。</ArgTableRow>
<ArgTableRow arg="tx-template" typ="enum" mandatory="1">数据包模板（来自 packet-template 或 raw-packet-template）的名称，用作数据包内容来源。必填。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="default-port" typ="enum">此流发送所使用的端口，取自数据包模板。</ArgTableRow>
</ArgTable>
