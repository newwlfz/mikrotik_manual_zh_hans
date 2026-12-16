---
title: "import"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/user/ssh-keys/private/import
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T02:11:50.734Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

-----------

## user/ssh-keys/private/import
**类型：** 命令

从路由器根目录的文件中导入 SSH 私钥。支持的格式包括：PKCS#1 PEM RSA（“BEGIN RSA PRIVATE KEY”）、PKCS#8（“BEGIN PRIVATE KEY”）和加密的 PKCS#8（“BEGIN ENCRYPTED PRIVATE KEY”，需要 `passphrase`）。OpenSSH 格式的私钥（“BEGIN OPENSSH PRIVATE KEY”）会被拒绝。完整指南请参阅 [用户](/docs/authentication-authorization-accounting/user)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="private-key-file" typ="file">Name of the key file in the router's root directory.</ArgTableRow>
<ArgTableRow arg="user" typ="enum">System user that owns the key.</ArgTableRow>
<ArgTableRow arg="passphrase" typ="string">Passphrase of an encrypted key file.</ArgTableRow>
<ArgTableRow arg="info" typ="string">Free-text label for the key.</ArgTableRow>
</ArgTable>
