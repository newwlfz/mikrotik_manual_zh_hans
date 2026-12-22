---
sidebar_key: "cli-reference/ipv6/nd/proxy"
sidebar_position: 2
title: "proxy"
source: https://manual.mikrotik.com/docs/cli-reference/ipv6/nd/proxy
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## ipv6/nd/proxy
**类型：** 目录

IPv6 邻居发现代理允许路由器或主机代表其他节点响应邻居发现（[RFC 4861](https://tools.ietf.org/html/rfc4861)）消息，从而让不同网段之间如同处于同一链路一样通信。在 RouterOS 中，代理可针对单个 IPv6 地址启用，并按接口生效。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="ip6Addr">IPv6 address the proxy takes ownership of.</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum">Interface on which the proxy operates for this IPv6 address.</ArgTableRow>
</ArgTable>
