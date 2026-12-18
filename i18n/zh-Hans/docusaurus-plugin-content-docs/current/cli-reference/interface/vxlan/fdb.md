---
sidebar_key: "cli-reference/interface/vxlan/fdb"
sidebar_position: 1
title: "fdb"
source: https://manual.mikrotik.com/docs/cli-reference/interface/vxlan/fdb
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-18T01:48:10.691Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## interface/vxlan/fdb
**类型：** 目录

查看 VXLAN 转发数据库（FDB），该数据库将学习到的内部 MAC 地址映射到远程 VTEP 地址，以便进行单播转发。有关学习和转发的详细信息，请参阅 [VXLAN 指南](/docs/bridging-and-switching)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="remote-ip" typ="alt { address: ipAddr
, ipv6-address: ip6Addr
 }">IPv4 or IPv6 address of the remote VTEP from which the MAC address was learned.</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">Learned inner source MAC address associated with the remote VTEP.</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum">VXLAN interface on which the MAC-to-VTEP mapping was learned.</ArgTableRow>
</ArgTable>
