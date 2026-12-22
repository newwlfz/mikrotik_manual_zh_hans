---
sidebar_key: "cli-reference/user/ssh-keys"
title: "ssh-keys"
source: https://manual.mikrotik.com/docs/cli-reference/user/ssh-keys
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## user/ssh-keys
**类型：** 目录

分配给用户的公共 SSH 密钥，用于验证用户的入站 SSH 登录。当用户分配了至少一个密钥时，SSH 服务器会拒绝该用户的密码认证，仅提供公共密钥认证。完整指南请参阅 [用户](../../authentication-authorization-accounting.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="user" typ="enum">密钥分配到的系统用户。</ArgTableRow>
<ArgTableRow arg="info" typ="string">密钥的自由文本标签。使用 `key` 添加密钥时，粘贴的 OpenSSH 密钥字符串中的尾部注释会成为该密钥的 `info`，并覆盖此参数。</ArgTableRow>
<ArgTableRow arg="key" typ="string">公钥字符串，仅在添加新密钥时设置。仅接受 OpenSSH 单行格式，例如 `ssh-ed25519 AAAA...` 或 `ecdsa-sha2-nistp256 AAAA...`。PEM 块会被拒绝。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="key-type" typ="enum (rsa | ed25519 | secp256r1 | secp384r1 | secp521r1 | ed25519-sk)">密钥类型：`rsa`、`ed25519`、ECDSA 曲线之一（`secp256r1`、`secp384r1` 或 `secp521r1`），或用于 FIDO 安全密钥的 `ed25519-sk`。</ArgTableRow>
<ArgTableRow arg="bits" typ="num">密钥长度（以位为单位）。ECDSA 密钥不报告长度。</ArgTableRow>
<ArgTableRow arg="fingerprint" typ="string">密钥的 SHA256 指纹，采用 base64 编码（例如 `SHA256:...`）。</ArgTableRow>
</ArgTable>
