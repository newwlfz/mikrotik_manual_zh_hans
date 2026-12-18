---
sidebar_key: "cli-reference/routing/bgp/vpls"
sidebar_position: 7
title: "vpls"
source: https://manual.mikrotik.com/docs/cli-reference/routing/bgp/vpls
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T16:16:28.598Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## routing/bgp/vpls
**条件：** !smips
**类型：** 目录

此菜单列出所有已配置的基于 BGP 的 VPLS 实例。这些实例允许路由器通告 VPLS BGP NLRI，并表明该路由器属于特定的客户 VPLS 网络。

基于 MP-BGP 的自动发现和信令（RFC 4761）。

Cisco VPLS BGP-based auto-discovery (draft-ietf-l2vpn-signaling-08).

为基于 BGP 的 VPLS 支持多个导入/导出的路由目标扩展团体（同时支持 RFC 4761 和 draft-ietf-l2vpn-signaling-08）。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" unset="1"></ArgTableRow>
<ArgTableRow arg="vrf" typ="enum" unset="1"></ArgTableRow>
<ArgTableRow arg="rd" typ="address (flags=R)" unset="1">Specifies the value that gets attached to VPLS NLRI so that receiving routers can distinguish advertisements that may otherwise look the same. This implies that a unique route-distinguisher for every VPLS must be used. It is not necessary to use the same route distinguisher for some VPLS on all routers forming that VPLS as distinguisher is not used for determining if some BGP NLRI is related to a particular VPLS (Route Target attribute is used for this), but it is mandatory to have different distinguishers for different VPLSes. Accepts three formats: `<AS>:<number>`, `<AS>L:<number>` and `<IPv4 address>:<number>`. See [Route Distinguisher and Route Target](/docs/user-guides/routing-and-networking-protocols/route-distinguisher-and-route-target).</ArgTableRow>
<ArgTableRow arg="site-id" typ="num" unset="1">Unique site identifier. Each site must have a unique site-id. A parameter must be set for&nbsp;RFC 4761 style VPLS signaling.</ArgTableRow>
<ArgTableRow arg="cisco-id" typ="address" unset="1">Unique identifier. A parameter must be set for cisco-style VPLS signaling. In most cases this should not be used, any modern software supports RFC 4761 style signaling (see site-id parameter). Parameter is a merge of l2-router-id and RD, for example: 10.155.155.1&amp;6550:123</ArgTableRow>
<ArgTableRow arg="import-route-targets" typ="multi { array-id, rt: address (flags=R)
 }" unset="1">The setting is used to determine if BGP NLRI is related to a particular VPLS, by comparing route targets received from BGP NLRI.</ArgTableRow>
<ArgTableRow arg="export-route-targets" typ="multi { array-id, rt: address (flags=R)
 }" unset="1">The setting is used to tag BGP NLRI with one or more route targets which on the remote side is used by `import-route-targets`.</ArgTableRow>
<ArgTableRow arg="local-pref" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="interface-list" typ="enum" unset="1"></ArgTableRow>
<ArgTableRow arg="pw-type" typ="enum (tagged-ethernet | raw-ethernet | vpls)" unset="1">Pseudowire type (RFC 4447 Section 5.2). By default, `raw-ethernet` is used.</ArgTableRow>
<ArgTableRow arg="pw-l2mtu" typ="num" unset="1">L2MTU value advertised to a remote peer (RFC 4447 Section 5.2).</ArgTableRow>
<ArgTableRow arg="pw-control-word" typ="enum (default | enabled | disabled)" unset="1">
Whether the dynamic pseudowires use the control word (RFC 4623 Section 4). Read more in the [VPLS Control Word](/docs/user-guides/routing-and-networking-protocols/mpls/vpls/control-word) article.
- `default` (default) - RFC 4761 VPLS (`site-id`) uses the control word. Cisco-style VPLS (`cisco-id`) does not.
- `enabled` - Use the control word.
- `disabled` - Do not use the control word.
</ArgTableRow>
<ArgTableRow arg="bridge" typ="iface_enum" unset="1">Bridge that RouterOS adds the dynamic VPLS interfaces to.</ArgTableRow>
<ArgTableRow arg="bridge-cost" typ="num" unset="1">Cost of the bridge port.</ArgTableRow>
<ArgTableRow arg="bridge-horizon" typ="num" unset="1">Bridge horizon of the dynamic VPLS interfaces. When set to `none`, bridge `horizon` is not used.</ArgTableRow>
<ArgTableRow arg="bridge-pvid" typ="num" unset="1">Port VLAN ID (pvid) assigned to a dynamically bridged interface. Applies only when bridge `vlan-filtering` is set to `yes`.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="current-peers" typ="string"></ArgTableRow>
</ArgTable>
