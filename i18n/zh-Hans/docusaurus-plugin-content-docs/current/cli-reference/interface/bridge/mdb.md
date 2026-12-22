---
sidebar_key: "cli-reference/interface/bridge/mdb"
sidebar_position: 4
title: "mdb"
source: https://manual.mikrotik.com/docs/cli-reference/interface/bridge/mdb
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/bridge/mdb 
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">invalid</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="group" typ="address (flags=46m)" mandatory="1">条目的 IPv4、IPv6 或 MAC 组播地址。无法为链路本地组播组 224.0.0.0/24 和 ff02::1 创建静态条目，因为这些数据包始终在所有端口和 VLAN 上泛洪。</ArgTableRow>
<ArgTableRow arg="interface" typ="multi { array-id, interface: iface_enum
 }" mandatory="1">组播组向其转发的网桥端口。</ArgTableRow>
<ArgTableRow arg="bridge" typ="iface_enum" mandatory="1">MDB 条目所归属的网桥接口。</ArgTableRow>
<ArgTableRow arg="vid" typ="num">创建 MDB 条目所在的 VLAN ID。该属性仅在启用 `vlan-filtering` 时适用。未指定 VLAN ID 时，条目以 shared-VLAN 模式工作，并适用于特定端口的所有已定义 VLAN ID。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="on-interface" typ="multi { array-id, interface: iface_enum
 }">已订阅组播组的网桥端口。</ArgTableRow>
</ArgTable>
