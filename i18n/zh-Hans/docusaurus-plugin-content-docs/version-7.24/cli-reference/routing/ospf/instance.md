---
title: "instance"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/routing/ospf/instance
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/ospf/instance 
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string"></ArgTableRow>
<ArgTableRow arg="version" typ="enum (2 | 3)">该实例将运行的 OSPF 版本（IPv4 使用 v2，IPv6 使用 v3）。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">该 OSPF 实例所运行的 VRF 表。</ArgTableRow>
<ArgTableRow arg="router-id" typ="alt { ip: ipAddr
, id: enum
 }">OSPF 路由器 ID。可显式设置为 IP 地址，或设置为 router-id 实例的名称。</ArgTableRow>
<ArgTableRow arg="out-filter-select" typ="enum" unset="1">用于输出选择的 `routing filter select` 链名称。输出仅处理**外部**路由。</ArgTableRow>
<ArgTableRow arg="out-filter-chain" typ="enum" unset="1"></ArgTableRow>
<ArgTableRow arg="originate-default" typ="enum (never | always | if-installed)" unset="1">指定默认路由（`0.0.0.0/0`）的分发方式。</ArgTableRow>
<ArgTableRow arg="in-filter-chain" typ="enum" unset="1">用于入站前缀的[路由过滤器](../../../user-guides/routing-and-networking-protocols/route-selection-and-filtering.md#route-filtering)链的名称。</ArgTableRow>
<ArgTableRow arg="routing-table" typ="enum" unset="1"></ArgTableRow>
<ArgTableRow arg="mpls-te-address" typ="address (flags=64)" unset="1"></ArgTableRow>
<ArgTableRow arg="mpls-te-area" typ="ipAddr" unset="1">用于 MPLS 流量工程的区域。TE Opaque LSA 在该区域中生成。最多只能有一个 OSPF 实例配置 `mpls-te-area`。</ArgTableRow>
<ArgTableRow arg="domain-id" typ="address (flags=R)" unset="1">MPLS 相关参数。标识该实例的 OSPF 域。该值作为 BGP 扩展团体属性附加到以 VPNv4 路由重分发到 BGP 的 OSPF 路由上，并在 BGP VPNv4 路由重分发回 OSPF 时用于确定为该路由生成 `inter-area` 还是 `AS-external` LSA。默认使用 Null domain-id，如 [RFC 4577](https://tools.ietf.org/html/rfc4577) 所述。</ArgTableRow>
<ArgTableRow arg="domain-tag" typ="num" unset="1">如果设置，则在路由重分发中使用（作为此路由器生成的所有外部 LSA 中的 route-tag），并在路由计算中使用（所有带有此 route tag 的外部 LSA 都将被忽略）。与较旧的 Cisco 系统互操作时需要。默认不设置。</ArgTableRow>
<ArgTableRow arg="use-dn" typ="bool" unset="1">强制使用或忽略 DN 位。在某些 CE-PE 场景中很有用，可将 `intra-area` 路由注入 VRF。如果未设置参数，则按照 RFC 使用 DN 位。</ArgTableRow>
<ArgTableRow arg="redistribute" typ="ubit (connected, static, rip, ospf, isis, bgp, vpn, dhcp, fantasy, modem, bgp-mpls-vpn, slaac)" unset="1">启用特定路由类型的重分发。</ArgTableRow>
</ArgTable>
