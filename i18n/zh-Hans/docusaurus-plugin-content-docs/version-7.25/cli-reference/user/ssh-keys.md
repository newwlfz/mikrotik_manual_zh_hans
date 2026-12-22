---
title: "ssh-keys"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/user/ssh-keys
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## user/ssh-keys
**类型：** 目录

分配给用户的公共 SSH 密钥，用于验证用户的入站 SSH 登录。当用户分配了至少一个密钥时，SSH 服务器会拒绝该用户的密码认证，仅提供公共密钥认证。完整指南请参阅 [用户](../../authentication-authorization-accounting/user.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="user" typ="enum">密钥所分配到的系统用户。</ArgTableRow>
<ArgTableRow arg="info" typ="string">密钥的自由文本标签。使用 `key` 添加密钥时，粘贴的 OpenSSH 密钥字符串末尾的注释将成为密钥的 `info`，并覆盖此参数。</ArgTableRow>
<ArgTableRow arg="key" typ="string">公钥字符串，仅在添加新密钥时设置。仅接受 OpenSSH 单行格式；PEM 块会被拒绝。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="key-type" typ="enum (rsa | ed25519 | ed25519-sk)">密钥类型：`rsa`、`ed25519` 或 `ed25519-sk`。</ArgTableRow>
<ArgTableRow arg="bits" typ="num">密钥长度（位）。</ArgTableRow>
<ArgTableRow arg="fingerprint" typ="string">密钥的 SHA256 指纹，格式为 base64（例如 `SHA256:...`）。</ArgTableRow>
</ArgTable>
