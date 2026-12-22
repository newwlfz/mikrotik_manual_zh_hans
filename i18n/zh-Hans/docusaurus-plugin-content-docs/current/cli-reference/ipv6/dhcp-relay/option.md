---
sidebar_key: "cli-reference/ipv6/dhcp-relay/option"
sidebar_position: 2
title: "option"
source: https://manual.mikrotik.com/docs/cli-reference/ipv6/dhcp-relay/option
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ipv6/dhcp-relay/option 
**类型：** 目录

DHCPv6 Relay 可添加到其发送的 Relay-Forward 报文中的选项。Relay 会添加其 `dhcp-options` 属性中列出的选项。详情请参阅 [DHCP Relay](../../../network-management/dhcp/relay.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default">预定义选项。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">选项名称，用于中继的 `dhcp-options` 属性。</ArgTableRow>
<ArgTableRow arg="code" typ="num" mandatory="1">DHCPv6 选项代码。</ArgTableRow>
<ArgTableRow arg="value" typ="string">选项的值，语法与 DHCP Server 选项值相同。预定义的 `client_mac` 选项（代码 79）使用 `0x0001$(CLIENT_MAC)`，即链路层类型 Ethernet 后跟客户端的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="only-if-mac-available" typ="bool">是否仅当消息直接来自客户端（而非来自其他中继）且客户端 MAC 地址已知时才添加该选项。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="raw-value" typ="string">该选项值按发送时的原样，以十六进制表示。</ArgTableRow>
</ArgTable>
