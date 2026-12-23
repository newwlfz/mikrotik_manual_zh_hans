---
sidebar_key: "cli-reference/ip/dhcp-server/lease"
title: "lease"
source: https://manual.mikrotik.com/docs/cli-reference/ip/dhcp-server/lease
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/dhcp-server/lease 
**类型：** Directory

DHCP Server 的租约。客户端从地址池获取地址时创建动态租约；静态租约可为特定客户端指定固定地址、地址池或专属设置。详情请参阅 [DHCP Server](/docs/cli-reference/ip/dhcp-server/docs/network-management/dhcp/server)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该租约已禁用。</ArgTableRow>
<ArgTableRow arg="R" typ="radius">该租约由 RADIUS 服务器分配。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">该租约为动态租约：它是在客户端从地址池获取地址时创建的。使用 `make-static` 将其转换为静态租约。</ArgTableRow>
<ArgTableRow arg="B" typ="blocked">客户端已被阻止（`block-access=yes`），不会收到服务器的回复。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="alt { ip-address: ipAddr
, pool: enum
 }">静态租约的 IP 地址，或用于为客户端分配地址的 IP 地址池名称。使用 `0.0.0.0` 时，使用服务器的地址池。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">静态租约所对应的客户端的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="use-src-mac" typ="bool">是否通过客户端数据包的源 MAC 地址来识别客户端，而不是通过 DHCP 报文的客户端硬件地址字段（`chaddr`）来识别。</ArgTableRow>
<ArgTableRow arg="client-id" typ="string">静态租约所对应的客户端的客户端标识符（option 61），格式如 `active-client-id` 中所示，例如 `1:4e:97:a1:4c:d1:38`。</ArgTableRow>
<ArgTableRow arg="rate-limit" typ="string">
客户端的带宽限制，格式为 `rx-rate[/tx-rate] [rx-burst-rate[/tx-burst-rate] [rx-burst-threshold[/tx-burst-threshold] [rx-burst-time[/tx-burst-time]]]]`。速率单位为比特每秒，可带可选后缀 `k` 或 `M`，未指定的 tx 值取自对应的 rx 值。只有静态租约可以设置速率限制。
服务器会为该租约的地址创建一个名为 `dhcp-ds<hostname/MAC>` 的动态简单队列，并将此限制分别用作 `limit-at` 和 `max-limit`。
</ArgTableRow>
<ArgTableRow arg="routes" typ="object { route: composite { dst-address: address (flags=4/)
, gateway: [ composite { gateway: address (flags=46ivL)
, distance: [ num [1 .. 255]]
 }]
 }
 }">租约绑定期间服务器添加的路由，格式为以逗号分隔的 `dst-address/mask gateway distance` 条目，例如 `10.77.0.0/24 172.31.255.105 5`。</ArgTableRow>
<ArgTableRow arg="insert-queue-before" typ="enum (bottom | first) { bottom:0xffffffff, first:0 }">为此租约创建的动态 simple queue 放置在何处：`first`（默认）位于 `/queue/simple` 顶部，`bottom` 位于末尾，或放置在指定名称的队列之前。</ArgTableRow>
<ArgTableRow arg="parent-queue" typ="enum (none) { none:0 }">为此租约创建的动态简单队列的父级。默认：none。</ArgTableRow>
<ArgTableRow arg="queue-type" typ="enum">为此租约创建的动态简单队列的队列类型。</ArgTableRow>
<ArgTableRow arg="address-lists" typ="multi { array-id, address-list: string
 }">分配给租约的地址在租约绑定期间所加入的防火墙地址列表。设置后，这些列表会覆盖该租约所在 DHCP Server 的 `address-lists`：仅使用租约自身的列表。</ArgTableRow>
<ArgTableRow arg="server" typ="enum (all) { all:0 }">租约所属的 DHCP Server。使用 `all` 时，该静态租约在所有服务器上均有效。</ArgTableRow>
<ArgTableRow arg="block-access" typ="bool">是否阻止客户端：服务器不响应客户端，且租约获得 `B` 标记。默认：否。</ArgTableRow>
<ArgTableRow arg="allow-dual-stack-queue" typ="bool">该租约是否与同一客户端的 DHCPv6 绑定共用一个动态简单队列，此时该队列将同时包含 IPv4 和 IPv6 地址。默认值：yes。</ArgTableRow>
<ArgTableRow arg="lease-time" typ="time">此客户端的租约时间。未设置或设置为 `0s` 时，使用服务器的 `lease-time`。</ArgTableRow>
<ArgTableRow arg="always-broadcast" typ="bool">是否向此客户端广播响应，即使该客户端未设置广播标志。默认值：no。</ArgTableRow>
<ArgTableRow arg="dhcp-option" typ="multi { array-id, option: enum
 }">要发送给此客户端的选项（`/ip/dhcp-server/option`）。这些选项的优先级高于服务器和网络的选项。</ArgTableRow>
<ArgTableRow arg="dhcp-option-set" typ="enum (none)">要发送给该客户端的选项集（`/ip/dhcp-server/option/sets`）。其优先级高于服务器和网络的选项。</ArgTableRow>
<ArgTableRow arg="agent-circuit-id" typ="string">设置后，即使 MAC 地址或客户端 ID 不同，租约也会匹配其中继代理信息（选项 82）包含此 circuit ID 的请求。</ArgTableRow>
<ArgTableRow arg="agent-remote-id" typ="string">设置后，即使 MAC 地址或客户端 ID 不同，租约也会匹配其中继代理信息（选项 82）包含此 remote ID 的请求。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="status" typ="enum (waiting | testing | declined | offered | bound | authorizing | conflict) { waiting:0, testing:1, declined:2, offered:3, bound:4, authorizing:5 }">
租约状态：
- `waiting` - 未使用的静态租约。
- `testing` - 服务器正在检查地址是否存在冲突（`conflict-detection`）。
- `offered` - 服务器已提供地址，正在等待客户端的请求。
- `bound` - 客户端正在使用该地址。
- `authorizing` - 服务器正在等待 RADIUS 服务器的回复。
- `conflict` - 另一台主机已在使用该地址。租约在租约时间内保持该地址不可用；当另一台主机不再响应时，`check-status` 会释放该地址。
- `declined` - 客户端通过 DHCPDECLINE 消息拒绝了该地址。
</ArgTableRow>
<ArgTableRow arg="expires-after" typ="time">租约到期剩余时间。</ArgTableRow>
<ArgTableRow arg="last-seen" typ="alt { symbolic-names: enum (never | sometime) { never:0xffffffff, sometime:0xfffffffe }
, time: time
 }">服务器上次收到客户端请求后经过的时间，或 `never`。</ArgTableRow>
<ArgTableRow arg="age" typ="time">自租约创建以来经过的时间。</ArgTableRow>
<ArgTableRow arg="active-address" typ="ipAddr">客户端使用的 IP 地址。</ArgTableRow>
<ArgTableRow arg="active-mac-address" typ="macAddr">使用该租约的客户端的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="active-client-id" typ="string">使用该租约的客户端的客户端标识符（option 61）。</ArgTableRow>
<ArgTableRow arg="active-server" typ="enum">为客户端提供服务的 DHCP Server。</ArgTableRow>
<ArgTableRow arg="active-agent-circuit-id" typ="string">客户端请求中来自中继代理信息（option 82）的 Circuit ID，以十六进制表示。</ArgTableRow>
<ArgTableRow arg="active-agent-remote-id" typ="string">客户端请求中继代理信息（option 82）中的 Remote ID，以十六进制表示。</ArgTableRow>
<ArgTableRow arg="active-agent-circuit-id-ascii" typ="string">客户端请求中继代理信息（option 82）中的 Circuit ID，以文本形式表示。</ArgTableRow>
<ArgTableRow arg="active-agent-remote-id-ascii" typ="string">客户端请求中继代理信息（option 82）中的 Remote ID，以文本形式表示。</ArgTableRow>
<ArgTableRow arg="host-name" typ="string">客户端发送的主机名（option 12）。</ArgTableRow>
<ArgTableRow arg="class-id" typ="string">最近一次收到的 DHCP 请求中的 DHCP option 60</ArgTableRow>
<ArgTableRow arg="src-mac-address" typ="macAddr">客户端最近一次请求的源 MAC 地址。</ArgTableRow>
<ArgTableRow arg="reconfigure-key" typ="string">客户端绑定后，服务器在响应中提供给客户端、用于验证 Reconfigure 消息的密钥（RFC 6704，HMAC-MD5）。需在服务器上启用 `use-reconfigure`。</ArgTableRow>
<ArgTableRow arg="reconfigure-last-sent" typ="string">发送给客户端的最近一条 Reconfigure 消息的重放检测计数器。每发送一条 Reconfigure 消息，该计数器递增。</ArgTableRow>
<ArgTableRow arg="reconfigure-status" typ="string"></ArgTableRow>
</ArgTable>
