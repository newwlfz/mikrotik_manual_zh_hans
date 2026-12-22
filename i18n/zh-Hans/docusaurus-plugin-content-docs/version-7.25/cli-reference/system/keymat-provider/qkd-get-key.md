---
title: "qkd-get-key"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/system/keymat-provider/qkd-get-key
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/keymat-provider/qkd-get-key
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="additional-sae-ids" typ="multi { array-id, sae-id: string
 }">也将获取所生成密钥的其他 SAE</ArgTableRow>
<ArgTableRow arg="number" typ="num">要生成的密钥数量</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="keys" typ="object { qkd-key: super { key-id: string
, [key] : string
 }
 }"></ArgTableRow>
</ArgTable>
