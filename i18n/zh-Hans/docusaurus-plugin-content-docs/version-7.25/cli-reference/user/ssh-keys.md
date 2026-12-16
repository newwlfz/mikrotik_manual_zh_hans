---
title: "ssh-keys"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/user/ssh-keys
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T02:11:50.734Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

-----------

## user/ssh-keys
**类型：** 目录

分配给用户的公共 SSH 密钥，用于验证用户的入站 SSH 登录。当用户分配了至少一个密钥时，SSH 服务器会拒绝该用户的密码认证，仅提供公共密钥认证。完整指南请参阅 [用户](/docs/authentication-authorization-accounting/user)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="user" typ="enum">System user the key is assigned to.</ArgTableRow>
<ArgTableRow arg="info" typ="string">Free-text label for the key. When adding a key with `key`, a trailing comment in the pasted OpenSSH key string becomes the key's `info` and overrides this parameter.</ArgTableRow>
<ArgTableRow arg="key" typ="string">Public key string, set only when adding a new key. Only the OpenSSH single-line format is accepted; PEM blocks are rejected.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="key-type" typ="enum (rsa | ed25519 | ed25519-sk)">Type of the key: `rsa`, `ed25519` or `ed25519-sk`.</ArgTableRow>
<ArgTableRow arg="bits" typ="num">Key length in bits.</ArgTableRow>
<ArgTableRow arg="fingerprint" typ="string">SHA256 fingerprint of the key in base64 (for example `SHA256:...`).</ArgTableRow>
</ArgTable>
