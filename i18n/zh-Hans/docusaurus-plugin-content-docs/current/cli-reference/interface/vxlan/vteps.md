---
sidebar_key: "cli-reference/interface/vxlan/vteps"
sidebar_position: 2
title: "vteps"
source: https://manual.mikrotik.com/docs/cli-reference/interface/vxlan/vteps
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-18T01:48:10.691Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## interface/vxlan/vteps
**类型：** 目录

查看并配置远程 VXLAN 隧道端点（VTEP）。静态条目为广播、未知单播和组播流量提供头端复制，并可携带 `comment`；动态条目可由 EVPN 提供。转发和配置示例请参阅 [VXLAN 指南](/docs/bridging-and-switching)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="D" typ="dynamic">Whether the VTEP entry is dynamic rather than statically configured.</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">Whether the VTEP entry is disabled.</ArgTableRow>
<ArgTableRow arg="H" typ="hw-offloaded">Whether the VTEP entry is hardware-offloaded on a supported device.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">Name of the VXLAN interface to which this remote VTEP entry belongs.</ArgTableRow>
<ArgTableRow arg="remote-ip" typ="alt { address: ipAddr
, ipv6-address: ip6Addr
 }" mandatory="1">IPv4 or IPv6 address of the remote VTEP used for broadcast, unknown-unicast, and multicast (BUM) flooding. Without a multicast underlay, the router replicates BUM traffic to every static VTEP. Static entries do not restrict received packets and are not access-control rules. The address family must match the VXLAN interface `vteps-ip-version`; opposite-family entries are ignored.</ArgTableRow>
</ArgTable>
