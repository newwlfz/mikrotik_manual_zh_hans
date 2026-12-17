---
sidebar_key: "cli-reference/interface/ethernet/switch/reserved-fdb"
sidebar_position: 20
title: "reserved-fdb"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/reserved-fdb
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T23:07:38.462Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/ethernet/switch/reserved-fdb
**系统能力：** musicswitch
**类型：** 目录

Cloud Router Switch 支持 256 个 RFDB 表项。每个 RFDB 表项均可通过特定命令存储一个二层单播或组播 MAC 地址。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="mac-address" typ="macAddr" mandatory="1">Matching MAC address for Reserved FDB entry.</ArgTableRow>
<ArgTableRow arg="action" typ="enum (forward | redirect-to-cpu | copy-to-cpu | drop) { forward:0, redirect-to-cpu:1, copy-to-cpu:2, drop:3 }">
Action for RFDB entry.
- `copy-to-cpu` - packets are copied to the CPU when their destination MAC matches the entry.
- `drop` - packets are dropped when their destination MAC matches the entry.
- `forward` - packets are forwarded when their destination MAC matches the entry.
- `redirect-to-cpu` - packets are redirected to the CPU when their destination MAC matches the entry.
</ArgTableRow>
<ArgTableRow arg="bypass-ingress-vlan-filter" typ="bool">Allows bypassing VLAN filtering for matching packets.</ArgTableRow>
<ArgTableRow arg="bypass-ingress-port-policing" typ="bool">Allows bypassing Ingress Port Policer for matching packets.</ArgTableRow>
<ArgTableRow arg="qos-group" typ="enum (none) { none:0xffffffff }">Defined QoS group from QoS group menu.</ArgTableRow>
</ArgTable>
