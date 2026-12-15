---
title: "export-host-key"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/ip/ssh/export-host-key
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T15:56:52.809Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

-----------

## ip/ssh/export-host-key 
**类型：** 命令

导出 RSA/Ed25519 公钥和私钥至文件。

:::info
主机密钥以 PKCS#8 格式导出。

导出 SSH 主机密钥需要 “sensitive” 用户策略。
:::

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="key-file-prefix" typ="string">Prefix for the generated files: for example `my` produces `my_rsa.pem` (private key) and `my_rsa_pub.pem` (public key) for an RSA host key, or `my_ed25519.pem` and `my_ed25519_pub.pem` for an Ed25519 one. Both files are in PKCS#8 PEM format.</ArgTableRow>
<ArgTableRow arg="passphrase" typ="string">Private key passphrase.</ArgTableRow>
</ArgTable>
