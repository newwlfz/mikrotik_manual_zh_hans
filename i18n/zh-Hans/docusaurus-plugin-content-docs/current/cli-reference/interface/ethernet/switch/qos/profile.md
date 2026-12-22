---
sidebar_key: "cli-reference/interface/ethernet/switch/qos/profile"
sidebar_position: 5
title: "profile"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/qos/profile
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/ethernet/switch/qos/profile 
**系统能力：** rbswitch 和 crs_prestera
**类型：** Directory

QoS 配置文件决定转发/路由数据包的优先级字段值（PCP、DSCP）。拥塞避免/解除基于 QoS 配置文件。每个数据包根据入方向交换机端口的 QoS 设置（参见 `/in/eth/sw/port`）被分配一个 QoS 配置文件。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default"></ArgTableRow>
<ArgTableRow arg="D" typ="dynamic"></ArgTableRow>
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
<ArgTableRow arg="I" typ="inactive"></ArgTableRow>
<ArgTableRow arg="H" typ="hw-offloaded"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">QoS 配置文件的用户自定义名称。</ArgTableRow>
<ArgTableRow arg="pcp" typ="num">VLAN 优先级值（IEEE 802.1q PCP - Priority Code Point）。仅当分配给该 QoS 配置文件的出方向数据包带有 VLAN 标签（具有 802.1q 报头）时才使用。该值可通过 QoS Egress Map 进一步修改。</ArgTableRow>
<ArgTableRow arg="dscp" typ="num">分配给该 QoS 配置文件的出方向数据包的 IPv4/IPv6 DSCP 字段值。</ArgTableRow>
<ArgTableRow arg="traffic-class" typ="num">流量类别决定数据包优先级和出方向队列。在交换机端口上，队列编号通常与流量类别相同（tc0 的数据包进入 queue0，tc1 进入 queue1，……tc7 进入 queue7）。发往交换机 CPU 的流量使用单独的队列映射。在同时设置了 `redirect-to-cpu=yes` 或 `copy-to-cpu=yes` 的交换机规则上使用 `cpu-high-priority=yes`，使该流量经由 CPU 高优先级队列发送。请参阅 [To CPU QoS](../../../../../bridging-and-switching/quality-of-service.md#to-cpu-qos)。</ArgTableRow>
<ArgTableRow arg="automap" typ="bool">在 **trusted** 端口上，将具有该配置文件 PCP 和 DSCP 值的数据包自动映射到此 QoS 配置文件。RouterOS 会为这些值向 [map/ip](./map/ip.md) 和 [map/vlan](./map/vlan.md) 添加动态条目（`D` 标志）；相同值的静态映射条目会替换动态条目。默认值：yes。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="hw-id" typ="num"></ArgTableRow>
</ArgTable>
