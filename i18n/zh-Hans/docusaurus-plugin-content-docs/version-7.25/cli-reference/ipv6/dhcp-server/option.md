---
title: "option"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/ipv6/dhcp-server/option
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ipv6/dhcp-server/option 
**类型：** 目录

DHCPv6 服务器可发送的其他选项，可通过 `dhcp-option` 分配给服务器或绑定，或归入选项集。详情请参阅 [DHCPv6 Server](../../../network-management/dhcp/dhcpv6-server.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">选项名称，用于为选项分配值。</ArgTableRow>
<ArgTableRow arg="code" typ="num" mandatory="1">DHCPv6 选项代码，例如 DNS 服务器使用 23。</ArgTableRow>
<ArgTableRow arg="value" typ="string">选项值，语法与 DHCP Server 选项值相同。带引号的 IPv6 地址按 16 字节发送，例如 `'2001:db8::53'`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="raw-value" typ="string">按实际发送形式表示的选项值，使用十六进制。</ArgTableRow>
</ArgTable>
