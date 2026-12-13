---
title: "monitor"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/system/resource/monitor
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T03:20:26.367Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## system/resource/monitor 
**类型：** 命令

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="cpu-used" typ="num"></ArgTableRow>
<ArgTableRow arg="cpu-used-per-core" typ="multi { cpu-used: num
 }" syscap="smp"></ArgTableRow>
<ArgTableRow arg="free-memory" typ="num"></ArgTableRow>
</ArgTable>
