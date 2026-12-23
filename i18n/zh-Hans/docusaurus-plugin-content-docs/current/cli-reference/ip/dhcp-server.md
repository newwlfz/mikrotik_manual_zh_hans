---
sidebar_key: "cli-reference/ip/dhcp-server"
title: "dhcp-server"
source: https://manual.mikrotik.com/docs/cli-reference/ip/dhcp-server
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## ip/dhcp-server 
**类型：** Directory

DHCP Server 为客户端分配 IPv4 地址和网络设置。它从 IP 地址池租出地址，发送 `/ip/dhcp-server/network` 中匹配条目的设置，还可分配静态租约（`/ip/dhcp-server/lease`）。有关概述和配置示例，请参阅 [DHCP Server](/docs/cli-reference/ip/docs/network-management/dhcp/server)。有关 DHCP 的工作原理，请参阅 [DHCP](/docs/network-management/dhcp)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="D" typ="dynamic">DHCP Server 已动态创建。</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">DHCP Server 已禁用。</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">DHCP Server 配置无效，例如其接口没有 IP 地址。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">DHCP Server 的名称。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">DHCP 服务器监听的接口。该接口必须具有 IP 地址，否则服务器无效。一个接口上只能运行一个用于直连客户端的服务器；同一接口上的更多服务器必须各自具有不同的 `relay` 地址。</ArgTableRow>
<ArgTableRow arg="relay" typ="ipAddr">
服务器根据请求的网关地址（`giaddr`）应答哪些请求：
- `0.0.0.0`（默认）- 仅应答来自直连客户端的请求，不应答中继请求。
- `255.255.255.255` - 应答来自任何 DHCP Relay 的请求，但由另一个服务器应答的、且该服务器设置了此中继地址的请求除外。
- 一个 IP 地址 - 仅应答具有此地址的 DHCP Relay 中继的请求，该地址是中继的 `local-address`。
</ArgTableRow>
<ArgTableRow arg="lease-time" typ="time">租约的有效时长。客户端在此时间的一半后续订租约，并在达到此时间的 87.5% 后开始重新绑定。没有自身 `lease-time` 的静态租约也使用此值。默认：30m。</ArgTableRow>
<ArgTableRow arg="address-pool" typ="enum (static-only)">用于分配动态地址的 IP 地址池。使用 `static-only` 时，服务器仅应答具有静态租约的客户端。默认：static-only。</ArgTableRow>
<ArgTableRow arg="dynamic-lease-identifiers" typ="ubit (client-mac, client-id, opt-82)">服务器用来识别动态租约客户端的标识符：`client-mac`（硬件地址）、`client-id`（选项 61）和 `opt-82`（中继代理信息）。客户端更改所选标识符后会获得新租约。默认值：client-mac,client-id。</ArgTableRow>
<ArgTableRow arg="bootp-support" typ="enum (none | static | dynamic)">
服务器响应 BOOTP 客户端的方式：
- `none` - 不响应 BOOTP 请求。
- `static`（默认）- 仅向 BOOTP 客户端提供静态租约。
- `dynamic` - 向 BOOTP 客户端提供静态和动态租约。
</ArgTableRow>
<ArgTableRow arg="bootp-lease-time" typ="alt { enum: enum (lease-time | forever) { lease-time:0, forever:0xffffffff }
, time: time
 }">BOOTP 客户端的租约时间：`forever`（默认）表示租约永不过期，`lease-time` 表示使用服务器的 `lease-time`，也可指定时间值。</ArgTableRow>
<ArgTableRow arg="delay-threshold" typ="alt { enum: enum (none) { none:0 }
, time: time
 }">请求必须具有的 seconds-elapsed 字段（`secs`）最小值，达到该值才会被响应。客户端将此字段设置为自开始获取或续租地址以来经过的时间，因此设置阈值后，服务器仅响应已尝试相应时长的客户端，例如让另一台服务器先响应。设置为 `none` 时，响应所有请求。默认值：none。</ArgTableRow>
<ArgTableRow arg="server-address" typ="ipAddr">服务器用作自身标识的地址：回复从该地址发出，并将其作为服务器标识符（option 54）携带。未设置时，使用服务器接口的地址。当接口有多个地址时设置此项。</ArgTableRow>
<ArgTableRow arg="add-arp" typ="bool">是否为每个已绑定租约的地址添加永久 ARP 条目，该条目在 `/ip/arp` 中显示 `H` 标志。当接口自身不解析 ARP 时使用，例如 ARP 模式为 `reply-only`。默认：否。</ArgTableRow>
<ArgTableRow arg="add-dns-entries" typ="bool">
是否为每个已绑定租约的地址添加动态 DNS 条目（`/ip/dns/static`，类型 A）。条目名称为客户端发送的主机名（选项 12）后接 `add-dns-entries-suffix`，其 TTL 为租约时间。路由器的 DNS 解析器会解析这些名称。默认：否。

每个不同的名称只创建一个条目。如果多个已绑定租约发送相同的主机名，则仅创建第一个条目。之后同名租约不会替换它，也不会新增条目。被跳过的添加操作会记录在 `dhcp,debug` 主题中：

```text
dhcp,debug <server> failed to add dns entry for IP <address>: entry exists
```

条目属于创建它的租约。当该租约被释放或过期时，条目会被移除；具有相同名称的另一个租约会在其下一次续租时重新创建它。为每台设备分配唯一的主机名，使其拥有独立的 DNS 名称。
</ArgTableRow>
<ArgTableRow arg="add-dns-entries-suffix" typ="string">在由 `add-dns-entries` 创建的 DNS 条目中追加到客户端主机名后的域，例如 `laptop.lan`。仅与 `add-dns-entries=yes` 一起使用。当网络没有 `domain` 时，服务器还会将此后缀作为域名（option 15）发送。不能为空。默认：lan。</ArgTableRow>
<ArgTableRow arg="authoritative" typ="enum (no | after-10sec-delay | after-2sec-delay | yes)">
服务器对无法分配的地址所发请求的应答方式，使这类客户端能更快地重新发起请求：
- `yes`（默认）- 以 DHCPNAK 应答。
- `no` - 忽略针对这类地址的广播请求（例如来自正在重新绑定（rebinding）的客户端的请求），以便其他服务器可以应答这些请求。
- `after-2sec-delay`、`after-10sec-delay` - 对于广播请求，当请求的 `secs` 字段低于 2 秒或 10 秒时按 `no` 处理，超过该时间后按 `yes` 处理。若要忽略低于某个阈值的所有请求，请使用 `delay-threshold`。
单播续租请求始终会被应答：当所请求的地址无法分配时以 DHCPNAK 应答，当该地址在地址池中空闲时则以新的租约应答。
</ArgTableRow>
<ArgTableRow arg="always-broadcast" typ="bool">是否在客户端未设置广播标志时仍广播回复。设为 `no` 时，回复遵循客户端的广播标志。默认值：no。</ArgTableRow>
<ArgTableRow arg="use-radius" typ="enum (no | yes | accounting)">
是否使用 RADIUS 服务器（`/radius` 中 `service=dhcp` 的条目）来处理租约：
- `no`（默认）- 不使用 RADIUS。
- `yes` - 授权租约并通过 RADIUS 发送计费信息。在服务器等待 RADIUS 回复期间，租约处于 `authorizing` 状态，客户端不会获得地址。
- `accounting` - 仅使用 RADIUS 进行计费。
</ArgTableRow>

<ArgTableRow arg="client-mac-limit" typ="enum (unlimited) { unlimited:0xffffffff }">具有相同 MAC 地址的客户端可获取的最大租约数量。默认值：无限制。</ArgTableRow>
<ArgTableRow arg="conflict-detection" typ="bool">在提供地址之前是否使用 ARP 和 ICMP 检查该地址。当其他主机应答时，服务器会记录一条警告日志，在租约时间内将该地址保留为状态为 `conflict` 的租约，并提供另一个空闲地址。不会检查静态租约的地址。默认：yes。</ArgTableRow>
<ArgTableRow arg="use-framed-as-classless" typ="bool">是否将从 RADIUS 收到的 Framed-Route 属性作为无类别静态路由（选项 121）发送给客户端。当同时收到 Framed-Route 和 Classless-Static-Route 时，使用 Classless-Static-Route。默认：yes。</ArgTableRow>
<ArgTableRow arg="use-reconfigure" typ="bool">服务器是否支持 Reconfigure（FORCERENEW）消息。启用后，服务器会向请求密钥的客户端提供重新配置密钥，例如带有 `allow-reconfigure=yes` 的 RouterOS DHCP Client，租约的 `send-reconfigure` 命令会让此类客户端续订租约。Reconfigure 消息仅由该命令发送，不会在服务器或网络设置更改时发送。未启用此设置时，客户端不会获得密钥，且 `send-reconfigure` 会被拒绝。默认：no。</ArgTableRow>
<ArgTableRow arg="lease-script" typ="alt { script: string
 }">
租约绑定时以及释放或过期时运行的脚本。该脚本接收以下变量：
- `leaseBound` - 租约绑定时为 `1`，释放或过期时为 `0`。
- `leaseServerName` - DHCP Server 的名称。
- `leaseActMAC` - 客户端的 MAC 地址。
- `leaseActIP` - 租约的 IP 地址。
- `lease-hostname` - 客户端发送的主机名。
- `lease-options` - 发送给客户端的选项数组，以选项代码为索引。
- `lease-agent-circuit-id`、`lease-agent-remote-id` - 来自中继代理信息选项（选项 82）的 Circuit ID 和 Remote ID，前提是请求经由添加该选项的中继到达。
</ArgTableRow>

<ArgTableRow arg="insert-queue-before" typ="enum (first | bottom) { first:0, bottom:0xffffffff }">为带 `rate-limit` 的租约创建的动态简单队列的放置位置：`first`（默认）放在 `/queue/simple` 顶部，`bottom` 放在末尾，或放在指定名称的队列之前。</ArgTableRow>
<ArgTableRow arg="parent-queue" typ="enum (none) { none:0 }">为带 `rate-limit` 的租约创建的动态简单队列的父队列。默认：无。</ArgTableRow>
<ArgTableRow arg="dhcp-option-set" typ="enum (none)">要发送给此服务器客户端的选项集（`/ip/dhcp-server/option/sets`）。租约的选项优先于服务器的选项，服务器的选项优先于网络的选项。默认：无。</ArgTableRow>
<ArgTableRow arg="address-lists" typ="multi { array-id, address-list: string
 }">防火墙地址列表，每个绑定租约的地址会作为动态条目添加到这些列表中。租约结束时，该条目会被移除。静态租约的 `address-lists` 会针对该租约覆盖这些列表。</ArgTableRow>
<ArgTableRow arg="allow-dual-stack-queue" typ="bool">同一客户端的租约和 DHCPv6 绑定是否共用一个动态简单队列，该队列随后同时包含 IPv4 和 IPv6 地址。客户端通过其 MAC 地址和 DUID 识别。DHCPv6 Server 也必须启用此设置。默认值：yes。</ArgTableRow>
<ArgTableRow arg="support-broadband-tr101" typ="bool">按照 RFC 4679 和 The Broadband Forum TR-101 的说明，将额外的 Option 82 子选项传递给 RADIUS 服务器</ArgTableRow>
<ArgTableRow arg="ipv6-only-preferred" typ="bool">是否向请求该选项的客户端发送 IPv6-Only Preferred 选项（选项 108，RFC 8925）。请求该选项的客户端将不会获得 IPv4 地址：提供的响应中包含该选项但不包含地址，因此支持该选项的客户端仅使用 IPv6。该选项携带的等待时间为 0 秒，RFC 8925 客户端会将其提升至最低 300 秒后再重新尝试 IPv4。默认：否。</ArgTableRow>
</ArgTable>
