---
title: "import"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/user/ssh-keys/import
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## user/ssh-keys/import 
**类型：** 命令

从路由器根目录中的文件导入 SSH 公钥，并将其分配给用户。支持的格式：OpenSSH 单行格式、PKCS#1 PEM（“BEGIN RSA PUBLIC KEY”）和 PKCS#8/SPKI PEM（“BEGIN PUBLIC KEY”）。完整指南请参阅[用户](../../../authentication-authorization-accounting/user.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="public-key-file" typ="file">路由器根目录中密钥文件的名称。</ArgTableRow>
<ArgTableRow arg="user" typ="enum">要分配该密钥的系统用户。</ArgTableRow>
<ArgTableRow arg="info" typ="string">密钥的自由文本标签。</ArgTableRow>
</ArgTable>
