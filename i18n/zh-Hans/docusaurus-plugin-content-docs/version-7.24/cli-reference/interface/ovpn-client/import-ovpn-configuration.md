---
title: "import-ovpn-configuration"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/interface/ovpn-client/import-ovpn-configuration
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-12T18:34:49.558Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## interface/ovpn-client/import-ovpn-configuration
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="file-name" typ="file">.ovpn client configuration file</ArgTableRow>
<ArgTableRow arg="skip-cert-import" typ="bool">Ignore certificate information in ovpn file in case these are added by user manualy</ArgTableRow>
<ArgTableRow arg="key-passphrase" typ="string"></ArgTableRow>
<ArgTableRow arg="ovpn-user" typ="string"></ArgTableRow>
<ArgTableRow arg="ovpn-password" typ="string"></ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="progress" typ="string"></ArgTableRow>
</ArgTable>
