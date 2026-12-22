---
sidebar_key: "cli-reference/tool/flood-ping"
sidebar_position: 8
title: "flood-ping"
source: https://manual.mikrotik.com/docs/cli-reference/tool/flood-ping
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## tool/flood-ping
**条件：** !smips
**类型：** 命令

向一个主机发送一系列 ICMP echo 请求，仅显示总数。在 SMIPS 设备上不可用。需要 `traffic-gen` device-mode 功能；缺少该功能时，命令将报错 `failure: not allowed by device-mode`。示例请参阅 [Flood Ping](./flood-ping.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="alt { ipv6: ip6Addr
, ip: ipAddr
 }">要 Ping 的主机的 IPv4 或 IPv6 地址。</ArgTableRow>
<ArgTableRow arg="count" typ="num">发送的请求数，`0..1000`。</ArgTableRow>
<ArgTableRow arg="size" typ="num">每个请求的大小，`10..1500`。</ArgTableRow>
<ArgTableRow arg="timeout" typ="time">等待每个回复的时间，`00:00:00.010..00:00:05`（10 ms 至 5 s）。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="sent" typ="num">已发送的请求数。</ArgTableRow>
<ArgTableRow arg="received" typ="num">收到的应答数。与 `sent` 的差值即为丢包数。</ArgTableRow>
<ArgTableRow arg="min-rtt" typ="time">本次运行的最短往返时间。</ArgTableRow>
<ArgTableRow arg="avg-rtt" typ="time">本次运行的平均往返时间。</ArgTableRow>
<ArgTableRow arg="max-rtt" typ="time">本次运行的最长往返时间。</ArgTableRow>
</ArgTable>
