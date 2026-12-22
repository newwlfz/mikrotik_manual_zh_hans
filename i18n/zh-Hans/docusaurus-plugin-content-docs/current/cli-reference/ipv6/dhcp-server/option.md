---
sidebar_key: "cli-reference/ipv6/dhcp-server/option"
title: "option"
source: https://manual.mikrotik.com/docs/cli-reference/ipv6/dhcp-server/option
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ipv6/dhcp-server/option 
**类型：** 目录

DHCPv6 服务器可发送的其他选项，可通过 `dhcp-option` 分配给服务器或绑定，或归入选项集。详情请参阅 [DHCPv6 Server](../../../network-management/dhcp/dhcpv6-server.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">选项的名称，在分配选项时使用。</ArgTableRow>
<ArgTableRow arg="code" typ="num" mandatory="1">DHCPv6 选项代码，例如 DNS 服务器使用 23。</ArgTableRow>
<ArgTableRow arg="value" typ="string">该选项的值，语法与 DHCP Server 选项值相同。双引号中的 IPv6 地址会以 16 字节发送，例如 `'2001:db8::53'`；双引号中的文本会以文本形式发送；`0x` 表示十六进制字符串的开始。相邻书写的部分会被拼接，例如 `0x00010010'2001:db8::123'`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="raw-value" typ="string">该选项值按发送时的原样，以十六进制表示。</ArgTableRow>
</ArgTable>
