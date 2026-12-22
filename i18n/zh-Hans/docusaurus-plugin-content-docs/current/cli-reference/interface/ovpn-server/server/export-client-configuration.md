---
sidebar_key: "cli-reference/interface/ovpn-server/server/export-client-configuration"
sidebar_position: 1
title: "export-client-configuration"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ovpn-server/server/export-client-configuration
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/ovpn-server/server/export-client-configuration
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="server" typ="enum">要从中导出配置的 OVPN 服务器名称。</ArgTableRow>
<ArgTableRow arg="server-address" typ="string">客户端用于连接此 VPN 服务器的公网 IP 地址或 DNS 名称。</ArgTableRow>
<ArgTableRow arg="ca-certificate" typ="file">客户端 OVPN 配置使用的 CA 证书。</ArgTableRow>
<ArgTableRow arg="client-certificate" typ="file">客户端 OVPN 配置使用的客户端证书。</ArgTableRow>
<ArgTableRow arg="client-cert-key" typ="file">客户端 OVPN 配置所使用的客户端私钥。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="progress" typ="string">导出进度状态。</ArgTableRow>
</ArgTable>
