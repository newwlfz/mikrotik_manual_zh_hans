---
sidebar_key: "cli-reference/iot/lora/netid"
sidebar_position: 3
title: "netid"
source: https://manual.mikrotik.com/docs/cli-reference/iot/lora/netid
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-18T05:47:31.261Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## iot/lora/netid 
**软件包：** iot
**类型：** 目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1"></ArgTableRow>
<ArgTableRow arg="logging" typ="bool"></ArgTableRow>
<ArgTableRow arg="type" typ="enum (whitelist | blacklist) { whitelist:1, blacklist:2 }"></ArgTableRow>
<ArgTableRow arg="netids" typ="object { range: composite { min: string
, max: string
 }
 }"></ArgTableRow>
</ArgTable>
