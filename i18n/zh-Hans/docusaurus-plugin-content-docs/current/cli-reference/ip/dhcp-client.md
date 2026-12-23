---
sidebar_key: "cli-reference/ip/dhcp-client"
title: "dhcp-client"
source: https://manual.mikrotik.com/docs/cli-reference/ip/dhcp-client
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/dhcp-client 
**类型：** Directory

DHCP Client 从 DHCP Server 获取接口的 IPv4 地址和网络设置。概述和配置示例请参阅 [DHCP Client](/docs/cli-reference/ip/docs/network-management/dhcp/client)。DHCP 的工作原理请参阅 [DHCP](/docs/network-management/dhcp)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">DHCP Client 已禁用。</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">DHCP Client 配置无效。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">DHCP Client 是动态创建的。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">DHCP Client 的名称。如果未设置，RouterOS 会生成一个名称，例如 `client1`。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">DHCP Client 运行的接口。收到的 IP 地址会作为动态地址添加到该接口。</ArgTableRow>
<ArgTableRow arg="add-default-route" typ="enum (no | yes | special-classless)">
将从 DHCP Server 收到的哪些路由添加到路由表。
- `yes`（默认）：当服务器发送无类静态路由（option 121）时添加这些路由，否则添加一条经由所收到网关（option 3）的默认路由。当 option 121 存在时，忽略 option 3 中的网关。
- `special-classless`：同时添加无类静态路由和一条经由所收到网关的默认路由。
- `no`：不添加路由。
</ArgTableRow>
<ArgTableRow arg="default-route-distance" typ="num">客户端添加的路由的距离。默认值：1。</ArgTableRow>
<ArgTableRow arg="default-route-tables" typ="object { table: alt { table-distance: composite { table: alt { table-default: enum (default) { default:0xffffffff }
, table: enum
 }
, distance: num [1 .. 255]
 }
, table: alt { table-default: enum (default) { default:0xffffffff }
, table: enum
 }
 }
 }">要将路由添加到其中的路由表，格式为 `table` 或 `table:distance` 条目。此处指定的距离会针对该表覆盖 `default-route-distance`。`default` 为主路由表；当客户端接口属于某个 VRF 时，则为该 VRF 的路由表。默认值：default。</ArgTableRow>
<ArgTableRow arg="check-gateway" typ="enum (none | arp | ping | bfd)">对客户端添加的路由所设置的网关检查方式（`none`、`arp`、`ping` 或 `bfd`），因此仅当路由的网关有响应时才会使用该路由。详情请参阅[网关可达性](/docs/user-guides/routing-and-networking-protocols/routing-decision)。默认：none。</ArgTableRow>
<ArgTableRow arg="use-peer-dns" typ="bool">是否使用从 DHCP Server 接收的 DNS 服务器。这些服务器会添加到 DNS 解析器的动态服务器列表中（`/ip/dns`）。默认：yes。</ArgTableRow>
<ArgTableRow arg="use-peer-ntp" typ="bool">是否使用从 DHCP Server 接收的 NTP 服务器。这些服务器会作为动态条目添加到 NTP 客户端服务器列表中（`/system/ntp/client/servers`）。默认：yes。</ArgTableRow>
<ArgTableRow arg="allow-reconfigure" typ="bool">是否接受来自 DHCP Server 的 Reconfigure（FORCERENEW）消息。启用后，客户端在绑定地址时请求 reconfigure 密钥，服务器在其应答中发送该密钥。该密钥用于验证服务器发送的 Reconfigure 消息（RFC 6704，HMAC-MD5）。收到 Reconfigure 消息后，客户端立即续订其租约。服务器只能向绑定时已启用此设置的客户端发送 Reconfigure 消息。默认：no。</ArgTableRow>
<ArgTableRow arg="vlan-priority" typ="num">在客户端发送的数据包的 VLAN 头部中设置的优先级代码点（PCP，0-7）。仅当客户端运行在 VLAN 接口上时适用。</ArgTableRow>
<ArgTableRow arg="dscp" typ="num">在客户端发送的数据包的 IP 头部中设置的 DSCP 值（0-63）。未设置时，数据包以 DSCP 0 发送。</ArgTableRow>
<ArgTableRow arg="use-broadcast" typ="enum (always | never | both)">
客户端是否在 DHCPDISCOVER 和 DHCPREQUEST 消息中设置广播标志，该标志请求服务器广播其回复。续租请求以单播方式发送，从不设置该标志。
- `both`（默认）- 在获取地址的前 15 秒内设置该标志，之后不再设置。
- `always` - 始终设置该标志。
- `never` - 从不设置该标志。
</ArgTableRow>
<ArgTableRow arg="dhcp-options" typ="multi { array-id, option: enum
 }">客户端发送给 DHCP 服务器的选项，按名称从 `/ip/dhcp-client/option` 中选择。预定义的 `clientid` 和 `clientid_duid` 选项均使用代码 61：`clientid` 通过其接口的 MAC 地址标识客户端，`clientid_duid` 通过路由器的 DUID（RFC 4361）标识客户端，该 DUID 与 DHCPv6 客户端使用的 DUID 相同。默认：hostname,clientid。</ArgTableRow>
<ArgTableRow arg="script" typ="alt { script: string
 }">
当客户端获得租约以及丢失或释放租约时运行的脚本。该脚本会接收以下变量：
- `bound` - 获取到租约时为 `1`，丢失或释放租约时为 `0`。
- `server-address` - DHCP 服务器的 IP 地址。
- `lease-address` - 租约中的 IP 地址。
- `interface` - 客户端接口的名称。
- `gateway-address` - 从服务器接收到的网关。
- `vendor-specific` - 从服务器接收到的厂商特定信息选项（option 43）的值。
- `lease-options` - 从服务器接收到的选项数组，以选项代码为索引。二进制选项的值为十六进制字符串。
</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="custom-source-mac-address" typ="macAddr">DHCP 客户端使用的自定义源 MAC 地址。</ArgTableRow>
<ArgTableRow arg="custom-hostname-suffix" typ="string">追加到发送给 DHCP 服务器的主机名后的后缀。</ArgTableRow>
<ArgTableRow arg="status" typ="enum (stopped | searching... | requesting... | bound | renewing... | rebinding... | error) { stopped:0, searching...:1, requesting...:2, bound:3, renewing...:4, rebinding...:5, error:6 }">
客户端的当前状态：
- `searching...` - 正在发送 DHCPDISCOVER 消息并等待提供。
- `requesting...` - 正在请求已提供的地址。
- `bound` - 客户端已获得租约。
- `renewing...` - 从租约时间的一半开始，向签发租约的服务器续订租约。
- `rebinding...` - 服务器未响应续订请求。从租约时间的 87.5% 开始，向任意服务器请求租约。
- `stopped` - 客户端已禁用。
- `error` - 客户端无法运行。
</ArgTableRow>
<ArgTableRow arg="address" typ="composite { address: ipAddr
, netmask: num [ .. 32]
 }">从 DHCP server 接收的 IP 地址和前缀长度。</ArgTableRow>
<ArgTableRow arg="netmask" typ="ipAddr">从 DHCP server 接收的子网掩码。</ArgTableRow>
<ArgTableRow arg="gateway" typ="ipAddr">从 DHCP server 接收的网关（选项 3）。</ArgTableRow>
<ArgTableRow arg="dhcp-server" typ="ipAddr">签发该租约的 DHCP server 的 IP 地址。</ArgTableRow>
<ArgTableRow arg="primary-dns" typ="ipAddr">从 DHCP Server 接收的第一个 DNS 服务器。</ArgTableRow>
<ArgTableRow arg="secondary-dns" typ="ipAddr">从 DHCP Server 接收的第二个 DNS 服务器。</ArgTableRow>
<ArgTableRow arg="primary-ntp" typ="ipAddr">从 DHCP Server 接收的第一个 NTP 服务器。</ArgTableRow>
<ArgTableRow arg="secondary-ntp" typ="ipAddr">从 DHCP Server 接收的第二个 NTP 服务器。</ArgTableRow>
<ArgTableRow arg="cmr-address" typ="ipAddr"></ArgTableRow>
<ArgTableRow arg="caps-managers" typ="multi { ip: ipAddr
 }">从 DHCP server 接收的 CAPsMAN 地址（选项 138）。</ArgTableRow>
<ArgTableRow arg="reconfigure-key" typ="string">从 DHCP server 接收的密钥，用于认证其 Reconfigure 消息（RFC 6704，HMAC-MD5）。仅在启用 `allow-reconfigure` 时设置。</ArgTableRow>
<ArgTableRow arg="reconfigure-last-counter" typ="string">最近一条从 DHCP server 接受的 Reconfigure 消息的重放检测计数器。客户端绑定时从 0 开始，并随每条 Reconfigure 消息递增。</ArgTableRow>
<ArgTableRow arg="expires-after" typ="time">租约到期剩余时间。</ArgTableRow>
</ArgTable>
