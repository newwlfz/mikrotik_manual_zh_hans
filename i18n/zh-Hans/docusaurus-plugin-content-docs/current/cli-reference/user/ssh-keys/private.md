---
sidebar_key: "cli-reference/user/ssh-keys/private"
title: "private"
source: https://manual.mikrotik.com/docs/cli-reference/user/ssh-keys/private
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## user/ssh-keys/private 
**类型：** 目录

私有 SSH 密钥，在向其他设备建立出站 SSH 连接时用于标识路由器，例如通过 [`/system/ssh`](../../system/ssh.md) 或 [`/tool/fetch`](../../tool/fetch.md)。所有属性均为只读；可通过 [`/user/ssh-keys/private/import`](./private/import.md) 添加密钥。完整指南请参阅 [用户](../../../authentication-authorization-accounting.md)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="user" typ="enum">拥有该密钥的系统用户。</ArgTableRow>
<ArgTableRow arg="key-type" typ="enum (rsa | ed25519 | secp256r1 | secp384r1 | secp521r1)">密钥类型：`rsa`、`ed25519`，或 ECDSA 曲线 `secp256r1`、`secp384r1`、`secp521r1` 之一。</ArgTableRow>
<ArgTableRow arg="bits" typ="num">密钥长度（位）。ECDSA 密钥不报告长度。</ArgTableRow>
<ArgTableRow arg="info" typ="string">密钥的自由文本标签。</ArgTableRow>
</ArgTable>
