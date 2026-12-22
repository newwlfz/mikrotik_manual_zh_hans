---
title: "dhcp-relay"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/ipv6/dhcp-relay
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ipv6/dhcp-relay
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">invalid</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1"></ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">Relay 将监听来自此接口上客户端的消息</ArgTableRow>
<ArgTableRow arg="dhcp-server" typ="object { server: alt { interface-address: composite { address6: ip6Addr
, interface: iface_enum
 }
, address6: ip6Addr
 }
 }" mandatory="1">中继消息将被转发到的服务器</ArgTableRow>
<ArgTableRow arg="dhcp-options" typ="multi { array-id, option: enum
 }">添加到 Relay-Forward 消息中的选项。注意，选项 18（interface-id）会自动添加，以便中继能够正确地转发回复消息。</ArgTableRow>
<ArgTableRow arg="link-address" typ="ip6Addr"></ArgTableRow>
<ArgTableRow arg="delay-threshold" typ="alt { const: enum (none) { none:0 }
, time: time
 }">如果 DHCP 数据包中的 secs 字段小于 delay-threshold，则忽略该数据包</ArgTableRow>
<ArgTableRow arg="store-relayed-bindings" typ="bool">为回复消息中找到的有效绑定添加路由</ArgTableRow>
</ArgTable>
