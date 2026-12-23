---
sidebar_key: "cli-reference/routing/ospf/instance"
sidebar_position: 2
title: "instance"
source: https://manual.mikrotik.com/docs/cli-reference/routing/ospf/instance
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## routing/ospf/instance 
**类型：** Directory

OSPF 实例保存协议版本、router ID、重分发和过滤设置。区域、接口模板和静态邻居通过名称引用该实例。请参阅 [OSPF 配置指南](/docs/user-guides/routing-and-networking-protocols/unicast)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">OSPF 实例的名称。区域通过此名称引用该实例。</ArgTableRow>
<ArgTableRow arg="version" typ="enum (2 | 3)">该实例将运行的 OSPF 版本（IPv4 使用 v2，IPv6 使用 v3）。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">该 OSPF 实例所运行的 VRF 表。</ArgTableRow>
<ArgTableRow arg="router-id" typ="alt { ip: ipAddr
, id: enum
 }">OSPF Router ID。可以显式设置为 IP 地址，或设置为 router-id 实例的名称。该值无法取消设置。值 `main` 使用 `/routing/id` 中 `main` 条目的动态 ID，该 ID 是路由器的某个地址。为保证 ID 稳定，请设置显式地址（例如环回地址）。每个路由器都需要唯一的 ID：ID 重复时，邻接关系会停留在 `ExStart` 状态（请参阅 [OSPF 故障排查](/docs/user-guides/routing-and-networking-protocols/unicast/ospf/faq)）。</ArgTableRow>
<ArgTableRow arg="out-filter-select" typ="enum" unset="1">用于输出选择的 `routing filter select` 链名称。输出仅处理**外部**路由。</ArgTableRow>
<ArgTableRow arg="out-filter-chain" typ="enum" unset="1">应用于作为外部 LSA 导出的路由的 [路由过滤器](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering#route-filtering) 链的名称。过滤器属性 `ospf-ext-type`（`type1` 或 `type2`）和 `ospf-ext-metric` 用于设置 LSA 类型和度量值，例如 `set ospf-ext-type type2` 和 `set ospf-ext-metric 50`，后接 `accept`。</ArgTableRow>
<ArgTableRow arg="originate-default" typ="enum (never | always | if-installed)" unset="1">
指定默认路由（`0.0.0.0/0`）的发布方式。
- `never` - 从不发布默认路由，即使被重分发的协议存在默认路由也是如此。
- `always` - 发布 `0.0.0.0/0`，即使路由器没有默认路由也是如此。除非 `out-filter-chain` 对其进行修改，否则该路由为外部 type-1 路由。
- `if-installed` - 仅在路由器存在活动默认路由时发布默认路由。当默认路由变为非活动状态时，该路由会被撤销。
如果未设置，被重分发协议的默认路由会像其其他路由一样发布。来自 `always` 或 `if-installed` 的默认路由也会经过 `out-filter-chain`，该链可以修改其属性或拒绝该路由。
</ArgTableRow>
<ArgTableRow arg="in-filter-chain" typ="enum" unset="1">用于入站前缀的[路由过滤器](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering#route-filtering)链的名称。</ArgTableRow>
<ArgTableRow arg="routing-table" typ="enum" unset="1"></ArgTableRow>
<ArgTableRow arg="mpls-te-address" typ="address (flags=64)" unset="1">路由器作为其 MPLS 流量工程路由器地址所通告的地址。该实例通过 `opaque-area` LSA，在使用 `mpls-te-area` 设置的区域中始发该地址。</ArgTableRow>
<ArgTableRow arg="mpls-te-area" typ="ipAddr" unset="1">用于 MPLS 流量工程的区域。TE Opaque LSA 在该区域中生成。最多只能有一个 OSPF 实例配置 `mpls-te-area`。</ArgTableRow>
<ArgTableRow arg="domain-id" typ="address (flags=R)" unset="1">MPLS 相关参数。标识该实例的 OSPF 域。该值作为 BGP 扩展团体属性附加到以 VPNv4 路由重分发到 BGP 的 OSPF 路由上，并在 BGP VPNv4 路由重分发回 OSPF 时用于确定为该路由生成 `inter-area` 还是 `AS-external` LSA。默认使用 Null domain-id，如 [RFC 4577](https://tools.ietf.org/html/rfc4577) 所述。</ArgTableRow>
<ArgTableRow arg="domain-tag" typ="num" unset="1">如果设置，则在路由重分发中使用（作为此路由器生成的所有外部 LSA 中的 route-tag），并在路由计算中使用（所有带有此 route tag 的外部 LSA 都将被忽略）。与较旧的 Cisco 系统互操作时需要。默认不设置。</ArgTableRow>
<ArgTableRow arg="use-dn" typ="bool" unset="1">强制使用或忽略 DN 位。在某些 CE-PE 场景中很有用，可将 `intra-area` 路由注入 VRF。如果未设置参数，则按照 RFC 使用 DN 位。</ArgTableRow>
<ArgTableRow arg="redistribute" typ="ubit (connected, static, rip, ospf, isis, bgp, vpn, dhcp, fantasy, modem, bgp-mpls-vpn, slaac)" unset="1">启用特定路由类型的重分发。除非 `out-filter-chain` 对其进行修改，否则重分发的路由将成为度量值为 1、类型为 1 的外部 LSA。</ArgTableRow>
</ArgTable>
