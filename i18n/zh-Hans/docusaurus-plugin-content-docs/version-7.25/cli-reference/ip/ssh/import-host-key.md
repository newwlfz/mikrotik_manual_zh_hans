---
title: "import-host-key"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/ip/ssh/import-host-key
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/ssh/import-host-key
**类型：** 命令

从指定文件导入并替换 RSA/Ed25519 私钥

:::info
私钥支持 PEM 或 PKCS#8 格式。
:::

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="private-key-file" typ="file">PEM 或 PKCS#8 格式的 RSA/Ed25519 私钥文件的名称。</ArgTableRow>
<ArgTableRow arg="passphrase" typ="string">私钥密码短语。</ArgTableRow>
</ArgTable>
