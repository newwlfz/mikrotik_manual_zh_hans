---
title: "license"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/system/license
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## system/license
**类型：** 设置目录

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="software-id" typ="string" syscap="nochr"></ArgTableRow>
<ArgTableRow arg="old-software-id" typ="string" syscap="nochr"></ArgTableRow>
<ArgTableRow arg="nlevel" typ="num" syscap="nochr"></ArgTableRow>
<ArgTableRow arg="features" typ="ubit (AP, synchronous, radiolan, wireless, extra-channels, , , )" syscap="nochr"></ArgTableRow>
<ArgTableRow arg="expires-in" typ="time" syscap="nochr"></ArgTableRow>
<ArgTableRow arg="system-id" typ="string" syscap="chr"></ArgTableRow>
<ArgTableRow arg="level" typ="enum (free | p1 | p10 | p-unlimited) { free:0, p1:1, p10:2, p-unlimited:3 }" syscap="chr"></ArgTableRow>
<ArgTableRow arg="limited-upgrades" typ="bool" syscap="chr"></ArgTableRow>
<ArgTableRow arg="next-renewal-at" typ="date" syscap="chr"></ArgTableRow>
<ArgTableRow arg="deadline-at" typ="date" syscap="chr"></ArgTableRow>
</ArgTable>
