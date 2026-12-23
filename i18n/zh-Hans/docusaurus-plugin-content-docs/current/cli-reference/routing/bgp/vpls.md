---
sidebar_key: "cli-reference/routing/bgp/vpls"
sidebar_position: 7
title: "vpls"
source: https://manual.mikrotik.com/docs/cli-reference/routing/bgp/vpls
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## routing/bgp/vpls 
**Conditions:** !smips
**类型：** Directory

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
<ArgTableRow arg="rd" typ="address (flags=R)" unset="1">指定附加到 VPLS NLRI 的值，以便接收路由器能够区分否则看起来相同的通告。这意味着必须为每个 VPLS 使用唯一的 route distinguisher。对于组成同一 VPLS 的所有路由器上的某个 VPLS，不必使用相同的 route distinguisher，因为 distinguisher 不用于判断某个 BGP NLRI 是否与特定 VPLS 相关（此用途由 Route Target 属性承担）；但不同的 VPLS 必须具有不同的 distinguisher。接受三种格式：`<AS>:<number>`、`<AS>L:<number>` 和 `<IPv4 address>:<number>`。详情请参阅 [Route Distinguisher and Route Target](/docs/user-guides/routing-and-networking-protocols/route-distinguisher-and-route-target)。</ArgTableRow>
<ArgTableRow arg="site-id" typ="num" unset="1">唯一的站点标识符。每个站点都必须具有唯一的 site-id。RFC 4761 风格的 VPLS 信令必须设置该参数。</ArgTableRow>
<ArgTableRow arg="cisco-id" typ="address" unset="1">唯一标识符。cisco 风格的 VPLS 信令必须设置该参数。大多数情况下不应使用该参数，任何现代软件都支持 RFC 4761 风格的信令（参见 site-id 参数）。该参数由 l2-router-id 和 RD 合并而成，例如：10.155.155.1&amp;6550:123</ArgTableRow>
<ArgTableRow arg="import-route-targets" typ="multi { array-id, rt: address (flags=R)
 }" unset="1">该设置通过比较从 BGP NLRI 接收到的 route target，来确定 BGP NLRI 是否与特定 VPLS 相关。</ArgTableRow>
<ArgTableRow arg="export-route-targets" typ="multi { array-id, rt: address (flags=R)
 }" unset="1">该设置用于为一个或多个 route target 标记 BGP NLRI，远端使用 `import-route-targets` 时会用到这些 route target。</ArgTableRow>
<ArgTableRow arg="local-pref" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="interface-list" typ="enum" unset="1"></ArgTableRow>
<ArgTableRow arg="pw-type" typ="enum (tagged-ethernet | raw-ethernet | vpls)" unset="1">伪线类型（RFC 4447 第 5.2 节）。默认使用 `raw-ethernet`。</ArgTableRow>
<ArgTableRow arg="pw-l2mtu" typ="num" unset="1">向远端对等体通告的 L2MTU 值（RFC 4447 第 5.2 节）。</ArgTableRow>
<ArgTableRow arg="pw-control-word" typ="enum (default | enabled | disabled)" unset="1">
动态伪线是否使用 Control Word（RFC 4623 第 4 节）。详情请参阅 [VPLS Control Word](/docs/user-guides/routing-and-networking-protocols/mpls/vpls/control-word) 文章。
- `default`（默认）- RFC 4761 VPLS（`site-id`）使用 Control Word。Cisco 风格的 VPLS（`cisco-id`）不使用。
- `enabled` - 使用 Control Word。
- `disabled` - 不使用 Control Word。
</ArgTableRow>
<ArgTableRow arg="bridge" typ="iface_enum" unset="1">RouterOS 将动态 VPLS 接口添加到的网桥。</ArgTableRow>
<ArgTableRow arg="bridge-cost" typ="num" unset="1">网桥端口的开销。</ArgTableRow>
<ArgTableRow arg="bridge-horizon" typ="num" unset="1">动态 VPLS 接口的网桥水平分割。设置为 `none` 时，不使用网桥的 `horizon`。</ArgTableRow>
<ArgTableRow arg="bridge-pvid" typ="num" unset="1">分配给动态网桥接口的端口 VLAN ID（pvid）。仅当网桥的 `vlan-filtering` 设置为 `yes` 时生效。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="current-peers" typ="string"></ArgTableRow>
</ArgTable>
