---
sidebar_key: "cli-reference/interface/ethernet/switch/multicast-fdb"
sidebar_position: 11
title: "multicast-fdb"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/multicast-fdb
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/ethernet/switch/multicast-fdb 
**系统能力：** musicswitch
**类型：** Directory

CRS125 交换芯片在 MFDB 中最多支持 1024 个条目，用于组播转发。对于每个组播数据包，会在 MFDB 中执行目标 MAC 或目标 IP 查找。MFDB 条目不会自动学习，只能手动配置。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
<ArgTableRow arg="D" typ="dynamic"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="alt { mac-address: macAddr
, ip-address: ipAddr
 }" mandatory="1">用于匹配组播数据包的 IP 地址或 MAC 地址。</ArgTableRow>
<ArgTableRow arg="ports" typ="multi { array-id }" mandatory="1">组播流量的成员端口。</ArgTableRow>
<ArgTableRow arg="vlan-id" typ="num">组播 FDB 查询 VLAN ID。如果 VLAN 学习模式为 IVL，则 VLAN ID 为查询 ID；否则 VLAN ID = 0。</ArgTableRow>
<ArgTableRow arg="svl" typ="bool">
组播 FDB 学习模式。
- `svl` - 共享 VLAN 学习（Shared VLAN Learning），学习和查询基于 MAC 地址，而不是 VLAN ID。
- `ivl` - 独立 VLAN 学习（Independent VLAN Learning），学习和查询同时基于 MAC 地址和 VLAN ID。
</ArgTableRow>
<ArgTableRow arg="bypass-vlan-filter" typ="bool">允许对匹配的多播数据包绕过 VLAN 过滤。</ArgTableRow>
<ArgTableRow arg="qos-group" typ="enum (none) { none:0xffffffff }">在 QoS 组菜单中定义的 QoS 组。</ArgTableRow>
</ArgTable>
