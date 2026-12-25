---
title: "monitor-traffic"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/disk/monitor-traffic
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## disk/monitor-traffic 
**条件：** !smips
**类型：** 命令

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="io-ops" typ="num"></ArgTableRow>
<ArgTableRow arg="io-errors" typ="num"></ArgTableRow>
<ArgTableRow arg="slot" typ="string"></ArgTableRow>
<ArgTableRow arg="read-ops" typ="num"></ArgTableRow>
<ArgTableRow arg="read-ops-per-second" typ="num"></ArgTableRow>
<ArgTableRow arg="read-bytes" typ="num"></ArgTableRow>
<ArgTableRow arg="read-rate" typ="num"></ArgTableRow>
<ArgTableRow arg="read-merges" typ="num"></ArgTableRow>
<ArgTableRow arg="read-time" typ="time"></ArgTableRow>
<ArgTableRow arg="write-ops" typ="num"></ArgTableRow>
<ArgTableRow arg="write-ops-per-second" typ="num"></ArgTableRow>
<ArgTableRow arg="write-bytes" typ="num"></ArgTableRow>
<ArgTableRow arg="write-rate" typ="num"></ArgTableRow>
<ArgTableRow arg="write-merges" typ="num"></ArgTableRow>
<ArgTableRow arg="write-time" typ="time"></ArgTableRow>
<ArgTableRow arg="in-flight-ops" typ="num"></ArgTableRow>
<ArgTableRow arg="active-time" typ="time"></ArgTableRow>
<ArgTableRow arg="wait-time" typ="time"></ArgTableRow>
<ArgTableRow arg="discard-ops" typ="num"></ArgTableRow>
<ArgTableRow arg="discard-bytes" typ="num"></ArgTableRow>
<ArgTableRow arg="discard-merges" typ="num"></ArgTableRow>
<ArgTableRow arg="discard-time" typ="time"></ArgTableRow>
<ArgTableRow arg="flush-ops" typ="num"></ArgTableRow>
<ArgTableRow arg="flush-time" typ="time"></ArgTableRow>
</ArgTable>
