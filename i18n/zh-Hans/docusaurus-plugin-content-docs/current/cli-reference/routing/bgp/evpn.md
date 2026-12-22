---
sidebar_key: "cli-reference/routing/bgp/evpn"
title: "evpn"
source: https://manual.mikrotik.com/docs/cli-reference/routing/bgp/evpn
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/bgp/evpn
**条件：** !smips
**类型：** 目录

EVPN 实例。每个条目将一个 BGP 实例关联到一个 VNI 或一个 VNI 范围。RouterOS 使用这些 VNI 控制 VXLAN 接口：它会将其他叶子节点的 VTEP 作为动态表项添加，并将其背后的 MAC 地址添加到网桥主机表。示例请参阅 [EVPN](./evpn.md) 页面。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">EVPN 条目已禁用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" unset="1">EVPN 条目名称。在 `set` 和 `remove` 中使用 `[find name=...]` 引用该条目。</ArgTableRow>
<ArgTableRow arg="instance" typ="enum" mandatory="1">此 EVPN 分配到的 BGP 实例。自动路由区分符使用实例的 `router-id`，自动路由目标使用其 AS 号。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum" unset="1">此 EVPN 实例将使用的 VRF 表名称。</ArgTableRow>
<ArgTableRow arg="rd" typ="address (flags=R)" unset="1">此条目所发起路由的路由区分符。它用于区分每个 leaf 和每个 EVPN 条目的路由，因此应使用对每个 leaf 和每个条目都唯一的值。未设置时，RouterOS 使用 `<router ID of the BGP instance>:<n>`，其中 `n` 是该条目的内部 ID（`print show-ids`）。当 `vni` 为范围时为必需项：否则该条目会显示 `rd must be specified for bundled vlans`。</ArgTableRow>
<ArgTableRow arg="vni" typ="object { range: range
 }" unset="1">此条目控制的 VNI，或 VNI 范围，例如 `1010-1020`（VLAN 感知捆绑包）。EVPN 控制具有这些 VNI 的 VXLAN 接口。如果 VXLAN 接口的 VNI 不在任何 EVPN 条目中，则该接口不会从 EVPN 获得 VTEP。VNI 范围的路由会在 Ethernet tag 字段中携带 VNI。范围需要 `rd`、`import.route-targets` 和 `export.route-targets`。</ArgTableRow>
<ArgTableRow arg="import.route-targets" typ="object { route-target: address (flags=R)
 }" unset="1">用于导入 EVPN 路由的路由目标列表。没有匹配路由目标的路由不会被导入：其 VTEP 和 MAC 地址不会被使用。对于仅有一个 VNI 的条目，如果未设置该项，则该条目会导入路由目标为 `<AS>:<VNI>` 形式的任何路由，可来自任意 AS（对于 VNI 1010，如 `65002:1010` 和 `1010:1010`）。带有 IP 地址的路由目标（例如 `192.0.2.2:1010`）不会自动导入。VNI 范围需要显式的路由目标：仅设置 `rd` 时，各 leaf 不会添加彼此的 VTEP。</ArgTableRow>
<ArgTableRow arg="export.route-targets" typ="object { route-target: address (flags=R)
 }" unset="1">导出时会添加到 EVPN 路由的路由目标列表。对于仅有一个 VNI 的条目，如果未设置该项，则路由目标为 `<local AS>:<VNI>`。未设置时，VNI 范围的路由不会获得路由目标。</ArgTableRow>
</ArgTable>
