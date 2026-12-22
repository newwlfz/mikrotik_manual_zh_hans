---
sidebar_key: "cli-reference/routing/pimsm/interface"
sidebar_position: 5
title: "interface"
source: https://manual.mikrotik.com/docs/cli-reference/routing/pimsm/interface
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## routing/pimsm/interface
**条件：** !smips
**类型：** 目录

接口菜单显示当前参与 PIM 的所有接口及其状态。该菜单包含由已定义的接口模板创建的动态和只读条目。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
<ArgTableRow arg="P" typ="pim-enabled">该接口已启用 PIM。</ArgTableRow>
<ArgTableRow arg="G" typ="gmp-enabled">该接口已配置用于 GMP（IGMP/MLD）运行。</ArgTableRow>
<ArgTableRow arg="R" typ="designated-router">路由器是该接口所在网络中的指定路由器（DR）。</ArgTableRow>
<ArgTableRow arg="J" typ="join-tracking">该接口已启用加入跟踪。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum">该接口所属的 PIM 实例。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum">接口的名称。</ArgTableRow>
<ArgTableRow arg="address" typ="address (flags=46)">PIM 在此接口上使用的 IP 地址。</ArgTableRow>
<ArgTableRow arg="pim.priority" typ="num">本路由器在接口所在网络中的 DR 优先级。DR 优先级最高的路由器将被选举为指定路由器。</ArgTableRow>
<ArgTableRow arg="pim.propagation-delay" typ="time">该接口所在网络上 DR 使用的传播延迟，在 PIM hello 消息中通告。</ArgTableRow>
<ArgTableRow arg="pim.override-interval" typ="time">该接口所在网络上 DR 使用的覆盖间隔，在 PIM hello 消息中通告。</ArgTableRow>
<ArgTableRow arg="gmp.robustness" typ="num">该接口上 IGMP/MLD 查询器配置的健壮性值。</ArgTableRow>
<ArgTableRow arg="gmp.query-interval" typ="time">该接口上配置的 IGMP/MLD 通用查询发送间隔。</ArgTableRow>
<ArgTableRow arg="gmp.query-response-interval" typ="time">此接口上 IGMP/MLD 通用查询中通告的配置最大响应时间。</ArgTableRow>
<ArgTableRow arg="gmp.last-member-query-interval" typ="time">此接口上 IGMP/MLD 组特定查询中通告的配置响应时间。</ArgTableRow>
<ArgTableRow arg="gmp.querier" typ="bool">此路由器当前是否为此接口上选出的 IGMP/MLD 查询器。</ArgTableRow>
<ArgTableRow arg="gmp.state.robustness" typ="num">此接口上实际使用的有效健壮性值。当路由器不是选出的查询器时，会采用选出的查询器在其查询中通告的健壮性值。</ArgTableRow>
<ArgTableRow arg="gmp.state.query-interval" typ="time">该接口上生效的查询间隔。当路由器不是当选查询器时，将采用当选查询器在其查询中通告的查询间隔。</ArgTableRow>
</ArgTable>
