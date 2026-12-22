---
sidebar_key: "cli-reference/interface/ethernet/switch/dscp-qos-map"
sidebar_position: 2
title: "dscp-qos-map"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/dscp-qos-map
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## interface/ethernet/switch/dscp-qos-map
**系统能力：** musicswitch
**类型：** 目录

全局 DSCP 到 QOS 映射表用于将数据包的 DSCP 映射到表中配置的新 QoS 属性。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="drop-precedence" typ="enum (green | yellow | red | drop)">DSCP to QoS mapping 条目的 Drop precedence 新值。</ArgTableRow>
<ArgTableRow arg="dei" typ="num">DSCP to QoS mapping 条目的 DEI 新值。</ArgTableRow>
<ArgTableRow arg="pcp" typ="num">DSCP to QoS mapping 条目的 PCP 新值。</ArgTableRow>
<ArgTableRow arg="priority" typ="num">DSCP to QoS mapping 条目的 internal priority 新值。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="dscp" typ="num"></ArgTableRow>
<ArgTableRow arg="hex" typ="num"></ArgTableRow>
</ArgTable>
