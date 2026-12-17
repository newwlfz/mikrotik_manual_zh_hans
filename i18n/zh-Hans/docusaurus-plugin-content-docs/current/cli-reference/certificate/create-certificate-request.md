---
sidebar_key: "cli-reference/certificate/create-certificate-request"
sidebar_position: 7
title: "create-certificate-request"
source: https://manual.mikrotik.com/docs/cli-reference/certificate/create-certificate-request
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T17:12:47.308Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## certificate/create-certificate-request 
**类型：** 命令

从模板创建证书请求和私钥。写入文件 `certificate-request.pem` 和 `certificate-request_key.pem`。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="template" typ="enum">Template to create the request from.</ArgTableRow>
<ArgTableRow arg="key-passphrase" typ="string">Passphrase that encrypts the private key file.</ArgTableRow>
<ArgTableRow arg="challenge-passphrase" typ="string"></ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="progress" typ="string"></ArgTableRow>
</ArgTable>
