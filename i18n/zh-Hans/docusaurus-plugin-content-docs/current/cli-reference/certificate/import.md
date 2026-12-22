---
sidebar_key: "cli-reference/certificate/import"
sidebar_position: 11
title: "import"
source: https://manual.mikrotik.com/docs/cli-reference/certificate/import
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## certificate/import 
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">导入证书的名称。</ArgTableRow>
<ArgTableRow arg="file-name" typ="file">要导入的文件。导入后该文件将被删除。</ArgTableRow>
<ArgTableRow arg="pem" typ="string">从粘贴的 PEM 字符串导入证书或私钥；提供 passphrase 时，接受加密的私钥</ArgTableRow>
<ArgTableRow arg="passphrase" typ="string">加密私钥或 PKCS12 文件的 passphrase。</ArgTableRow>
<ArgTableRow arg="trusted" typ="bool">标记为受信任</ArgTableRow>
<ArgTableRow arg="trust-store" typ="alt { all: enum (all)
, component: ubit (ipsec, wpa-eap, capsman, fetch, sstp, ovpn, mqtt, email, netwatch, radius, container, userman, lora, wiliot, openflow, tr069, dot1x, dns, www, api, reverse-proxy, logging)
 }">将导入的证书用作受信任颁发机构的服务。默认值：`all`。</ArgTableRow>
<ArgTableRow arg="no-key-export" typ="bool">禁止导出私钥</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="certificates-imported" typ="num"></ArgTableRow>
<ArgTableRow arg="private-keys-imported" typ="num"></ArgTableRow>
<ArgTableRow arg="files-imported" typ="num"></ArgTableRow>
<ArgTableRow arg="decryption-failures" typ="num"></ArgTableRow>
<ArgTableRow arg="keys-with-no-certificate" typ="num"></ArgTableRow>
<ArgTableRow arg="keys-decrypted" typ="num"></ArgTableRow>
</ArgTable>
