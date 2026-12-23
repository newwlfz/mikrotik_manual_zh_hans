---
sidebar_key: "cli-reference/interface/detect-internet/state"
sidebar_position: 1
title: "state"
source: https://manual.mikrotik.com/docs/cli-reference/interface/detect-internet/state
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/detect-internet/state 
**类型：** Directory

Detect Internet 监视的每个接口的只读状态（[`/interface/detect-internet`](/docs/cli-reference/interface/detect-internet/docs/cli-reference/interface/detect-internet) 中 `detect-interface-list` 的接口）。详情请参阅 [Detect Internet](/docs/diagnostics-monitoring-and-troubleshooting)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="iface_enum">被监视的接口。</ArgTableRow>
<ArgTableRow arg="state" typ="enum (no-link | unknown | lan | wan | internet | slave) { no-link:0, unknown:1, lan:2, wan:3, internet:4, slave:5 }">
接口状态：
- `no-link` - 接口没有链路。
- `unknown` - 路由器正在检查接口，大约持续 6 秒。
- `lan` - 二层接口的起始状态，以及链路变化后的状态。停留在 `lan` 状态达一小时的接口会被锁定，直到下一次链路变化。
- `wan` - 路由器到 8.8.8.8 的活动路由经过该接口。三层隧道在链路建立后变为 `wan`。`wan` 接口只有在链路变化后才会回到 `lan`。
- `internet` - 路由器通过该 `wan` 接口在 UDP 端口 30000 上访问 `cloud.mikrotik.com`。
- `slave` - 该接口是网桥或其他接口的端口。
</ArgTableRow>
<ArgTableRow arg="state-change-time" typ="date">接口进入当前状态的时间。</ArgTableRow>
<ArgTableRow arg="cloud-rtt" typ="time">最后一次通过该接口进行云检查的往返时间。接口不是 `internet` 时为空。</ArgTableRow>
</ArgTable>
