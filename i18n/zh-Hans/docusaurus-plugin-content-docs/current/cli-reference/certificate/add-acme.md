---
sidebar_key: "cli-reference/certificate/add-acme"
sidebar_position: 2
title: "add-acme"
source: https://manual.mikrotik.com/docs/cli-reference/certificate/add-acme
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## certificate/add-acme
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">证书的名称。</ArgTableRow>
<ArgTableRow arg="domain-names" typ="string">以逗号分隔的域名列表或通配符域名</ArgTableRow>
<ArgTableRow arg="directory-url" typ="string">ACME 机构的目录 URL。默认：Let's Encrypt。</ArgTableRow>
<ArgTableRow arg="eab-kid" typ="string"></ArgTableRow>
<ArgTableRow arg="eab-key-b64" typ="string"></ArgTableRow>
</ArgTable>
