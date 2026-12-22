---
title: "add-scep"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/certificate/add-scep
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## certificate/add-scep
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string"></ArgTableRow>
<ArgTableRow arg="ca-identity" typ="string"></ArgTableRow>
<ArgTableRow arg="template" typ="enum"></ArgTableRow>
<ArgTableRow arg="scep-url" typ="string"></ArgTableRow>
<ArgTableRow arg="challenge-password" typ="string"></ArgTableRow>
<ArgTableRow arg="on-smart-card" typ="bool">如果硬件支持，则将私钥存储在智能卡上</ArgTableRow>
<ArgTableRow arg="refresh" typ="bool">检查证书有效期，如果已过期则刷新</ArgTableRow>
</ArgTable>
