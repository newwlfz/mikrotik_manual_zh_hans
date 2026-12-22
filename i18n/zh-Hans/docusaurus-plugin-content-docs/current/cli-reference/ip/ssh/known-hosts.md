---
sidebar_key: "cli-reference/ip/ssh/known-hosts"
sidebar_position: 3
title: "known-hosts"
source: https://manual.mikrotik.com/docs/cli-reference/ip/ssh/known-hosts
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/ssh/known-hosts
**类型：** 目录

路由器 SSH 客户端所信任的远程 SSH 服务器的主机公钥。当在交互式客户端的信任提示中回答 `y`，或使用 `add` 手动固定时，密钥会被保存。每个地址保存一个密钥；条目没有 `set` 命令，因此请删除条目后重新添加，以替换密钥。当在 [`/ip/ssh`](/docs/cli-reference/ip/ssh/docs/cli-reference/ip/ssh) 中启用 `known-hosts-validation` 时使用。完整指南请参阅 [SSH](../../../management-tools.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="host" typ="ip6Addr">密钥所属 SSH 服务器的 IP 地址。该条目适用于该地址的所有端口。对同一地址再次执行 `add` 会失败，并提示 `host already exists`。</ArgTableRow>
<ArgTableRow arg="key" typ="string">服务器的主机公钥，采用一条 OpenSSH 格式条目：`<type> <base64>`，例如 `ssh-ed25519 AAAAC3...` 或 `ecdsa-sha2-nistp256 AAAA...`，与服务器 `.pub` 主机密钥文件中的内容相同。允许末尾带注释。支持 RSA、Ed25519 和 ECDSA 密钥。以主机地址开头的行会失败，并提示 `key import failed!`。粘贴其他服务器的密钥会按原样存储，而密钥不匹配会导致后续连接失败，并提示 `host key not trusted`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="key-type" typ="enum (rsa | ed25519 | secp256r1 | secp384r1 | secp521r1)">固定主机密钥的密钥类型：`rsa`、`ed25519`，或 ECDSA 曲线 `secp256r1`、`secp384r1` 或 `secp521r1` 之一。</ArgTableRow>
<ArgTableRow arg="fingerprint" typ="string">固定密钥的 SHA256 指纹。请将其与该服务器上 `/ip/ssh/print` 显示的 `host-key-fingerprint` 进行比对。</ArgTableRow>
</ArgTable>
