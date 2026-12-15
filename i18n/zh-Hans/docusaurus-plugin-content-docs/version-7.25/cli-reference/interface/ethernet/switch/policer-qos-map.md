---
title: "policer-qos-map"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/interface/ethernet/switch/policer-qos-map
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T01:01:40.064Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "tm"
---

-----------

## interface/ethernet/switch/policer-qos-map 
**系统能力：** musicswitch
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="dscp-for-yellow" typ="num">Policer DSCP remapping value for yellow packets.</ArgTableRow>
<ArgTableRow arg="pcp-for-yellow" typ="num">Policer PCP remapping value for yellow packets.</ArgTableRow>
<ArgTableRow arg="dei-for-yellow" typ="num">Policer DEI remapping value for yellow packets.</ArgTableRow>
<ArgTableRow arg="dscp-for-red" typ="num">Policer DSCP remapping value for red packets.</ArgTableRow>
<ArgTableRow arg="pcp-for-red" typ="num">Policer PCP remapping value for red packets.</ArgTableRow>
<ArgTableRow arg="dei-for-red" typ="num">Policer DEI remapping value for red packets.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="priority" typ="num"></ArgTableRow>
</ArgTable>
