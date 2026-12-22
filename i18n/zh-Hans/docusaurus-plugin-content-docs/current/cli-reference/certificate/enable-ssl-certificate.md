---
sidebar_key: "cli-reference/certificate/enable-ssl-certificate"
sidebar_position: 9
title: "enable-ssl-certificate"
source: https://manual.mikrotik.com/docs/cli-reference/certificate/enable-ssl-certificate
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## certificate/enable-ssl-certificate 
**类型：** 命令

已废弃。该命令最终会报错，错误信息指向 `/certificate/add-acme`。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="dns-name" typ="string">SSL 证书的域名</ArgTableRow>
<ArgTableRow arg="directory-url" typ="string">ACME 目录 URL</ArgTableRow>
<ArgTableRow arg="eab-hmac-key" typ="string">经 base64url 编码的 EAB hmac 密钥</ArgTableRow>
<ArgTableRow arg="eab-kid" typ="string">EAB 账户 ID</ArgTableRow>
<ArgTableRow arg="reset-private-key" typ="bool">初始化新的私钥</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="progress" typ="string"></ArgTableRow>
</ArgTable>
