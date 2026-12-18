---
sidebar_key: "cli-reference/openflow/flow"
sidebar_position: 1
title: "flow"
source: https://manual.mikrotik.com/docs/cli-reference/openflow/flow
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T14:47:24.858Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## openflow/flow
**软件包：** openflow
**类型：** 目录

该菜单列出负责在 OpenFlow 端口之间转发数据包的已安装流。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="I" typ="inactive">The entry is inactive.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="switch" typ="enum">Controller name that installed the rule.</ArgTableRow>
<ArgTableRow arg="version" typ="num">OpenFlow protocol version of the switch that installed the flow.</ArgTableRow>
<ArgTableRow arg="match" typ="string">Match fields the flow entry matches against.</ArgTableRow>
<ArgTableRow arg="actions" typ="string">Actions applied to packets that match the flow entry.</ArgTableRow>
<ArgTableRow arg="info" typ="string">Additional flow entry information, such as priority, timeouts, and cookie.</ArgTableRow>
<ArgTableRow arg="table-id" typ="num">ID of the table where the rule is located.</ArgTableRow>
<ArgTableRow arg="bytes" typ="num">Number of bytes matched by the rule.</ArgTableRow>
<ArgTableRow arg="packets" typ="num">Number of packets matched by the rule.</ArgTableRow>
<ArgTableRow arg="duration" typ="time">Time since the flow entry was installed.</ArgTableRow>
</ArgTable>
