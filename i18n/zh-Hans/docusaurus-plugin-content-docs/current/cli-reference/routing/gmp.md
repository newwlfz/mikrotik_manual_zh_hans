---
sidebar_key: "cli-reference/routing/gmp"
sidebar_position: 6
title: "gmp"
source: https://manual.mikrotik.com/docs/cli-reference/routing/gmp
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T16:45:06.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## routing/gmp
**类型：** 目录

多播接收者（组管理协议）。每个条目都会让其接口像主机一样加入多播组：IGMP 用于 IPv4 组，MLD 用于 IPv6 组。可用它来测试多播路由和 IGMP/MLD 侦听。详情请参阅 [组管理协议](/docs/user-guides/routing-and-networking-protocols/multicast/group-management-protocol) 页面。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">The entry is disabled. Disabling an entry makes its interfaces leave its groups.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interfaces" typ="object { interface: iface_enum
 }">Name of the interface, multiple interfaces and interface lists are supported.</ArgTableRow>
<ArgTableRow arg="groups" typ="object { group: address (flags=46)
 }">The multicast group address to be used by the interface, multiple group addresses are supported. The interfaces join IPv4 groups with IGMP (IGMPv3 reports by default) and IPv6 groups with MLD (MLDv2 reports by default).</ArgTableRow>
<ArgTableRow arg="exclude" typ="switch">
Filter mode of the IGMPv3 or MLDv2 report.
- Not set (default) - Include mode: the interfaces ask for the groups from the addresses in `sources` only. With an empty `sources`, the interfaces send an exclude-mode report with no sources, which asks for the groups from all sources.
- Set - Exclude mode: the interfaces ask for the groups from all sources except the addresses in `sources`.
</ArgTableRow>
<ArgTableRow arg="sources" typ="object { source: address (flags=46)
 }" unset="1">The source address list used by the interface, multiple source addresses are supported. This setting has an effect when IGMPv3 or MLDv2 protocols are active. With `sources`, a multicast router creates a source-specific (S,G) entry for each source.</ArgTableRow>
</ArgTable>
