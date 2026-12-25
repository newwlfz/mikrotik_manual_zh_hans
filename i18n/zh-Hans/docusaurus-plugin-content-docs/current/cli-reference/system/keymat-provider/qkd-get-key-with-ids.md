---
sidebar_key: "cli-reference/system/keymat-provider/qkd-get-key-with-ids"
sidebar_position: 1
title: "qkd-get-key-with-ids"
source: https://manual.mikrotik.com/docs/cli-reference/system/keymat-provider/qkd-get-key-with-ids
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## system/keymat-provider/qkd-get-key-with-ids
**类型：** 命令

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="key-ids" typ="multi { array-id, key-id: string
 }"></ArgTableRow>
</ArgTable>

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="keys" typ="object { qkd-key: super { key-id: string
, [key] : string
 }
 }"></ArgTableRow>
</ArgTable>
