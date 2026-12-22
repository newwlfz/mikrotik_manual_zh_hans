---
sidebar_key: "cli-reference/routing/igmp-proxy/interface"
sidebar_position: 1
title: "interface"
source: https://manual.mikrotik.com/docs/cli-reference/routing/igmp-proxy/interface
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/igmp-proxy/interface
**类型：** 目录

在路由器上配置哪些接口将作为 IGMP Proxy 接口参与。如果某个接口未配置为 IGMP Proxy 接口，则在该接口上收到的所有 IGMP 流量都将被忽略。上游接口发送 IGMPv3 成员报告（当上游存在 IGMPv2 查询器时，发送 IGMPv2 报告）。下游接口是 IGMP 查询器，并发送 IGMPv2 查询。请参阅 [IGMP Proxy](../../../user-guides/routing-and-networking-protocols/multicast.md) 页面。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum { all:0 }">接口的名称。</ArgTableRow>
<ArgTableRow arg="upstream" typ="bool">如果接口位于组播树根的方向，则称为“upstream”。IGMP 转发路由器必须恰好配置一个上游接口：配置第二个接口会被拒绝，并返回 `only one upstream interface allowed`。上游接口会为下游接口上的接收者所加入的组发送 IGMP 成员报告。默认值：no（下游）。</ArgTableRow>
<ArgTableRow arg="threshold" typ="num">最小 TTL。接收到的 TTL 值低于该值的数据包会被忽略。默认值：1。</ArgTableRow>
<ArgTableRow arg="alternative-subnets" typ="multi { numbers: super { as: ipAddr
, [netmask] /num
 }
 }">默认情况下，只接受来自直连子网中源的组播数据。该参数用于添加有效数据源的子网。仅对上游接口生效。当组播数据的源位于其他 IP 网络时使用。如果不使用该参数，此类源的转发表项将没有上游接口和下游接口。</ArgTableRow>
<ArgTableRow arg="robustness" typ="num">该接口的健壮性值。覆盖 `/routing/igmp-proxy` 菜单中的全局健壮性设置。</ArgTableRow>
<ArgTableRow arg="query-interval" typ="time">通过该接口发送 IGMP Query 消息的频率。覆盖 `/routing/igmp-proxy` 菜单中的全局 query-interval 设置。</ArgTableRow>
<ArgTableRow arg="query-response-interval" typ="time">在该接口上等待 IGMP Query 消息响应的时长。覆盖 `/routing/igmp-proxy` 菜单中的全局 query-response-interval 设置。</ArgTableRow>
<ArgTableRow arg="last-member-query-interval" typ="time">该接口上组特定查询的超时时间。覆盖 `/routing/igmp-proxy` 菜单中的全局 last-member-query-interval 设置。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="state.querier" typ="bool">该接口当前是否为选出的 IGMP 查询器。</ArgTableRow>
<ArgTableRow arg="state.source-ip-address" typ="ipAddr">该接口用于发送 IGMP 报文的源 IP 地址。</ArgTableRow>
<ArgTableRow arg="state.rx-bytes" typ="num">该接口接收的多播流量总量，单位为字节。</ArgTableRow>
<ArgTableRow arg="state.rx-packets" typ="num">该接口接收的多播流量总量，单位为数据包。</ArgTableRow>
<ArgTableRow arg="state.tx-bytes" typ="num">接口上发送的多播流量总量，单位为字节。</ArgTableRow>
<ArgTableRow arg="state.tx-packets" typ="num">接口上发送的多播流量总量，单位为数据包。</ArgTableRow>
<ArgTableRow arg="state.robustness" typ="num">接口上当前使用的有效健壮性值。当该接口不是选出的查询器时，它采用选出的查询器在其 IGMP 查询中通告的健壮性值。</ArgTableRow>
<ArgTableRow arg="state.query-interval" typ="time">接口上当前使用的有效查询间隔。当该接口不是选出的查询器时，它采用选出的查询器在其 IGMP 查询中通告的查询间隔。</ArgTableRow>
</ArgTable>
