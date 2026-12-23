---
sidebar_key: "cli-reference/interface/ethernet/switch/reserved-fdb"
sidebar_position: 20
title: "reserved-fdb"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/reserved-fdb
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/ethernet/switch/reserved-fdb 
**系统能力：** musicswitch
**类型：** Directory

Cloud Router Switch 支持 256 个 RFDB 表项。每个 RFDB 表项均可通过特定命令存储一个二层单播或组播 MAC 地址。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="mac-address" typ="macAddr" mandatory="1">保留 FDB 表项的匹配 MAC 地址。</ArgTableRow>
<ArgTableRow arg="action" typ="enum (forward | redirect-to-cpu | copy-to-cpu | drop) { forward:0, redirect-to-cpu:1, copy-to-cpu:2, drop:3 }">
RFDB 表项的动作。
- `copy-to-cpu` - 当数据包的目标 MAC 匹配该表项时，将数据包复制到 CPU。
- `drop` - 当数据包的目标 MAC 匹配该表项时，丢弃数据包。
- `forward` - 当数据包的目标 MAC 匹配该表项时，转发数据包。
- `redirect-to-cpu` - 当数据包的目标 MAC 匹配该表项时，将数据包重定向到 CPU。
</ArgTableRow>
<ArgTableRow arg="bypass-ingress-vlan-filter" typ="bool">允许匹配的数据包绕过 VLAN 过滤。</ArgTableRow>
<ArgTableRow arg="bypass-ingress-port-policing" typ="bool">允许匹配的数据包绕过 Ingress Port Policer。</ArgTableRow>
<ArgTableRow arg="qos-group" typ="enum (none) { none:0xffffffff }">在 QoS 组菜单中定义的 QoS 组。</ArgTableRow>
</ArgTable>
