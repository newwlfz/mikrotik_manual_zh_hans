---
sidebar_key: "cli-reference/ipv6/dhcp-server"
title: "dhcp-server"
source: https://manual.mikrotik.com/docs/cli-reference/ipv6/dhcp-server
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ipv6/dhcp-server 
**类型：** Directory

DHCPv6 Server 向客户端委派 IPv6 前缀（DHCPv6-PD）并分配 IPv6 地址。前缀和地址来自 IPv6 地址池或静态绑定（`/ipv6/dhcp-server/binding`）。有关概述和配置示例，请参阅 [DHCPv6 Server](/docs/network-management/dhcp/dhcpv6-server)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="D" typ="dynamic">已动态创建 DHCPv6 Server。</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">DHCPv6 Server 已禁用。</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">DHCPv6 Server 配置无效。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">DHCPv6 Server 的名称。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">DHCPv6 Server 监听的接口。</ArgTableRow>
<ArgTableRow arg="prefix-pool" typ="alt { prefix-pool-static: enum (static-only) { static-only:0xffffffff }
, prefix-pool-name: enum
 }">动态前缀绑定用于获取前缀的 IPv6 地址池。使用 `static-only` 时，仅分发静态绑定。默认值：static-only。</ArgTableRow>
<ArgTableRow arg="address-pool" typ="alt { address-pool-static: enum (static-only) { static-only:0xffffffff }
, address-pool-name: enum
 }">动态地址绑定用于获取地址的 IPv6 地址池。地址池前缀长度必须为 128。使用 `static-only` 时，仅分发静态绑定。默认值：static-only。</ArgTableRow>
<ArgTableRow arg="lease-time" typ="time">新绑定和续订绑定的生命周期。客户端会在该生命周期的一半后收到续订通知，并在 80% 后重新绑定；首选生命周期为该时长的 90%。默认值：3d。</ArgTableRow>
<ArgTableRow arg="rapid-commit" typ="bool">是否对请求 Rapid Commit 的 Solicit 直接以 Reply 应答（两次消息交换）。设为 `no` 时，服务器始终先以 Advertise 应答。默认：yes。</ArgTableRow>
<ArgTableRow arg="use-radius" typ="enum (no | yes | accounting)">是否为绑定使用 RADIUS 服务器：`no`（默认）、`yes`（用于认证和计费），或 `accounting`（仅用于计费）。</ArgTableRow>
<ArgTableRow arg="preference" typ="num">在 Advertise 消息中发送的优先级值。客户端优先选择该值最高的服务器。默认：255。</ArgTableRow>
<ArgTableRow arg="binding-script" typ="alt { script: string
 }">
在绑定建立和结束时运行的脚本。脚本针对每个绑定单独运行，并接收以下变量：
- `bindingBound` - 绑定已建立时为 `1`，否则为 `0`。
- `bindingServerName` - DHCPv6 服务器的名称。
- `bindingDUID` - 客户端的 DUID。
- `bindingAddress` - 客户端发送所用的 IPv6 地址，通常为其链路本地地址。
- `bindingPrefix` - 委派的前缀，或地址绑定的已分配地址。
</ArgTableRow>
<ArgTableRow arg="dns-none" typ="bool">不在响应中添加 DNS 服务器</ArgTableRow>
<ArgTableRow arg="dhcp-option" typ="multi { array-id, option: alt { option: enum
, option-set: enum
 }
 }">要发送给客户端的选项（`/ipv6/dhcp-server/option`）或选项集，例如 DNS 服务器（option 23）。仅当客户端在其 Option Request 选项（option 6）中请求某个已配置的选项时，服务器才会发送该选项。绑定中 `dhcp-option` 里的选项会替换该客户端对应的相同代码的服务器选项。</ArgTableRow>
<ArgTableRow arg="insert-queue-before" typ="enum (first | bottom) { first:0, bottom:0xffffffff }">为带 `rate-limit` 的绑定创建的动态简单队列的放置位置：`first`（默认）位于 `/queue/simple` 顶部，`bottom` 位于末尾，或位于指定队列之前。</ArgTableRow>
<ArgTableRow arg="parent-queue" typ="enum (none) { none:0 }">为带 `rate-limit` 的绑定创建的动态简单队列的父队列。默认：无。</ArgTableRow>
<ArgTableRow arg="route-distance" typ="num">服务器通过客户端的链路本地地址为每个委派前缀和已分配地址添加的路由的距离。默认：1。</ArgTableRow>
<ArgTableRow arg="allow-dual-stack-queue" typ="bool">同一客户端的绑定和 DHCP 租约是否共用一个动态简单队列，该队列随后同时包含 IPv6 和 IPv4 地址。客户端通过其 MAC 地址和 DUID 识别。DHCP Server 也必须启用此设置。默认：是。</ArgTableRow>
<ArgTableRow arg="use-reconfigure" typ="bool">是否发送 Reconfigure 消息。启用后，接受这些消息的客户端会获得一个 reconfigure 密钥，服务器会自行发送 Reconfigure 消息：当 `address-pool`、`lease-time` 或 `dhcp-option` 发生变化时，发送给其所有绑定；当绑定的设置发生变化时，发送给该绑定，以便客户端续约；当服务器或绑定所属的服务器被移除时，发送重新绑定请求。绑定的 `send-reconfigure` 命令可手动发送一条 Reconfigure 消息。默认：否。</ArgTableRow>
<ArgTableRow arg="address-lists" typ="multi { array-id, address-list: string
 }">每个绑定的前缀或地址会添加到的 IPv6 防火墙地址列表。绑定的 `address-lists` 设置会覆盖此项。</ArgTableRow>
<ArgTableRow arg="add-dns-entries" typ="bool">是否为每个地址绑定添加动态 DNS 条目（类型 AAAA）。条目名称为客户端发送的 FQDN（选项 39）后跟 `add-dns-entries-suffix`，其 TTL 为租约时间。前缀绑定不会获得条目。默认：否。</ArgTableRow>
<ArgTableRow arg="add-dns-entries-suffix" typ="string">由 `add-dns-entries` 创建的 DNS 条目中追加到客户端名称后的域名，例如 `laptop.lan`。默认：lan。</ArgTableRow>
<ArgTableRow arg="ignore-ia-na-bindings" typ="bool">是否忽略地址请求（IA_NA）并视同客户端的消息中未包含此类请求，从而只分配前缀。若不启用，即使服务器没有地址池，也会对每个地址请求应答无可用地址，这可能导致同时请求地址和前缀的客户端持续发送请求。默认：no。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="duid" typ="string">服务器的 DUID。路由器为其 DHCPv6 客户端使用相同的 DUID。</ArgTableRow>
</ArgTable>
