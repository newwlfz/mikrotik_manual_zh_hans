---
sidebar_key: "cli-reference/system/keymat-provider/qkd-get-key"
sidebar_position: 2
title: "qkd-get-key"
source: https://manual.mikrotik.com/docs/cli-reference/system/keymat-provider/qkd-get-key
captured_at: '2026-12-23T17:12:36.472Z'
---

-----------

## system/keymat-provider/qkd-get-key
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="additional-sae-ids" typ="multi { array-id, sae-id: string
 }">同时生成密钥的附加 SAE</ArgTableRow>
<ArgTableRow arg="number" typ="num">要生成的密钥数量</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="keys" typ="object { qkd-key: super { key-id: string
, [key] : string
 }
 }"></ArgTableRow>
</ArgTable>
