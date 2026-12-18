---
sidebar_key: "cli-reference/ipv6/dhcp-server/option"
title: "option"
source: https://manual.mikrotik.com/docs/cli-reference/ipv6/dhcp-server/option
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T12:49:20.527Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ipv6/dhcp-server/option 
**类型：** 目录

DHCPv6 服务器可发送的其他选项，可通过 `dhcp-option` 分配给服务器或绑定，或归入选项集。详情请参阅 [DHCPv6 Server](/docs/network-management/dhcp/dhcpv6-server)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">Name of the option, used where options are assigned.</ArgTableRow>
<ArgTableRow arg="code" typ="num" mandatory="1">DHCPv6 option code, for example 23 for DNS servers.</ArgTableRow>
<ArgTableRow arg="value" typ="string">Value of the option, in the same syntax as DHCP server option values. An IPv6 address in quotes is sent as 16 bytes, for example `'2001:db8::53'`, text in quotes as text, and `0x` starts a hex string. Parts written next to each other are joined, for example `0x00010010'2001:db8::123'`.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="raw-value" typ="string">The option value as it is sent, in hex.</ArgTableRow>
</ArgTable>
