---
sidebar_key: "cli-reference/ip/ssh/import-host-key"
sidebar_position: 2
title: "import-host-key"
source: https://manual.mikrotik.com/docs/cli-reference/ip/ssh/import-host-key
captured_at: '2026-12-23T17:12:36.472Z'
---

-----------

## ip/ssh/import-host-key
**类型：** 命令

从指定文件导入并替换 RSA、Ed25519 或 ECDSA 私钥

:::info
私钥支持 PEM 或 PKCS#8 格式。
:::

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="private-key-file" typ="file">PEM 或 PKCS#8 格式的私有 RSA、Ed25519 或 ECDSA 密钥文件名。接受 P-256、P-384 和 P-521 曲线上的 ECDSA 密钥。</ArgTableRow>
<ArgTableRow arg="passphrase" typ="string">私钥密码短语。</ArgTableRow>
</ArgTable>
