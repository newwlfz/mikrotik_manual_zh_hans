---
sidebar_key: "cli-reference/interface/monitor-traffic"
sidebar_position: 22
title: "monitor-traffic"
source: https://manual.mikrotik.com/docs/cli-reference/interface/monitor-traffic
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/monitor-traffic 
**类型：** 命令
实时显示每个接口的吞吐量（每秒速率）。多个接口会并排显示为多列；表格持续刷新。使用 `duration` 限定持续时间。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="multi { array-id, interface: iface_enum { aggregate:0 }
 }">要监视的接口（或使用 `aggregate` 查看合并视图）</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">接口名称</ArgTableRow>
<ArgTableRow arg="rx-packets-per-second" typ="num">每秒接收的数据包数</ArgTableRow>
<ArgTableRow arg="rx-bits-per-second" typ="num">每秒接收的比特数</ArgTableRow>
<ArgTableRow arg="fp-rx-packets-per-second" typ="num">Fast Path 每秒接收数据包数</ArgTableRow>
<ArgTableRow arg="fp-rx-bits-per-second" typ="num">Fast Path 每秒接收比特数</ArgTableRow>
<ArgTableRow arg="rx-drops-per-second" typ="num">每秒接收丢弃数</ArgTableRow>
<ArgTableRow arg="rx-errors-per-second" typ="num">每秒接收错误数</ArgTableRow>
<ArgTableRow arg="tx-packets-per-second" typ="num">每秒发送数据包数</ArgTableRow>
<ArgTableRow arg="tx-bits-per-second" typ="num">每秒发送位数</ArgTableRow>
<ArgTableRow arg="fp-tx-packets-per-second" typ="num">Fast Path 每秒发送数据包数</ArgTableRow>
<ArgTableRow arg="fp-tx-bits-per-second" typ="num">Fast Path 每秒发送位数</ArgTableRow>
<ArgTableRow arg="tx-drops-per-second" typ="num">每秒发送丢弃数</ArgTableRow>
<ArgTableRow arg="tx-queue-drops-per-second" typ="num">每秒接口队列丢弃数</ArgTableRow>
<ArgTableRow arg="tx-errors-per-second" typ="num">每秒发送错误数</ArgTableRow>
</ArgTable>
