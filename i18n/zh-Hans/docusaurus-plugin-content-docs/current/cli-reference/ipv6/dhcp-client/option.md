---
sidebar_key: "cli-reference/ipv6/dhcp-client/option"
sidebar_position: 1
title: "option"
source: https://manual.mikrotik.com/docs/cli-reference/ipv6/dhcp-client/option
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T12:49:20.527Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ipv6/dhcp-client/option
**类型：** 目录

DHCPv6 客户端可以向 DHCPv6 Server 发送的选项。客户端发送其 `dhcp-options` 属性中列出的选项。详情请参阅 [DHCPv6 Client](/docs/network-management/dhcp/dhcpv6-client)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default">Predefined option.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">Name of the option, used in the `dhcp-options` property of the client.</ArgTableRow>
<ArgTableRow arg="code" typ="num" mandatory="1">DHCPv6 option code.</ArgTableRow>
<ArgTableRow arg="value" typ="string">Value of the option, in the same syntax as DHCP server option values. The predefined `fqdn` option uses the variables `$(HOSTNAME)` (the router's identity) and `$(HOSTNAME_LEN)` (its length): `0x00$(HOSTNAME_LEN)$(HOSTNAME)`.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="raw-value" typ="string">The option value as it is sent, in hex.</ArgTableRow>
</ArgTable>
