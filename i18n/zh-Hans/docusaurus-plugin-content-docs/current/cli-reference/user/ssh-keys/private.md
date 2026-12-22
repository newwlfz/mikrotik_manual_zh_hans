---
sidebar_key: "cli-reference/user/ssh-keys/private"
title: "private"
source: https://manual.mikrotik.com/docs/cli-reference/user/ssh-keys/private
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## user/ssh-keys/private 
**类型：** 目录

私有 SSH 密钥，在向其他设备建立出站 SSH 连接时用于标识路由器，例如通过 [`/system/ssh`](../../system/ssh.md) 或 [`/tool/fetch`](../../tool/fetch.md)。所有属性均为只读；可通过 [`/user/ssh-keys/private/import`](./private/import.md) 添加密钥。完整指南请参阅 [用户](../../../authentication-authorization-accounting.md)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="user" typ="enum">System user that owns the key.</ArgTableRow>
<ArgTableRow arg="key-type" typ="enum (rsa | ed25519 | secp256r1 | secp384r1 | secp521r1)">Type of the key: `rsa`, `ed25519` or one of the ECDSA curves `secp256r1`, `secp384r1` or `secp521r1`.</ArgTableRow>
<ArgTableRow arg="bits" typ="num">Key length in bits. ECDSA keys report no length.</ArgTableRow>
<ArgTableRow arg="info" typ="string">Free-text label for the key.</ArgTableRow>
</ArgTable>
