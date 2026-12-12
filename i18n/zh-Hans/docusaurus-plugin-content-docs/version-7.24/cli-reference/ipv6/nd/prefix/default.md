---
title: "default"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/ipv6/nd/prefix/default
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-12T23:00:21.465Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## ipv6/nd/prefix/default
**类型：** 设置目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="autonomous" typ="bool"></ArgTableRow>
<ArgTableRow arg="dhcp6-pd-preferred" typ="bool"></ArgTableRow>
<ArgTableRow arg="valid-lifetime" typ="alt { special: enum (infinity) { infinity:0xffffffff }
, value: time
 }"></ArgTableRow>
<ArgTableRow arg="preferred-lifetime" typ="alt { special: enum (infinity) { infinity:0xffffffff }
, value: time
 }"></ArgTableRow>
</ArgTable>
