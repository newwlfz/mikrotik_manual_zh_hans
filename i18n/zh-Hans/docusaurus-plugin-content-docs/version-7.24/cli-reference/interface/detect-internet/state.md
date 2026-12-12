---
title: "state"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/interface/detect-internet/state
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-12T17:10:00.931Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## interface/detect-internet/state {#interfacedetect-internetstate}
**类型：** 目录

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="iface_enum"></ArgTableRow>
<ArgTableRow arg="state" typ="enum (no-link | unknown | lan | wan | internet | slave) { no-link:0, unknown:1, lan:2, wan:3, internet:4, slave:5 }"></ArgTableRow>
<ArgTableRow arg="state-change-time" typ="date"></ArgTableRow>
<ArgTableRow arg="cloud-rtt" typ="time"></ArgTableRow>
</ArgTable>
