---
sidebar_key: "cli-reference/system/keymat-provider/qkd-get-key"
sidebar_position: 2
title: "qkd-get-key"
source: https://manual.mikrotik.com/docs/cli-reference/system/keymat-provider/qkd-get-key
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T20:21:19.170Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## system/keymat-provider/qkd-get-key
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="additional-sae-ids" typ="multi { array-id, sae-id: string
 }">additional SAEs which will also get the generated key</ArgTableRow>
<ArgTableRow arg="number" typ="num">number of keys to generate</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="keys" typ="object { qkd-key: super { key-id: string
, [key] : string
 }
 }"></ArgTableRow>
</ArgTable>
