---
sidebar_key: "cli-reference/user/ssh-keys/import"
sidebar_position: 1
title: "import"
source: https://manual.mikrotik.com/docs/cli-reference/user/ssh-keys/import
captured_at: '2026-12-23T17:12:36.472Z'
---

-----------

## user/ssh-keys/import 
**类型：** 命令

从路由器根目录中的文件导入 SSH 公钥，并将其分配给用户。支持的格式：OpenSSH 单行格式、PKCS#1 PEM（“BEGIN RSA PUBLIC KEY”）和 PKCS#8/SPKI PEM（“BEGIN PUBLIC KEY”）。完整指南请参阅[用户](../../../authentication-authorization-accounting.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="public-key-file" typ="file">路由器根目录中的密钥文件名。</ArgTableRow>
<ArgTableRow arg="user" typ="enum">要分配该密钥的系统用户。</ArgTableRow>
<ArgTableRow arg="info" typ="string">密钥的自由文本标签。</ArgTableRow>
</ArgTable>
