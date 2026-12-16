---
title: "private"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/user/ssh-keys/private
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T02:11:50.734Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

-----------

## user/ssh-keys/private 
**类型：** 目录

私有 SSH 密钥，在向其他设备建立出站 SSH 连接时用于标识路由器，例如通过 [`/system/ssh`](/docs/cli-reference/system/ssh) 或 [`/tool/fetch`](/docs/cli-reference/tool/fetch)。所有属性均为只读；可通过 [`/user/ssh-keys/private/import`](/docs/cli-reference/user/ssh-keys/import) 添加密钥。完整指南请参阅 [用户](/docs/authentication-authorization-accounting/user)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="user" typ="enum">System user that owns the key.</ArgTableRow>
<ArgTableRow arg="key-type" typ="enum (rsa | ed25519)">Type of the key: `rsa` or `ed25519`.</ArgTableRow>
<ArgTableRow arg="bits" typ="num">Key length in bits.</ArgTableRow>
<ArgTableRow arg="info" typ="string">Free-text label for the key.</ArgTableRow>
</ArgTable>
