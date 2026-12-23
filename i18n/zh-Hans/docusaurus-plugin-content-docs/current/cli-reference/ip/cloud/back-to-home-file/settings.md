---
sidebar_key: "cli-reference/ip/cloud/back-to-home-file/settings"
title: "settings"
source: https://manual.mikrotik.com/docs/cli-reference/ip/cloud/back-to-home-file/settings
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/cloud/back-to-home-file/settings 
**系统能力：** cloud-vpn
**类型：** Settings Directory

File Share 服务状态：DNS 名称、证书以及与中继服务器的连接。该服务在第一个共享项添加到 [`/ip/cloud/back-to-home-file`](/docs/cli-reference/ip/cloud/back-to-home-file) 时启动，在最后一个共享项被删除时停止。有关说明，请参阅 [File Share 的工作原理](/docs/network-management/cloud/file-share#how-file-share-works)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="prefer-relay-code" typ="string">首选中继区域的代码，来自 `relay-regions`，例如 `EUR1`。当该值为空时，路由器根据往返时间（`relay-rtts`）选择中继。默认：空。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="bool">当至少存在一个共享且服务正在运行时为 `yes`。删除最后一个共享后，该值变为 `no`。</ArgTableRow>
<ArgTableRow arg="dns-name" typ="string">共享通过以下名称提供服务：`<serial>.routingthecloud.net`，序列号使用小写。当路由器使用中继时，该名称解析到中继。</ArgTableRow>
<ArgTableRow arg="status" typ="string">
服务状态，例如：
- `getting cert status: requesting SSL certificate`、`requesting validation`、`requesting authorization`、`requesting order finalization` - 路由器正在获取 Let's Encrypt 证书。
- `running` - 服务正在运行。
</ArgTableRow>
<ArgTableRow arg="relay-rtts" typ="multi { code: string
 }">每个中继区域的 IPv4 和 IPv6 往返时间，例如 `EUR1 (ip4: 1.103ms, ip6: timeout)`。</ArgTableRow>
<ArgTableRow arg="relay-ipv4-status" typ="string">通过 IPv4 与中继的连接，例如 `connected (region: EUR1 ip: <relay address> rtt: 1.103ms reachable: unknown )`。</ArgTableRow>
<ArgTableRow arg="relay-ipv6-status" typ="string">通过 IPv6 与中继的连接，例如路由器测量往返时间时显示 `testing rtt`。</ArgTableRow>
<ArgTableRow arg="relay-regions" typ="multi { code: string
 }">路由器可使用的中继区域，例如 `EUR1` 和 `USA1`。在 `prefer-relay-code` 中使用此列表中的代码。</ArgTableRow>
<ArgTableRow arg="relay-addresses" typ="multi { address: ipAddr
 }">中继服务器的 IPv4 地址，每个区域一个。</ArgTableRow>
<ArgTableRow arg="relay-addresses-ipv6" typ="multi { address: ip6Addr
 }">中继服务器的 IPv6 地址，每个区域一个。</ArgTableRow>
<ArgTableRow arg="certificate" typ="enum (none)">共享所使用的证书，位于 `/certificate` 中的 `fileshare-<serial>.routingthecloud.net`。执行 `remove-certificate` 后为 `none`。</ArgTableRow>
</ArgTable>
