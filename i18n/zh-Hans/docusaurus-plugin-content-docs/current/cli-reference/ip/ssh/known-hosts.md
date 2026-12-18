---
sidebar_key: "cli-reference/ip/ssh/known-hosts"
sidebar_position: 3
title: "known-hosts"
source: https://manual.mikrotik.com/docs/cli-reference/ip/ssh/known-hosts
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T12:18:36.753Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## ip/ssh/known-hosts
**类型：** 目录

路由器 SSH 客户端所信任的远程 SSH 服务器的主机公钥。当在交互式客户端的信任提示中回答 `y`，或使用 `add` 手动固定时，密钥会被保存。每个地址保存一个密钥；条目没有 `set` 命令，因此请删除条目后重新添加，以替换密钥。当在 [`/ip/ssh`](/docs/cli-reference/ip/ssh/docs/cli-reference/ip/ssh) 中启用 `known-hosts-validation` 时使用。完整指南请参阅 [SSH](/docs/management-tools)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="host" typ="ip6Addr">IP address of the SSH server the key belongs to. The entry applies to every port of that address. A second `add` for the same address fails with `host already exists`.</ArgTableRow>
<ArgTableRow arg="key" typ="string">Public host key of the server as one OpenSSH-style entry: `<type> <base64>`, for example `ssh-ed25519 AAAAC3...` or `ecdsa-sha2-nistp256 AAAA...`, as in the server's `.pub` host key file. A trailing comment is allowed. RSA, Ed25519 and ECDSA keys are accepted. A line that starts with the host address fails with `key import failed!`. Pasting the key of a different server stores it as-is, and a mismatched key causes later connections to fail with `host key not trusted`.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="key-type" typ="enum (rsa | ed25519 | secp256r1 | secp384r1 | secp521r1)">Key type of the pinned host key: `rsa`, `ed25519` or one of the ECDSA curves `secp256r1`, `secp384r1` or `secp521r1`.</ArgTableRow>
<ArgTableRow arg="fingerprint" typ="string">SHA256 fingerprint of the pinned key. Compare it with the server's `host-key-fingerprint` shown by `/ip/ssh/print` on that server.</ArgTableRow>
</ArgTable>
