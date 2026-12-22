---
sidebar_key: "cli-reference/ip/ssh/export-host-key"
sidebar_position: 1
title: "export-host-key"
source: https://manual.mikrotik.com/docs/cli-reference/ip/ssh/export-host-key
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/ssh/export-host-key 
**类型：** 命令

将 RSA、Ed25519 和 ECDSA 的公钥与私钥导出到文件。

:::info
主机密钥以 PKCS#8 格式导出。

导出 SSH 主机密钥需要 “sensitive” 用户策略。
:::

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="key-file-prefix" typ="string">生成文件的前缀：例如，`my` 会为 RSA 主机密钥生成 `my_rsa.pem`（私钥）和 `my_rsa_pub.pem`（公钥），为 Ed25519 生成 `my_ed25519.pem` 和 `my_ed25519_pub.pem`，或为任意 ECDSA 曲线生成 `my_ecdsa.pem` 和 `my_ecdsa_pub.pem`。两个文件均为 PKCS#8 PEM 格式。</ArgTableRow>
<ArgTableRow arg="passphrase" typ="string">私钥密码短语。</ArgTableRow>
</ArgTable>
