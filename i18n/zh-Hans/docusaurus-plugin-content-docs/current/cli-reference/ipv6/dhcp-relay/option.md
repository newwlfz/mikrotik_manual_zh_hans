---
sidebar_key: "cli-reference/ipv6/dhcp-relay/option"
sidebar_position: 2
title: "option"
source: https://manual.mikrotik.com/docs/cli-reference/ipv6/dhcp-relay/option
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T12:49:20.527Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ipv6/dhcp-relay/option 
**类型：** 目录

DHCPv6 Relay 可添加到其发送的 Relay-Forward 报文中的选项。Relay 会添加其 `dhcp-options` 属性中列出的选项。详情请参阅 [DHCP Relay](/docs/network-management/dhcp/relay)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default">Predefined option.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">Name of the option, used in the `dhcp-options` property of the relay.</ArgTableRow>
<ArgTableRow arg="code" typ="num" mandatory="1">DHCPv6 option code.</ArgTableRow>
<ArgTableRow arg="value" typ="string">Value of the option, in the same syntax as DHCP server option values. The predefined `client_mac` option (code 79) uses `0x0001$(CLIENT_MAC)`, the link-layer type Ethernet followed by the MAC address of the client.</ArgTableRow>
<ArgTableRow arg="only-if-mac-available" typ="bool">Whether to add the option only when the message came directly from a client (not from another relay) and the client's MAC address is known.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="raw-value" typ="string">The option value as it is sent, in hex.</ArgTableRow>
</ArgTable>
