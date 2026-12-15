---
title: "generate-key"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/ip/ipsec/key/rsa/generate-key
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T14:30:49.030Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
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
