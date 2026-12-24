---
title: "rsa"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/ip/ipsec/key/rsa
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/ipsec/key/rsa 
**类型：** 目录

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="P" typ="private-key">该项是否包含私钥。</ArgTableRow>
<ArgTableRow arg="R" typ="rsa">该项是否使用 RSA 密钥。</ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="name" typ="string">密钥名称。</ArgTableRow>
</ArgTable>

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="key-size" typ="num">RSA 密钥大小，单位为位。</ArgTableRow>
</ArgTable>
