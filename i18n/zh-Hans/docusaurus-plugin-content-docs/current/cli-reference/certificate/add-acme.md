---
sidebar_key: "cli-reference/certificate/add-acme"
sidebar_position: 2
title: "add-acme"
source: https://manual.mikrotik.com/docs/cli-reference/certificate/add-acme
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## certificate/add-acme
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">Name of the certificate.</ArgTableRow>
<ArgTableRow arg="domain-names" typ="string">comma separated list of domain names or a wildcard domain</ArgTableRow>
<ArgTableRow arg="directory-url" typ="string">Directory URL of the ACME authority. Default: Let's Encrypt.</ArgTableRow>
<ArgTableRow arg="eab-kid" typ="string"></ArgTableRow>
<ArgTableRow arg="eab-key-b64" typ="string"></ArgTableRow>
</ArgTable>
