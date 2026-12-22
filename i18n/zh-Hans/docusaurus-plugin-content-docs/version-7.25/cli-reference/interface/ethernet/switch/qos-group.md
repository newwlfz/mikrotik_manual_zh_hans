---
title: "qos-group"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/interface/ethernet/switch/qos-group
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/ethernet/switch/qos-group
**系统能力：** musicswitch
**类型：** 目录

全局 QoS 组表用于基于 VLAN、基于协议和基于 MAC 的 QoS 组分配配置。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">QoS 组的名称。</ArgTableRow>
<ArgTableRow arg="pcp" typ="num">QoS 组的新 PCP 值。</ArgTableRow>
<ArgTableRow arg="dei" typ="num">QoS 组的新 DEI 值。</ArgTableRow>
<ArgTableRow arg="dscp" typ="num">QoS 组的新 DSCP 值。</ArgTableRow>
<ArgTableRow arg="priority" typ="num">内部优先级用于在本端口上对不同出口队列的流量进行分类，具有本地意义（1 为最高，15 为最低）。</ArgTableRow>
<ArgTableRow arg="drop-precedence" typ="enum (green | yellow | red | drop)">丢弃优先级是用于数据包入队或丢弃的内部 QoS 属性。</ArgTableRow>
</ArgTable>
