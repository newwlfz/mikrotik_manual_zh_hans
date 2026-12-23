---
sidebar_key: "cli-reference/interface/ethernet/switch/unicast-fdb"
title: "unicast-fdb"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/unicast-fdb
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/ethernet/switch/unicast-fdb 
**系统能力：** musicswitch
**类型：** Directory

单播转发表最多支持 16K 条 MAC 表项。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
<ArgTableRow arg="D" typ="dynamic"></ArgTableRow>
<ArgTableRow arg="A" typ="active"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="mac-address" typ="macAddr" mandatory="1">当目的 MAC 或源 MAC 与表项匹配时，action 命令会应用于该数据包。</ArgTableRow>
<ArgTableRow arg="port" typ="alt { port: enum
, trunk: enum
 }" mandatory="1">单播 FDB 表项的匹配端口。</ArgTableRow>
<ArgTableRow arg="vlan-id" typ="num">单播 FDB 查找/学习 VLAN id。</ArgTableRow>
<ArgTableRow arg="action" typ="enum (forward | src-drop | dst-drop | src-and-dst-drop | ingress-port-policing-bypass | src-redirect-to-cpu | dst-redirect-to-cpu | src-and-dst-redirect-to-cpu) { forward:0, src-drop:1, dst-drop:2, src-and-dst-drop:3, ingress-port-policing-bypass:4, src-redirect-to-cpu:5, dst-redirect-to-cpu:6, src-and-dst-redirect-to-cpu:7 }">
UFDB 表项的操作。
- `dst-drop` - 当目的 MAC 与表项匹配时，数据包被丢弃。
- `dst-redirect-to-cpu` - 当目的 MAC 与表项匹配时，数据包被重定向到 CPU。
- `forward` - 数据包被转发。
- `src-and-dst-drop` - 当源 MAC 或目的 MAC 与表项匹配时，数据包被丢弃。
- `src-and-dst-redirect-to-cpu` - 当源 MAC 或目的 MAC 与表项匹配时，数据包被重定向到 CPU。
- `src-drop` - 当源 MAC 与表项匹配时，数据包被丢弃。
- `src-redirect-to-cpu` - 当源 MAC 与表项匹配时，数据包被重定向到 CPU。
</ArgTableRow>
<ArgTableRow arg="mirror" typ="bool">启用或禁用基于源 MAC 或目标 MAC 的镜像。</ArgTableRow>
<ArgTableRow arg="isolation-profile" typ="enum (promiscuous | isolated | community1 | community2) { promiscuous:0, isolated:1, community1:2, community2:3 }">MAC 级别的隔离配置文件。</ArgTableRow>
<ArgTableRow arg="svl" typ="bool">
单播 FDB 学习模式。
- `svl` - Shared VLAN Learning，学习/查找基于 MAC 地址，而非 VLAN ID。
- `ivl` - Independent VLAN Learning，学习/查找同时基于 MAC 地址和 VLAN ID。
</ArgTableRow>
<ArgTableRow arg="qos-group" typ="enum (none) { none:0xffffffff }">在 QoS group 菜单中定义的 QoS 组。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="age" typ="num"></ArgTableRow>
</ArgTable>
