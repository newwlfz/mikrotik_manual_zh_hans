---
sidebar_key: "cli-reference/routing/bgp/vpn"
sidebar_position: 8
title: "vpn"
source: https://manual.mikrotik.com/docs/cli-reference/routing/bgp/vpn
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## routing/bgp/vpn 
**Conditions:** !smips
**类型：** Directory

L3VPN VPNv4/VPNv6 实例配置。每个条目使用路由区分符和导出路由目标，将 VRF 的路由作为 VPN 路由导出，并将路由目标位于其导入列表中的 VPN 路由导入到该 VRF。VPN 路由通过承载 VPN 地址族（`afi=vpnv4`）的 BGP 连接交换，也可在同一路由器的 VRF 之间交换，无需 BGP 会话。请参阅 [VRF](/docs/cli-reference/ip/vrf)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">该条目处于非活动状态，例如因为其 VRF 已禁用（此时该条目会显示注释 `vrf not active`）。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" unset="1">VPN 条目的名称。该名称会出现在其导出和导入的路由的 `belongs-to` 值中。</ArgTableRow>
<ArgTableRow arg="instance" typ="enum" mandatory="1">该 VPN 分配到的实例名称。</ArgTableRow>
<ArgTableRow arg="route-distinguisher" typ="string" mandatory="1">添加到导出路由的路由区分符，格式为 `<AS>:<number>`、`<AS>L:<number>` 或 `<IPv4 address>:<number>`（例如 `65000:1`、`4200000001:1` 或 `1.1.1.1:111`）。不超过 65535 的 AS 号生成带 4 字节编号的 type 0 RD。大于 65535 的 AS 号，或带 `L` 的 AS 号，生成带 2 字节编号的 type 2 RD。路由区分符使来自不同 VPN 的相同前缀路由成为相互独立的 VPN 路由，因此租户可以使用重叠的 IP 地址范围。如果两个 PE 上的值相同，BGP 会为两者都导出的前缀选出一条最佳路由，且每个 PE 都优先选择自身导出的路由。如果每个 PE（每个站点）上的值不同，则两条路由都会保留并导入 VRF，此时另一站点的路由作为候选等待。MLAG 对中的 RD 也应保持唯一。详情请参阅 [Route Distinguisher and Route Target](/docs/user-guides/routing-and-networking-protocols/route-distinguisher-and-route-target)。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum" mandatory="1">该 VPN 实例将使用的 VRF 表名称。</ArgTableRow>
<ArgTableRow arg="label-allocation-policy" typ="enum (per-vrf | per-prefix)" mandatory="1">
导出路由的 MPLS 标签分配方式。
- `per-vrf` - 该 VRF 的所有路由共用一个标签。
- `per-prefix` - 每条路由使用单独的标签。
</ArgTableRow>
<ArgTableRow arg="import.route-targets" typ="object { route-target: address (flags=R)
 }" unset="1">导入到 VRF 中的 VPN 路由的路由目标。路由目标的格式为 `<AS>:<number>`（2 字节或 4 字节 AS，其中 4 字节 AS 的编号范围为 0-65535）、`<AS>L:<number>` 或 `<IPv4 address>:<number>`，例如 `65000:1`、`4200000001:1` 或 `10.0.0.1:1`。详情请参阅 [Route Distinguisher and Route Target](/docs/user-guides/routing-and-networking-protocols/route-distinguisher-and-route-target)。</ArgTableRow>
<ArgTableRow arg="export.route-targets" typ="object { route-target: address (flags=R)
 }" unset="1">添加到导出的 VPN 路由中的路由目标，格式与 `import.route-targets` 相同。</ArgTableRow>
<ArgTableRow arg="import.filter-chain" typ="enum" unset="1">`routing/filter/rule` 链的名称，该链在 VPN 路由导入 VRF 之前对其进行过滤或修改，例如用于设置其 distance。</ArgTableRow>
<ArgTableRow arg="export.filter-select" typ="enum" unset="1">用于选择待导出前缀的 `routing/filter/select-chain` 名称。</ArgTableRow>
<ArgTableRow arg="export.filter-chain" typ="enum" unset="1">用于在导出前过滤前缀的 `routing/filter/chain` 名称。</ArgTableRow>
<ArgTableRow arg="export.redistribute" typ="ubit (connected, static, rip, ospf, isis, bgp, vpn, dhcp, fantasy, modem, slaac)" unset="1">以 VPN 路由形式导出的 VRF 路由类型。其他类型的路由保留在 VRF 中。</ArgTableRow>
</ArgTable>
