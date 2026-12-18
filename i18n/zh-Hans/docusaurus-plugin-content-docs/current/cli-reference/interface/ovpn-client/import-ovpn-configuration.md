---
sidebar_key: "cli-reference/interface/ovpn-client/import-ovpn-configuration"
sidebar_position: 1
title: "import-ovpn-configuration"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ovpn-client/import-ovpn-configuration
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T09:50:48.986Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
---

-----------

## interface/ovpn-client/import-ovpn-configuration
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="file-name" typ="file">Path to the .ovpn client configuration file to import.</ArgTableRow>
<ArgTableRow arg="skip-cert-import" typ="bool">Ignore certificate information in the .ovpn file if certificates are added manually.</ArgTableRow>
<ArgTableRow arg="key-passphrase" typ="string">Passphrase for the certificate private key.</ArgTableRow>
<ArgTableRow arg="ovpn-user" typ="string">Username for authentication with the OVPN server.</ArgTableRow>
<ArgTableRow arg="ovpn-password" typ="string">Password for authentication with the OVPN server.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="progress" typ="string">Import progress status.</ArgTableRow>
</ArgTable>
