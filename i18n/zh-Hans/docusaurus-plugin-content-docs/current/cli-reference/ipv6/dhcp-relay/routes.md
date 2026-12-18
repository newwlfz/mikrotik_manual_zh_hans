---
sidebar_key: "cli-reference/ipv6/dhcp-relay/routes"
sidebar_position: 4
title: "routes"
source: https://manual.mikrotik.com/docs/cli-reference/ipv6/dhcp-relay/routes
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T12:49:20.527Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ipv6/dhcp-relay/routes
**类型：** 目录

启用了 `store-relayed-bindings=yes` 的 DHCPv6 中继从服务器回复中找到的绑定。中继通过客户端为每个委派前缀添加路由。详情请参阅 [DHCP Relay](/docs/network-management/dhcp/relay)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="relay" typ="enum">DHCPv6 relay that saw the binding.</ArgTableRow>
<ArgTableRow arg="prefix" typ="ip6Prefix">Delegated prefix or assigned address.</ArgTableRow>
<ArgTableRow arg="peer-address" typ="ip6Addr">Address of the client, usually its link-local address, used as the gateway of the route.</ArgTableRow>
<ArgTableRow arg="life-time" typ="time">Lifetime of the binding.</ArgTableRow>
<ArgTableRow arg="last-seen" typ="time">Time since the relay last saw the binding in a reply.</ArgTableRow>
</ArgTable>
