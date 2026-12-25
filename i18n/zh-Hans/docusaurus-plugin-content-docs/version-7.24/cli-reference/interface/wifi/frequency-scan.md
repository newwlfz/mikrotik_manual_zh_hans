---
title: "frequency-scan"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/interface/wifi/frequency-scan
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## interface/wifi/frequency-scan
**类型：** 命令

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="R" typ="radar">radar</ArgTableRow>
<ArgTableRow arg="P" typ="primary">primary</ArgTableRow>
<ArgTableRow arg="S" typ="secondary">secondary</ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="rounds" typ="num"></ArgTableRow>
<ArgTableRow arg="save-file" typ="string"></ArgTableRow>
<ArgTableRow arg="frequency" typ="object" unset="1"></ArgTableRow>
</ArgTable>

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="channel" typ="string"></ArgTableRow>
<ArgTableRow arg="networks" typ="num"></ArgTableRow>
<ArgTableRow arg="load" typ="num"></ArgTableRow>
<ArgTableRow arg="nf" typ="num"></ArgTableRow>
<ArgTableRow arg="max-signal" typ="num"></ArgTableRow>
<ArgTableRow arg="min-signal" typ="num"></ArgTableRow>
<ArgTableRow arg="srp-networks" typ="num"></ArgTableRow>
<ArgTableRow arg="srp-load" typ="num"></ArgTableRow>
</ArgTable>
