---
sidebar_key: "cli-reference/interface/ethernet/switch/dscp-to-dscp"
sidebar_position: 3
title: "dscp-to-dscp"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/dscp-to-dscp
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T22:38:40.418Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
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
<ArgTableRow arg="new-dscp" typ="num">The new value of DSCP for the DSCP to DSCP mapping entry.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="original-dscp" typ="num"></ArgTableRow>
<ArgTableRow arg="hex" typ="num"></ArgTableRow>
</ArgTable>
