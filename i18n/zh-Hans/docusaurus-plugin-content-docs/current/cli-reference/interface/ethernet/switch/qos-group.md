---
sidebar_key: "cli-reference/interface/ethernet/switch/qos-group"
sidebar_position: 19
title: "qos-group"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/qos-group
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T23:07:38.462Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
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
<ArgTableRow arg="name" typ="string">Name of the QoS group.</ArgTableRow>
<ArgTableRow arg="pcp" typ="num">The new value of PCP for the QoS group.</ArgTableRow>
<ArgTableRow arg="dei" typ="num">The new value of DEI for the QoS group.</ArgTableRow>
<ArgTableRow arg="dscp" typ="num">The new value of DSCP for the QoS group.</ArgTableRow>
<ArgTableRow arg="priority" typ="num">Internal priority is of local significance for classifying traffic to different egress queues on a port (1 is highest, 15 is lowest).</ArgTableRow>
<ArgTableRow arg="drop-precedence" typ="enum (green | yellow | red | drop)">Drop precedence is an internal QoS attribute used for packet enqueuing or dropping.</ArgTableRow>
</ArgTable>
