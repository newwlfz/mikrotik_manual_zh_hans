---
title: "export-client-configuration"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/interface/ovpn-server/server/export-client-configuration
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/ovpn-server/server/export-client-configuration
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="server" typ="enum"></ArgTableRow>
<ArgTableRow arg="server-address" typ="string">客户端用于连接此 VPN 服务器的公网 IP 地址或 DNS 名称</ArgTableRow>
<ArgTableRow arg="ca-certificate" typ="file">客户端 ovpn 配置使用的 CA 证书</ArgTableRow>
<ArgTableRow arg="client-certificate" typ="file">客户端 ovpn 配置使用的客户端证书</ArgTableRow>
<ArgTableRow arg="client-cert-key" typ="file">客户端 ovpn 配置使用的客户端私钥</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="progress" typ="string"></ArgTableRow>
</ArgTable>
