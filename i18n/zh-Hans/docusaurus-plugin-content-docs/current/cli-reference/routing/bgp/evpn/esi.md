---
sidebar_key: "cli-reference/routing/bgp/evpn/esi"
sidebar_position: 1
title: "esi"
source: https://manual.mikrotik.com/docs/cli-reference/routing/bgp/evpn/esi
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T16:16:28.598Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## routing/bgp/evpn/esi
**条件：** !smips
**类型：** 目录

已设置 `esi` 的 bonding 接口的以太网段，用于 EVPN 多归属（只读）。请参阅 [EVPN](/docs/user-guides/routing-and-networking-protocols/unicast) 页面。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="inactive">The Ethernet segment entry is inactive.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="esi" typ="object { esi-value: super { byte0: string
, [byte1] :string
, [byte2] :string
, [byte3] :string
, [byte4] :string
, [byte5] :string
, [byte6] :string
, [byte7] :string
, [byte8] :string
, [byte9] :string
 }
 }">Ethernet segment identifier, from the bond's `esi` property.</ArgTableRow>
<ArgTableRow arg="bond" typ="iface_enum">Bonding interface with this ESI.</ArgTableRow>
<ArgTableRow arg="peers" typ="multi { peer: ip6Addr
 }">VTEP addresses of the other leaves that advertise an Ethernet segment route for the same ESI.</ArgTableRow>
<ArgTableRow arg="bds" typ="multi { array-id, array-id, array-id, bd: super { [vlan] vlan-num
, [vxlan] /iface_enum
, [role] /enum (non-df | df)
 }
 }">
Bridge domains of the segment, each as VLAN ID, VXLAN interface and the designated forwarder role of this leaf, for example `vlan-10/vxlan1010/df`.
- `df` - This leaf is the designated forwarder for the VLAN.
- `non-df` - Another leaf of the segment is the designated forwarder.
</ArgTableRow>
</ArgTable>
