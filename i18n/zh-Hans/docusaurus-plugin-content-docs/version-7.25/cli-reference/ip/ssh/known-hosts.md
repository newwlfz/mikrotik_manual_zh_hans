---
title: "known-hosts"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/ip/ssh/known-hosts
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/ssh/known-hosts
**类型：** 目录

路由器 SSH 客户端所信任的远程 SSH 服务器主机公钥。在交互式客户端的信任提示中回答 `y` 时，或使用 `add` 手动固定时，将存储该密钥。在 [`/ip/ssh`](/docs/cli-reference/ip) 中启用 `known-hosts-validation` 时，将使用这些密钥。完整指南请参阅 [SSH](../../../management-tools/ssh.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="host" typ="ip6Addr">SSH 服务器（密钥所属的服务器）的 IP 地址。</ArgTableRow>
<ArgTableRow arg="key" typ="string">服务器的公钥主机密钥，格式为一条 OpenSSH 风格条目：`<type> <base64>`，例如 `ssh-rsa AAAAB3...`。粘贴其他服务器的密钥时，会按原样存储；密钥不匹配会导致后续连接失败，并提示 `host key not trusted`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="key-type" typ="enum (rsa | ed25519)">固定的主机密钥的密钥类型：`rsa` 或 `ed25519`。</ArgTableRow>
<ArgTableRow arg="fingerprint" typ="string">固定密钥的 SHA256 指纹。请将其与该服务器上 `/ip/ssh/print` 显示的 `host-key-fingerprint` 进行比对。</ArgTableRow>
</ArgTable>
