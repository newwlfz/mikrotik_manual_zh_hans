---
title: "policer-qos-map"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/interface/ethernet/switch/policer-qos-map
captured_at: '2026-12-12T06:33:11.813Z'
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
<ArgTableRow arg="dscp-for-yellow" typ="num">用于黄色数据包的 Policer DSCP 重映射值。</ArgTableRow>
<ArgTableRow arg="pcp-for-yellow" typ="num">用于黄色数据包的 Policer PCP 重映射值。</ArgTableRow>
<ArgTableRow arg="dei-for-yellow" typ="num">用于黄色数据包的 Policer DEI 重映射值。</ArgTableRow>
<ArgTableRow arg="dscp-for-red" typ="num">用于红色数据包的 Policer DSCP 重映射值。</ArgTableRow>
<ArgTableRow arg="pcp-for-red" typ="num">用于红色数据包的 Policer PCP 重映射值。</ArgTableRow>
<ArgTableRow arg="dei-for-red" typ="num">用于红色数据包的 Policer DEI 重映射值。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="priority" typ="num"></ArgTableRow>
</ArgTable>
