---
title: "status"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/system/ptp/status
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T03:20:26.367Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## system/ptp/status 
**条件：** !smips
**系统能力：** ptp
**类型：** 目录

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum"></ArgTableRow>
<ArgTableRow arg="state" typ="string"></ArgTableRow>
<ArgTableRow arg="delay" typ="num"></ArgTableRow>
<ArgTableRow arg="port-nr" typ="num"></ArgTableRow>
<ArgTableRow arg="as-capable" typ="bool"></ArgTableRow>
<ArgTableRow arg="neigh-freq-drift" typ="num"></ArgTableRow>
</ArgTable>
