---
sidebar_key: "cli-reference/certificate/create-certificate-request"
sidebar_position: 7
title: "create-certificate-request"
source: https://manual.mikrotik.com/docs/cli-reference/certificate/create-certificate-request
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## certificate/create-certificate-request 
**类型：** 命令

从模板创建证书请求和私钥。写入文件 `certificate-request.pem` 和 `certificate-request_key.pem`。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="template" typ="enum">用于创建请求的模板。</ArgTableRow>
<ArgTableRow arg="key-passphrase" typ="string">用于加密私钥文件的密码短语。</ArgTableRow>
<ArgTableRow arg="challenge-passphrase" typ="string"></ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="progress" typ="string"></ArgTableRow>
</ArgTable>
