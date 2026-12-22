---
sidebar_key: "cli-reference/interface/vpls/monitor"
sidebar_position: 1
title: "monitor"
source: https://manual.mikrotik.com/docs/cli-reference/interface/vpls/monitor
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/vpls/monitor
**条件：** !smips
**类型：** 命令

该命令显示当前 VPLS 接口的状态。

例如：

```ros
[admin@10.0.11.23] /interface/vpls> monitor vpls2
remote-label: 800000
local-label: 43
remote-status: 
transport: 10.255.11.201/32
transport-nexthop: 10.0.11.201
imposed-labels: 800000
```

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="remote-label" typ="num">远程对端为此伪线分配的 MPLS 标签（RFC 4447 第 5.1 节）。</ArgTableRow>
<ArgTableRow arg="local-label" typ="num">本地为此伪线分配的 MPLS 标签（RFC 4447 第 5.1 节）。</ArgTableRow>
<ArgTableRow arg="remote-status" typ="ubit (not-forwarding, attachment-circuit-rx-fault, attachment-circuit-tx-fault, pw-rx-fault, pw-tx-fault)">通过 LDP 状态信令从远程对端接收的伪线状态（RFC 4447 第 5.4 节）。</ArgTableRow>
<ArgTableRow arg="remote-group" typ="num">远程对端的组 ID，用于 LDP 状态撤销聚合（RFC 4447 第 5.3 节）。</ArgTableRow>
<ArgTableRow arg="te-tunnel" typ="enum">传输隧道名称。当 VPLS 运行于 [流量工程](../../mpls/traffic-eng.md) 隧道上时显示。</ArgTableRow>
<ArgTableRow arg="nexthops" typ="object { label: enum (expl-null | alert | expl-null6 | impl-null) { expl-null:0, alert:1, expl-null6:2, impl-null:3 }
, nh: address
, interface: iface_enum
 }">正在使用的传输下一跳。</ArgTableRow>
</ArgTable>
