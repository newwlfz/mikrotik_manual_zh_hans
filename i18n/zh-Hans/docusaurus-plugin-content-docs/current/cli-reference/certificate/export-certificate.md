---
sidebar_key: "cli-reference/certificate/export-certificate"
sidebar_position: 10
title: "export-certificate"
source: https://manual.mikrotik.com/docs/cli-reference/certificate/export-certificate
captured_at: '2026-12-29T08:34:11.736Z'
translated_at: "2026-12-29T09:01:57.171Z"
translation_provider: "opencode-go"
translation_model: "beam-contributor"
translation_source: "llm"
---

-----------

## certificate/export-certificate 
**类型：** 命令

将证书导出到路由器上的文件；若设置了 `export-passphrase`，则同时导出其私钥。

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="export-passphrase" typ="string">用于加密所导出私钥的口令。如果不提供该口令，则仅导出证书。</ArgTableRow>
<ArgTableRow arg="type" typ="enum (pem | pkcs12)">
导出的格式。
- `pem`（默认）- 包含证书的 `.crt` 文件；如果指定 `export-passphrase`，还会生成一个包含加密私钥的 `.key` 文件。
- `pkcs12` - 一个 `.p12` 文件，包含证书、其私钥以及证书颁发机构的证书。
</ArgTableRow>
<ArgTableRow arg="file-name" typ="file">导出文件的名称，不带扩展名。默认：`cert_export_<certificate name>`。</ArgTableRow>
</ArgTable>
