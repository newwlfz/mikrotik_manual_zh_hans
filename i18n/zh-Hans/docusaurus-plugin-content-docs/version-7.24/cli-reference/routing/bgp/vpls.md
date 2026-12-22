---
title: "vpls"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/routing/bgp/vpls
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/bgp/vpls
**条件：** !smips
**类型：** 目录

此菜单列出所有已配置的基于 BGP 的 VPLS 实例。这些实例允许路由器通告 VPLS BGP NLRI，并表明该路由器属于特定的客户 VPLS 网络。

基于 MP-BGP 的自动发现和信令（RFC 4761）。

Cisco VPLS 基于 BGP 的自动发现（draft-ietf-l2vpn-signaling-08）。

为基于 BGP 的 VPLS 支持多个导入/导出的路由目标扩展团体（同时支持 RFC 4761 和 draft-ietf-l2vpn-signaling-08）。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" unset="1"></ArgTableRow>
<ArgTableRow arg="vrf" typ="enum" unset="1"></ArgTableRow>
<ArgTableRow arg="rd" typ="address (flags=R)" unset="1">指定附加到 VPLS NLRI 的值，以便接收路由器能够区分否则可能看起来相同的通告。这意味着每个 VPLS 都必须使用唯一的 route-distinguisher。对于构成某个 VPLS 的所有路由器，不必为该 VPLS 使用相同的 route distinguisher，因为 distinguisher 不用于判断某个 BGP NLRI 是否与特定 VPLS 相关（此用途使用 Route Target 属性），但不同 VPLS 必须具有不同的 distinguisher。接受 3 种格式。[阅读更多>>](../../../user-guides/routing-and-networking-protocols/route-distinguisher-and-route-target.md)</ArgTableRow>
<ArgTableRow arg="site-id" typ="num" unset="1">唯一的站点标识符。每个站点都必须具有唯一的 site-id。RFC 4761 风格的 VPLS 信令必须设置该参数。</ArgTableRow>
<ArgTableRow arg="cisco-id" typ="address" unset="1">唯一标识符。cisco 风格的 VPLS 信令必须设置该参数。大多数情况下不应使用该参数，任何现代软件都支持 RFC 4761 风格的信令（参见 site-id 参数）。该参数由 l2-router-id 和 RD 合并而成，例如：10.155.155.1&amp;6550:123</ArgTableRow>
<ArgTableRow arg="import-route-targets" typ="multi { array-id, rt: address (flags=R)
 }" unset="1">该设置通过比较从 BGP NLRI 接收到的 route target，来确定 BGP NLRI 是否与特定 VPLS 相关。</ArgTableRow>
<ArgTableRow arg="export-route-targets" typ="multi { array-id, rt: address (flags=R)
 }" unset="1">该设置用于为一个或多个 route target 标记 BGP NLRI，远端使用 `import-route-targets` 时会用到这些 route target。</ArgTableRow>
<ArgTableRow arg="local-pref" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="interface-list" typ="enum" unset="1"></ArgTableRow>
<ArgTableRow arg="pw-type" typ="enum (tagged-ethernet | raw-ethernet | vpls)" unset="1">Pseudowire 类型（RFC 4447 第 5.2 节）。默认使用 `raw-ethernet`。</ArgTableRow>
<ArgTableRow arg="pw-l2mtu" typ="num" unset="1">向远端对等体通告的 L2MTU 值（RFC 4447 第 5.2 节）。</ArgTableRow>
<ArgTableRow arg="pw-control-word" typ="enum (default | enabled | disabled)" unset="1">启用或禁用 Control Word 的使用（RFC 4623 第 4 节）。常规 VPLS 隧道与 Cisco 风格 VPLS 隧道的默认值不同。Cisco 风格默认禁用 Control Word。详情请参阅 [VPLS Control Word](../../../user-guides/routing-and-networking-protocols/mpls/vpls/control-word.md) 一文。</ArgTableRow>
<ArgTableRow arg="bridge" typ="iface_enum" unset="1">VPLS 接口所属的 [网桥](../../interface/bridge.md)。</ArgTableRow>
<ArgTableRow arg="bridge-cost" typ="num" unset="1">网桥端口开销。</ArgTableRow>
<ArgTableRow arg="bridge-horizon" typ="num" unset="1">设置为 `none` 时，不使用网桥 `horizon`。</ArgTableRow>
<ArgTableRow arg="bridge-pvid" typ="num" unset="1">分配给动态加入网桥的接口的端口 VLAN ID（pvid）。仅当 [网桥 `vlan-filtering`](../../interface/bridge.md#vlan-filtering) 设置为 `yes` 时适用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="current-peers" typ="string"></ArgTableRow>
</ArgTable>
