---
sidebar_key: "cli-reference/routing/bgp/instance"
sidebar_position: 4
title: "instance"
source: https://manual.mikrotik.com/docs/cli-reference/routing/bgp/instance
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/bgp/instance 
**条件：** !smips
**类型：** 目录

BGP 实例。实例是一个 BGP 发言人，拥有自己的 AS 号和路由器 ID。连接属于某个实例，最佳路径选择仅比较同一实例内的路由。请参阅[了解 BGP](../../../user-guides/routing-and-networking-protocols/unicast/bgp/understanding-bgp.md)和[对等会话](../../../user-guides/routing-and-networking-protocols/unicast/bgp/peering-sessions.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">实例的名称。连接通过其 `instance` 参数引用该实例。</ArgTableRow>
<ArgTableRow arg="routing-table" typ="enum" unset="1">路由表的名称，用于安装路由。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum" unset="1">VRF 中 BGP 连接运行所在的名称。默认始终使用“main”路由表。</ArgTableRow>
<ArgTableRow arg="router-id" typ="alt { ip: ipAddr
, name: enum
 }" unset="1">要使用的 BGP Router ID。可通过指定引用名称使用 `/routing/router-id` 配置中的 ID，或直接指定 IP 来设置 ID。相同的 router-id 也用于将 peer 归组到同一实例中。</ArgTableRow>
<ArgTableRow arg="as" typ="super { as: as
, [sub-as] [ /as]
 }" unset="1">32 位 BGP 自治系统号。以 AS-Plain 或 AS-Dot 格式输入该值。使用以下格式配置 BGP 联邦：_`confederation_as/as`_。例如，如果您的 AS 为 34 且联邦 AS 为 43，请设置 `as=43/34`。</ArgTableRow>
<ArgTableRow arg="cluster-id" typ="ipAddr" unset="1">对于路由反射器实例，指定路由反射器集群的集群 ID。该属性用于标识来自集群中其他路由反射器的路由更新，以避免路由信息环路。通常每个集群只有一个路由反射器。此时不要配置 `cluster-id`：将改用 BGP 路由器 ID（反射器会将其添加到反射路由的 CLUSTER_LIST 中）。</ArgTableRow>
<ArgTableRow arg="ignore-as-path-len" typ="bool" unset="1">跳过[最佳路径选择](../../../user-guides/routing-and-networking-protocols/unicast/bgp/understanding-bgp.md#best-path-selection)中的 AS 路径长度步骤：AS_PATH 较长的路径不会因此被降低优先级。默认值：否。</ArgTableRow>
<ArgTableRow arg="multipath" typ="num" unset="1">安装指定数量的 ECMP 路由，这些路由由 add-path 接收或由[最佳路径选择](../../../user-guides/routing-and-networking-protocols/unicast/bgp/understanding-bgp.md#best-path-selection)选出。</ArgTableRow>
<ArgTableRow arg="always-compare-med" typ="bool" unset="1">在最佳路径选择中比较所有路径的 MED。未设置时，仅在来自同一邻居 AS 的路径之间比较 MED。默认：否。</ArgTableRow>
</ArgTable>
