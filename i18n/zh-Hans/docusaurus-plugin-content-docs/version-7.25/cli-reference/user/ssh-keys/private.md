---
title: "private"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/user/ssh-keys/private
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## user/ssh-keys/private 
**类型：** 目录

私有 SSH 密钥，在向其他设备建立出站 SSH 连接时用于标识路由器，例如通过 [`/system/ssh`](../../system/ssh.md) 或 [`/tool/fetch`](../../tool/fetch.md)。所有属性均为只读；可通过 [`/user/ssh-keys/private/import`](./import.md) 添加密钥。完整指南请参阅 [用户](../../../authentication-authorization-accounting/user.md)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="user" typ="enum">拥有该密钥的系统用户。</ArgTableRow>
<ArgTableRow arg="key-type" typ="enum (rsa | ed25519)">密钥类型：`rsa` 或 `ed25519`。</ArgTableRow>
<ArgTableRow arg="bits" typ="num">密钥长度（位）。</ArgTableRow>
<ArgTableRow arg="info" typ="string">密钥的自由文本标签。</ArgTableRow>
</ArgTable>
