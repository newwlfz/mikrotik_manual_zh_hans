---
sidebar_key: "cli-reference/certificate/enable-ssl-certificate"
sidebar_position: 9
title: "enable-ssl-certificate"
source: https://manual.mikrotik.com/docs/cli-reference/certificate/enable-ssl-certificate
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T17:12:47.308Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## certificate/enable-ssl-certificate 
**类型：** 命令

已废弃。该命令最终会报错，错误信息指向 `/certificate/add-acme`。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="dns-name" typ="string">domain name for SSL certificate</ArgTableRow>
<ArgTableRow arg="directory-url" typ="string">ACME directory url</ArgTableRow>
<ArgTableRow arg="eab-hmac-key" typ="string">base64url encoded EAB hmac key</ArgTableRow>
<ArgTableRow arg="eab-kid" typ="string">EAB account id</ArgTableRow>
<ArgTableRow arg="reset-private-key" typ="bool">initialize new private key</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="progress" typ="string"></ArgTableRow>
</ArgTable>
