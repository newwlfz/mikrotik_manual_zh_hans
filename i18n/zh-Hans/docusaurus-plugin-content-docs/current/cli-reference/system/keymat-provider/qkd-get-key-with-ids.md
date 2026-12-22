---
sidebar_key: "cli-reference/system/keymat-provider/qkd-get-key-with-ids"
sidebar_position: 1
title: "qkd-get-key-with-ids"
source: https://manual.mikrotik.com/docs/cli-reference/system/keymat-provider/qkd-get-key-with-ids
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## system/keymat-provider/qkd-get-key-with-ids
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="key-ids" typ="multi { array-id, key-id: string
 }"></ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="keys" typ="object { qkd-key: super { key-id: string
, [key] : string
 }
 }"></ArgTableRow>
</ArgTable>
