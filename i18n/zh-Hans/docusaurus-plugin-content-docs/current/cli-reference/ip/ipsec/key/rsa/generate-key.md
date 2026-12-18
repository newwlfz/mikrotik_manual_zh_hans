---
sidebar_key: "cli-reference/ip/ipsec/key/rsa/generate-key"
sidebar_position: 2
title: "generate-key"
source: https://manual.mikrotik.com/docs/cli-reference/ip/ipsec/key/rsa/generate-key
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T09:50:48.986Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/ipsec/key/rsa/generate-key
**类型：** 命令

生成私钥。需要两个参数：新生成密钥的名称和密钥大小 1024、2048 和 4096。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">Name for the generated key.</ArgTableRow>
<ArgTableRow arg="key-size" typ="alt { key-size: enum (2048 | 4096 | 8192) { 2048:2048, 4096:4096, 8192:8192 }
 }">RSA key size in bits.</ArgTableRow>
</ArgTable>
