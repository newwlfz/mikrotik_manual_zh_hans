---
sidebar_key: "cli-reference/user/ssh-keys/private"
title: "private"
source: https://manual.mikrotik.com/docs/cli-reference/user/ssh-keys/private
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T01:52:23.961Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## user/ssh-keys/private 
**类型：** 目录

私有 SSH 密钥，在向其他设备建立出站 SSH 连接时用于标识路由器，例如通过 [`/system/ssh`](/docs/cli-reference/system/ssh) 或 [`/tool/fetch`](/docs/cli-reference/tool/fetch)。所有属性均为只读；可通过 [`/user/ssh-keys/private/import`](/docs/cli-reference/user/ssh-keys/private/import) 添加密钥。完整指南请参阅 [用户](/docs/authentication-authorization-accounting)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="user" typ="enum">System user that owns the key.</ArgTableRow>
<ArgTableRow arg="key-type" typ="enum (rsa | ed25519 | secp256r1 | secp384r1 | secp521r1)">Type of the key: `rsa`, `ed25519` or one of the ECDSA curves `secp256r1`, `secp384r1` or `secp521r1`.</ArgTableRow>
<ArgTableRow arg="bits" typ="num">Key length in bits. ECDSA keys report no length.</ArgTableRow>
<ArgTableRow arg="info" typ="string">Free-text label for the key.</ArgTableRow>
</ArgTable>
