---
sidebar_key: "cli-reference/user/ssh-keys/import"
sidebar_position: 1
title: "import"
source: https://manual.mikrotik.com/docs/cli-reference/user/ssh-keys/import
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T01:52:23.961Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## user/ssh-keys/import 
**类型：** 命令

从路由器根目录中的文件导入 SSH 公钥，并将其分配给用户。支持的格式：OpenSSH 单行格式、PKCS#1 PEM（“BEGIN RSA PUBLIC KEY”）和 PKCS#8/SPKI PEM（“BEGIN PUBLIC KEY”）。完整指南请参阅[用户](/docs/authentication-authorization-accounting)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="public-key-file" typ="file">Name of the key file in the router's root directory.</ArgTableRow>
<ArgTableRow arg="user" typ="enum">System user to assign the key to.</ArgTableRow>
<ArgTableRow arg="info" typ="string">Free-text label for the key.</ArgTableRow>
</ArgTable>
