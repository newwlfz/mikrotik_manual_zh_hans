---
sidebar_key: "cli-reference/ppp/profile"
sidebar_position: 4
title: "profile"
source: https://manual.mikrotik.com/docs/cli-reference/ppp/profile
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ppp/profile 
**类型：** Directory

PPP 配置文件：由 [`/ppp/secret`](/docs/cli-reference/ppp/secret) 中的用户以及使用该配置文件的 PPP 服务器和客户端共享的设置。完整指南请参阅 [PPP AAA](/docs/authentication-authorization-accounting/ppp-aaa)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default">内置配置文件（`default` 或 `default-encryption`）。无法删除。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">配置文件名称。</ArgTableRow>
<ArgTableRow arg="local-address" typ="alt { pool: enum
, address: ipAddr
 }">隧道内路由器的地址，或为其分配地址的 [IP pool](/docs/cli-reference/ip/pool) 的名称。</ArgTableRow>
<ArgTableRow arg="remote-address" typ="alt { pool: enum
, address: ipAddr
 }">隧道内用户的地址，或为其分配地址的 [IP pool](/docs/cli-reference/ip/pool) 的名称。secret 中的地址优先。</ArgTableRow>
<ArgTableRow arg="remote-ipv6-prefix-pool" typ="enum ()">为每个用户分配前缀的 [IPv6 pool](/docs/cli-reference/ipv6/pool)。路由器会在该用户的接口上通告此前缀，并为其添加路由。默认值：none。</ArgTableRow>
<ArgTableRow arg="remote-ipv6-prefix-reuse" typ="bool">当 `remote-ipv6-prefix-pool` 只包含一个 /64 前缀时，该前缀只能分配给一个 PPP 客户端。设为 `yes` 时，同一前缀会分配给该配置文件的所有客户端。默认值：no。</ArgTableRow>
<ArgTableRow arg="dhcpv6-pd-pool" typ="enum ()">用于前缀委派的 [IPv6 pool](/docs/cli-reference/ipv6/pool)。当用户连接时，路由器会在该用户的接口上添加一个动态 DHCPv6 Server，从该地址池中委派前缀。</ArgTableRow>
<ArgTableRow arg="dhcpv6-use-radius" typ="bool">动态 DHCPv6 Server 的 `use-radius` 值。默认：no。</ArgTableRow>
<ArgTableRow arg="dhcpv6-lease-time" typ="time">动态 DHCPv6 Server 的租约时间。默认：1d。</ArgTableRow>
<ArgTableRow arg="bridge" typ="iface_enum">该用户接口作为端口添加到的网桥。隧道的两端都必须将 PPP 接口加入网桥；详情请参阅 [Bridging and switching](/docs/bridging-and-switching)。</ArgTableRow>
<ArgTableRow arg="bridge-port-priority" typ="num">动态网桥端口的优先级，STP 和 RSTP 用它选择根端口，MSTP 用它选择区域之间的根端口。当网桥设置为 `protocol-mode=none` 时不起作用。范围：0..240。</ArgTableRow>
<ArgTableRow arg="bridge-path-cost" typ="num">动态网桥端口的路径开销（path cost），用于 STP 和 RSTP 选择最佳路径，也用于 MSTP 在区域之间选择最佳路径。当网桥的 `protocol-mode=none` 时，该参数无效。取值范围：1..200000000。</ArgTableRow>
<ArgTableRow arg="bridge-horizon" typ="num">动态网桥端口的水平分割（split-horizon）值。具有相同值的端口之间不会互相转发帧，从而防止网桥环路并隔离流量。取值范围：0..429496729。</ArgTableRow>
<ArgTableRow arg="bridge-learning" typ="enum (default | no | yes) { default:0xffffffff, no:0, yes:1 }">
动态网桥端口上的 MAC 学习。
- `default`（默认）：取 PPP 服务器默认配置文件的值；如果当前就是该配置文件，则为 `yes`。
- `no`：关闭 MAC 学习。
- `yes`：开启 MAC 学习。
</ArgTableRow>
<ArgTableRow arg="bridge-port-vid" typ="num">动态网桥端口的 PVID。仅当网桥上启用 `vlan-filtering=yes` 时生效。取值范围：1..4094。默认值：1。</ArgTableRow>
<ArgTableRow arg="bridge-port-trusted" typ="bool">动态网桥端口是否受信任以用于 DHCP snooping。默认：no。</ArgTableRow>
<ArgTableRow arg="session-timeout" typ="time">会话可保持连接的最长时间。该时间结束后，路由器会断开该用户。默认：未设置，无限制。</ArgTableRow>
<ArgTableRow arg="idle-timeout" typ="time">无流量持续该时间后，路由器会断开该用户。默认：未设置。</ArgTableRow>
<ArgTableRow arg="use-ipv6" typ="enum (default | no | yes | required) { default:0xffffffff, no:0, yes:1, required:2 }">
是否在链路上协商 IPv6。
- `yes`（默认）- 允许 IPv6。
- `no` - 关闭 IPv6。
- `required` - 无 IPv6 时拒绝该链路。
- `default` - 从 PPP 服务器的默认配置文件中取值；如果该配置文件本身就是默认配置文件，则取值为 `no`。
</ArgTableRow>
<ArgTableRow arg="use-mpls" typ="enum (default | no | yes | required) { default:0xffffffff, no:0, yes:1, required:2 }">
是否允许在链路上使用 MPLS。
- `default`（默认）- 从 PPP 服务器的默认配置文件中取值；如果这是该配置文件，则为 `no`。
- `no` - 关闭 MPLS。
- `yes` - 允许 MPLS。
- `required` - 不使用 MPLS 时拒绝该链路。
</ArgTableRow>
<ArgTableRow arg="use-compression" typ="enum (default | no | yes) { default:0xffffffff, no:0, yes:1 }">
是否使用数据压缩。对 OpenVPN 隧道无效。
- `default`（默认）- 从 PPP 服务器的默认配置文件中取值；如果这是该配置文件，则为 `no`。
- `no` - 关闭。
- `yes` - 开启。
</ArgTableRow>
<ArgTableRow arg="use-encryption" typ="enum (default | no | yes | required) { default:0xffffffff, no:0, yes:1, required:2 }">
是否使用数据加密（MPPE）。对 OpenVPN 和 SSTP 隧道无效。
- `default`（默认）- 从 PPP 服务器的默认配置文件中取值；如果这是该配置文件，则为 `no`。
- `no` - 不加密。
- `yes` - 对端支持时使用加密。
- `required` - 不使用加密时拒绝该链路。
</ArgTableRow>
<ArgTableRow arg="only-one" typ="enum (default | no | yes) { default:0xffffffff, no:0, yes:1 }">
用户是否在所有 PPP 服务器上合计只能同时拥有一个会话。也适用于由 RADIUS 服务器认证的用户。
- `default`（默认）- 从 PPP 服务器的默认配置文件中取值；如果这是该配置文件，则为 `no`。
- `no` - 用户可以使用同一名称多次连接。
- `yes` - 第一个连接处于活动状态时，拒绝该用户的第二个连接。
</ArgTableRow>
<ArgTableRow arg="change-tcp-mss" typ="enum (default | no | yes) { default:0xffffffff, no:0, yes:1 }">
路由器是否将 TCP 连接的 MSS 调整为链路的 MTU（仅限 IPv4）。
- `default`（默认）：取 PPP 服务器默认配置文件中的值；如果当前配置文件就是该默认配置文件，则为 `no`。
- `no`：关闭。
- `yes`：开启。
</ArgTableRow>
<ArgTableRow arg="use-upnp" typ="enum (default | no | yes) { default:0xffffffff, no:0, yes:1 }">
是否允许在用户的接口上使用 UPnP。
- `default`（默认）：取 PPP 服务器默认配置文件中的值；如果当前配置文件就是该默认配置文件，则为 `no`。
- `no`：关闭。
- `yes`：开启。
</ArgTableRow>
<ArgTableRow arg="rate-limit" typ="string">该配置文件中每个用户的速率限制，在用户连接时作为动态简单队列应用：`rx-rate[/tx-rate] [rx-burst-rate[/tx-burst-rate] [rx-burst-threshold[/tx-burst-threshold] [rx-burst-time[/tx-burst-time] [priority [rx-rate-min[/tx-rate-min]]]]]]`。速率以路由器为视角：`rx` 表示用户的上传，`tx` 表示用户的下载。速率单位为比特每秒，可选后缀 `k` 或 `M`。格式详情请参阅 [RADIUS](/docs/cli-reference/radius)。</ArgTableRow>
<ArgTableRow arg="insert-queue-before" typ="enum (bottom | first) { bottom:0xffffffff, first:0 }">动态队列在简单队列列表中的位置：`bottom`、`first`，或指定一个队列名称，将动态队列置于该队列之前。</ArgTableRow>
<ArgTableRow arg="parent-queue" typ="enum (none) { none:0 }">成为用户动态队列父队列的简单队列。默认：无。</ArgTableRow>
<ArgTableRow arg="queue-type" typ="composite { upload-queue: enum
, download-queue: enum
 }">动态队列的队列类型，格式为 `upload/download`：前者用于从用户接收的流量，后者用于发送给用户的流量。两者都必须指定。</ArgTableRow>
<ArgTableRow arg="incoming-filter" typ="enum">用于来自用户的数据包的防火墙过滤链。路由器会向链 `ppp` 添加一条跳转到此链的动态规则。只有当另一条链的规则跳转到链 `ppp` 时，才会到达该链。</ArgTableRow>
<ArgTableRow arg="outgoing-filter" typ="enum">用于发往用户的数据包的防火墙过滤链。路由器会向链 `ppp` 添加一条跳转到此链的动态规则。只有当另一条链的规则跳转到链 `ppp` 时，才会到达该链。</ArgTableRow>
<ArgTableRow arg="address-list" typ="multi { address-list: enum
 }">用户连接期间，其地址会被添加到的防火墙地址列表。对于 PPP 客户端，指客户端收到的地址。</ArgTableRow>
<ArgTableRow arg="interface-list" typ="enum">用户连接期间，其接口会被添加到的接口列表。</ArgTableRow>
<ArgTableRow arg="dns-server" typ="multi { address: ipAddr
 }">路由器在 IPCP 协商（RFC 1877）中提供给 PPP 客户端的一个或两个 DNS 服务器 IP 地址。客户端仅在主动请求时才会获得；RouterOS 客户端通过 `use-peer-dns=yes` 请求。</ArgTableRow>
<ArgTableRow arg="wins-server" typ="multi { address: ipAddr
 }">提供给 Windows 客户端的 WINS 服务器 IP 地址。</ArgTableRow>
<ArgTableRow arg="on-up" typ="alt { script: string
 }">用户连接时运行的脚本。可读取变量 `user`、`local-address`、`remote-address`、`caller-id`、`called-id` 和 `interface`。`interface` 包含接口的 ID，而非接口名称。</ArgTableRow>
<ArgTableRow arg="on-down" typ="alt { script: string
 }">用户断开连接时运行的脚本。其变量与 `on-up` 相同。</ArgTableRow>
</ArgTable>
