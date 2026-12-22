---
sidebar_key: "cli-reference/interface/ethernet/switch/policer-qos-map"
sidebar_position: 13
title: "policer-qos-map"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/policer-qos-map
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/ethernet/switch/policer-qos-map 
**系统能力：** musicswitch
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="dscp-for-yellow" typ="num">Policer 黄色数据包的 DSCP 重映射值。</ArgTableRow>
<ArgTableRow arg="pcp-for-yellow" typ="num">Policer 黄色数据包的 PCP 重映射值。</ArgTableRow>
<ArgTableRow arg="dei-for-yellow" typ="num">Policer 黄色数据包的 DEI 重映射值。</ArgTableRow>
<ArgTableRow arg="dscp-for-red" typ="num">Policer 红色数据包的 DSCP 重映射值。</ArgTableRow>
<ArgTableRow arg="pcp-for-red" typ="num">Policer 对红色数据包的 PCP 重映射值。</ArgTableRow>
<ArgTableRow arg="dei-for-red" typ="num">Policer 对红色数据包的 DEI 重映射值。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="priority" typ="num"></ArgTableRow>
</ArgTable>
