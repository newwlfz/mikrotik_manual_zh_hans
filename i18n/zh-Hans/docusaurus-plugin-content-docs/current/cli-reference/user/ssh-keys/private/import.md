---
sidebar_key: "cli-reference/user/ssh-keys/private/import"
sidebar_position: 1
title: "import"
source: https://manual.mikrotik.com/docs/cli-reference/user/ssh-keys/private/import
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## user/ssh-keys/private/import
**类型：** 命令

从路由器根目录的文件中导入 SSH 私钥。支持的格式包括：PKCS#1 PEM RSA（“BEGIN RSA PRIVATE KEY”）、PKCS#8（“BEGIN PRIVATE KEY”）和加密的 PKCS#8（“BEGIN ENCRYPTED PRIVATE KEY”，需要 `passphrase`）。OpenSSH 格式的私钥（“BEGIN OPENSSH PRIVATE KEY”）会被拒绝。完整指南请参阅 [用户](../../../../authentication-authorization-accounting.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="private-key-file" typ="file">路由器根目录中的密钥文件名。</ArgTableRow>
<ArgTableRow arg="user" typ="enum">拥有该密钥的系统用户。</ArgTableRow>
<ArgTableRow arg="passphrase" typ="string">加密密钥文件的密码短语。</ArgTableRow>
<ArgTableRow arg="info" typ="string">密钥的自由文本标签。</ArgTableRow>
</ArgTable>
