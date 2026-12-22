---
sidebar_key: "cli-reference/ipv6/dhcp-client/option"
sidebar_position: 1
title: "option"
source: https://manual.mikrotik.com/docs/cli-reference/ipv6/dhcp-client/option
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## ipv6/dhcp-client/option
**类型：** 目录

DHCPv6 客户端可以向 DHCPv6 Server 发送的选项。客户端发送其 `dhcp-options` 属性中列出的选项。详情请参阅 [DHCPv6 客户端](../../../network-management/dhcp/dhcpv6-client.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default">预定义选项。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">选项名称，用于客户端的 `dhcp-options` 属性。</ArgTableRow>
<ArgTableRow arg="code" typ="num" mandatory="1">DHCPv6 选项代码。</ArgTableRow>
<ArgTableRow arg="value" typ="string">选项值，语法与 DHCP Server 选项值相同。预定义的 `fqdn` 选项使用变量 `$(HOSTNAME)`（路由器的标识）和 `$(HOSTNAME_LEN)`（其长度）：`0x00$(HOSTNAME_LEN)$(HOSTNAME)`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="raw-value" typ="string">该选项值按发送时的原样，以十六进制表示。</ArgTableRow>
</ArgTable>
