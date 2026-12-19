---
sidebar_key: "cli-reference/user/ssh-keys"
title: "ssh-keys"
source: https://manual.mikrotik.com/docs/cli-reference/user/ssh-keys
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T02:21:11.372Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## user/ssh-keys
**类型：** 目录

分配给用户的公共 SSH 密钥，用于验证用户的入站 SSH 登录。当用户分配了至少一个密钥时，SSH 服务器会拒绝该用户的密码认证，仅提供公共密钥认证。完整指南请参阅 [用户](/docs/authentication-authorization-accounting)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="user" typ="enum">System user the key is assigned to.</ArgTableRow>
<ArgTableRow arg="info" typ="string">Free-text label for the key. When adding a key with `key`, a trailing comment in the pasted OpenSSH key string becomes the key's `info` and overrides this parameter.</ArgTableRow>
<ArgTableRow arg="key" typ="string">Public key string, set only when adding a new key. Only the OpenSSH single-line format is accepted, for example `ssh-ed25519 AAAA...` or `ecdsa-sha2-nistp256 AAAA...`. PEM blocks are rejected.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="key-type" typ="enum (rsa | ed25519 | secp256r1 | secp384r1 | secp521r1 | ed25519-sk)">Type of the key: `rsa`, `ed25519`, one of the ECDSA curves `secp256r1`, `secp384r1` or `secp521r1`, or `ed25519-sk` for a FIDO security key.</ArgTableRow>
<ArgTableRow arg="bits" typ="num">Key length in bits. ECDSA keys report no length.</ArgTableRow>
<ArgTableRow arg="fingerprint" typ="string">SHA256 fingerprint of the key in base64 (for example `SHA256:...`).</ArgTableRow>
</ArgTable>
