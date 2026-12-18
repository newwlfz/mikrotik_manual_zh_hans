---
sidebar_key: "cli-reference/ip/ssh/import-host-key"
sidebar_position: 2
title: "import-host-key"
source: https://manual.mikrotik.com/docs/cli-reference/ip/ssh/import-host-key
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T12:18:36.753Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## ip/ssh/import-host-key
**类型：** 命令

从指定文件导入并替换 RSA、Ed25519 或 ECDSA 私钥

:::info
私钥支持 PEM 或 PKCS#8 格式。
:::

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="private-key-file" typ="file">Name of the private RSA, Ed25519 or ECDSA key file in PEM or PKCS#8 format. ECDSA keys on the P-256, P-384 and P-521 curves are accepted.</ArgTableRow>
<ArgTableRow arg="passphrase" typ="string">Private key passphrase.</ArgTableRow>
</ArgTable>
