---
sidebar_key: "cli-reference/iot/lora/joineui"
sidebar_position: 2
title: "joineui"
source: https://manual.mikrotik.com/docs/cli-reference/iot/lora/joineui
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-18T05:47:31.261Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## iot/lora/joineui
**包：** iot
**类型：** 目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1"></ArgTableRow>
<ArgTableRow arg="logging" typ="bool"></ArgTableRow>
<ArgTableRow arg="type" typ="enum (whitelist | blacklist) { whitelist:1, blacklist:2 }"></ArgTableRow>
<ArgTableRow arg="joineuis" typ="object { range: composite { min: string
, max: string
 }
 }"></ArgTableRow>
</ArgTable>
