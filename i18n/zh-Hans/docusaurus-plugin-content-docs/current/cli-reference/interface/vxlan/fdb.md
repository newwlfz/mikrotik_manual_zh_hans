---
sidebar_key: "cli-reference/interface/vxlan/fdb"
sidebar_position: 1
title: "fdb"
source: https://manual.mikrotik.com/docs/cli-reference/interface/vxlan/fdb
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/vxlan/fdb
**类型：** 目录

查看 VXLAN 转发数据库（FDB），该数据库将学习到的内部 MAC 地址映射到远程 VTEP 地址，以便进行单播转发。有关学习和转发的详细信息，请参阅 [VXLAN 指南](../../../bridging-and-switching.md)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="remote-ip" typ="alt { address: ipAddr
, ipv6-address: ip6Addr
 }">学习到该 MAC 地址的远程 VTEP 的 IPv4 或 IPv6 地址。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">学习到的内部源 MAC 地址，与远程 VTEP 关联。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum">学习到 MAC 到 VTEP 映射所在的 VXLAN 接口。</ArgTableRow>
</ArgTable>
