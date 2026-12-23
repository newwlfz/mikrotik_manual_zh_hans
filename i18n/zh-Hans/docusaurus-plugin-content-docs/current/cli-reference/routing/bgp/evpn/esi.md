---
sidebar_key: "cli-reference/routing/bgp/evpn/esi"
sidebar_position: 1
title: "esi"
source: https://manual.mikrotik.com/docs/cli-reference/routing/bgp/evpn/esi
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## routing/bgp/evpn/esi 
**Conditions:** !smips
**类型：** Directory

已设置 `esi` 的 bonding 接口的以太网段，用于 EVPN 多归属（只读）。请参阅 [EVPN](/docs/user-guides/routing-and-networking-protocols/unicast) 页面。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="inactive">Ethernet 段条目处于非活动状态。</ArgTableRow>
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
 }">Ethernet 段标识符，取自 bond 的 `esi` 属性。</ArgTableRow>
<ArgTableRow arg="bond" typ="iface_enum">使用此 ESI 的 bond 接口。</ArgTableRow>
<ArgTableRow arg="peers" typ="multi { peer: ip6Addr
 }">其他为同一 ESI 通告 Ethernet 段路由的 leaf 的 VTEP 地址。</ArgTableRow>
<ArgTableRow arg="bds" typ="multi { array-id, array-id, array-id, bd: super { [vlan] vlan-num
, [vxlan] /iface_enum
, [role] /enum (non-df | df)
 }
 }">
该网段的网桥域，每项表示为 VLAN ID、VXLAN 接口以及此叶节点的指定转发者角色，例如 `vlan-10/vxlan1010/df`。
- `df` - 此叶节点是该 VLAN 的指定转发者。
- `non-df` - 该网段的另一个叶节点是指定转发者。
</ArgTableRow>
</ArgTable>
