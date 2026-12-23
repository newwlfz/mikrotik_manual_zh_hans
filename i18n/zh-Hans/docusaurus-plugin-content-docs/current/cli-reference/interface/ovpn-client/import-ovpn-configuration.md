---
sidebar_key: "cli-reference/interface/ovpn-client/import-ovpn-configuration"
sidebar_position: 1
title: "import-ovpn-configuration"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ovpn-client/import-ovpn-configuration
captured_at: '2026-12-23T17:12:36.472Z'
---

-----------

## interface/ovpn-client/import-ovpn-configuration
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="file-name" typ="file">要导入的 .ovpn 客户端配置文件的路径。</ArgTableRow>
<ArgTableRow arg="skip-cert-import" typ="bool">如果证书是手动添加的，请忽略 .ovpn 文件中的证书信息。</ArgTableRow>
<ArgTableRow arg="key-passphrase" typ="string">证书私钥的密码短语。</ArgTableRow>
<ArgTableRow arg="ovpn-user" typ="string">用于向 OVPN 服务器认证的用户名。</ArgTableRow>
<ArgTableRow arg="ovpn-password" typ="string">用于与 OVPN 服务器进行身份验证的密码。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="progress" typ="string">导入进度状态。</ArgTableRow>
</ArgTable>
