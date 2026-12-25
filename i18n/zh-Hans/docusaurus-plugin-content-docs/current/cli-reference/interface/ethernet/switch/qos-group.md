---
sidebar_key: "cli-reference/interface/ethernet/switch/qos-group"
sidebar_position: 19
title: "qos-group"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/qos-group
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## interface/ethernet/switch/qos-group
**系统能力：** musicswitch
**类型：** 目录

全局 QoS 组表用于基于 VLAN、基于协议和基于 MAC 的 QoS 组分配配置。

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="name" typ="string">QoS 组的名称。</ArgTableRow>
<ArgTableRow arg="pcp" typ="num">QoS 组的新 PCP 值。</ArgTableRow>
<ArgTableRow arg="dei" typ="num">QoS 组的新 DEI 值。</ArgTableRow>
<ArgTableRow arg="dscp" typ="num">QoS 组的新 DSCP 值。</ArgTableRow>
<ArgTableRow arg="priority" typ="num">内部优先级仅在本地有意义，用于将流量分类到端口上的不同出口队列（1 为最高，15 为最低）。</ArgTableRow>
<ArgTableRow arg="drop-precedence" typ="enum (green | yellow | red | drop)">丢弃优先级是一种内部 QoS 属性，用于决定数据包的入队或丢弃。</ArgTableRow>
</ArgTable>
