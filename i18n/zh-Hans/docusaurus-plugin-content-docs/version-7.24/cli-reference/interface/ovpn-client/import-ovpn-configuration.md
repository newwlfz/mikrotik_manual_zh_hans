---
title: "import-ovpn-configuration"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/interface/ovpn-client/import-ovpn-configuration
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/ovpn-client/import-ovpn-configuration
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="file-name" typ="file">.ovpn 客户端配置文件</ArgTableRow>
<ArgTableRow arg="skip-cert-import" typ="bool">如果用户手动添加了证书信息，则忽略 ovpn 文件中的证书信息</ArgTableRow>
<ArgTableRow arg="key-passphrase" typ="string"></ArgTableRow>
<ArgTableRow arg="ovpn-user" typ="string"></ArgTableRow>
<ArgTableRow arg="ovpn-password" typ="string"></ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="progress" typ="string"></ArgTableRow>
</ArgTable>
