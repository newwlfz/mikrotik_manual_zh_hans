---
title: "dscp-to-dscp"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/interface/ethernet/switch/dscp-to-dscp
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/ethernet/switch/dscp-to-dscp 
**系统能力：** musicswitch
**类型：** 目录

全局 DSCP 到 DSCP 映射表用于将数据包的原始 DSCP 映射为表中配置的新 DSCP 值。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="new-dscp" typ="num">DSCP 到 DSCP 映射条目的新 DSCP 值。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="original-dscp" typ="num"></ArgTableRow>
<ArgTableRow arg="hex" typ="num"></ArgTableRow>
</ArgTable>
