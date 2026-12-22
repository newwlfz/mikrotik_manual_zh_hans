---
sidebar_key: "cli-reference/ipv6/dhcp-relay"
title: "dhcp-relay"
source: https://manual.mikrotik.com/docs/cli-reference/ipv6/dhcp-relay
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## ipv6/dhcp-relay
**类型：** 目录

DHCPv6 relay 将其接口上客户端的 DHCPv6 消息封装为 Relay-Forward 消息并转发至 DHCPv6 服务器，并将服务器的 Relay-Reply 消息回送至客户端。概览请参阅 [DHCP Relay](../../network-management/dhcp/relay.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">中继已禁用。</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">中继配置无效。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">中继的名称。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">中继用于监听来自客户端消息的接口。</ArgTableRow>
<ArgTableRow arg="dhcp-server" typ="object { server: alt { interface-address: composite { address6: ip6Addr
, interface: iface_enum
 }
, address6: ip6Addr
 }
 }" mandatory="1">用于转发 Relay-Forward 消息的 DHCPv6 服务器。链路本地地址需连同其接口一起指定，例如 `fe80::1%ether1`。</ArgTableRow>
<ArgTableRow arg="dhcp-options" typ="multi { array-id, option: enum
 }">添加到 Relay-Forward 消息中的选项（`/ipv6/dhcp-relay/option`）。始终添加 Interface-ID 选项 (18)。默认值：client_mac，即客户端链路层地址（选项 79）。</ArgTableRow>
<ArgTableRow arg="link-address" typ="ip6Addr">在 Relay-Forward 消息的 link-address 字段中发送的地址，服务器可用其识别客户端所在的链路。使用 `::` 时不发送地址。默认值：`::`。</ArgTableRow>
<ArgTableRow arg="delay-threshold" typ="alt { const: enum (none) { none:0 }
, time: time
 }">消息要被转发时，其 elapsed-time 字段必须达到的最小值。使用 `none` 时转发所有消息。默认值：none。</ArgTableRow>
<ArgTableRow arg="store-relayed-bindings" typ="bool">是否保留服务器回复中的绑定，并通过客户端为其添加路由，以便将发往中继后委派前缀的流量正确路由。绑定列于 `/ipv6/dhcp-relay/routes`。默认：否。</ArgTableRow>
</ArgTable>
