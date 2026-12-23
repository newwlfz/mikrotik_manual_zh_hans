---
sidebar_key: "cli-reference/certificate/export-certificate"
sidebar_position: 10
title: "export-certificate"
source: https://manual.mikrotik.com/docs/cli-reference/certificate/export-certificate
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## certificate/export-certificate 
**类型：** Command

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="export-passphrase" typ="string">用于加密所导出私钥的口令。如果不提供该口令，则仅导出证书。</ArgTableRow>
<ArgTableRow arg="type" typ="enum (pem | pkcs12)">
导出的格式。
- `pem`（默认）- 包含证书的 `.crt` 文件；如果指定 `export-passphrase`，还会生成一个包含加密私钥的 `.key` 文件。
- `pkcs12` - 一个 `.p12` 文件，包含证书、其私钥以及证书颁发机构的证书。
</ArgTableRow>
<ArgTableRow arg="file-name" typ="file">导出文件的名称，不带扩展名。默认：`cert_export_<certificate name>`。</ArgTableRow>
</ArgTable>
