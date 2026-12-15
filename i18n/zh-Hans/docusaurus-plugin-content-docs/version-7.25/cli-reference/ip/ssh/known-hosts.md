---
title: "known-hosts"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/ip/ssh/known-hosts
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T15:56:52.809Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

-----------

## ip/ssh/known-hosts
**类型：** 目录

路由器 SSH 客户端所信任的远程 SSH 服务器主机公钥。在交互式客户端的信任提示中回答 `y` 时，或使用 `add` 手动固定时，将存储该密钥。在 [`/ip/ssh`](/docs/cli-reference/ip) 中启用 `known-hosts-validation` 时，将使用这些密钥。完整指南请参阅 [SSH](/docs/management-tools/ssh)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="host" typ="ip6Addr">IP address of the SSH server the key belongs to.</ArgTableRow>
<ArgTableRow arg="key" typ="string">Public host key of the server as one OpenSSH-style entry: `<type> <base64>`, for example `ssh-rsa AAAAB3...`. Pasting the key of a different server stores it as-is; a mismatched key causes later connections to fail with `host key not trusted`.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="key-type" typ="enum (rsa | ed25519)">Key type of the pinned host key: `rsa` or `ed25519`.</ArgTableRow>
<ArgTableRow arg="fingerprint" typ="string">SHA256 fingerprint of the pinned key. Compare it with the server's `host-key-fingerprint` shown by `/ip/ssh/print` on that server.</ArgTableRow>
</ArgTable>
