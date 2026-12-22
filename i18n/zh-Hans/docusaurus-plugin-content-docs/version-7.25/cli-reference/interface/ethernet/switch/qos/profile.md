---
title: "profile"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/interface/ethernet/switch/qos/profile
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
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
<ArgTableRow arg="traffic-class" typ="num">流量类别决定数据包优先级和出方向队列。队列编号通常与流量类别相同（tc0 的数据包进入 queue0，tc1 进入 queue1，……，tc7 进入 queue7）。TC0 始终选择最低优先级。</ArgTableRow>
<ArgTableRow arg="automap" typ="bool">自动将 PCP 或 DSCP 值匹配的数据包映射到此 QoS 配置文件。仅适用于**受信任**端口。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="hw-id" typ="num"></ArgTableRow>
</ArgTable>
