---
sidebar_key: "cli-reference/ip/cloud"
title: "cloud"
source: https://manual.mikrotik.com/docs/cli-reference/ip/cloud
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/cloud 
**类型：** Settings Directory

MikroTik 云服务的设置：DDNS 名称、启动时的时间更新和 Back To Home（远程回家）。路由器向 `cloud2.mikrotik.com` 的 UDP 端口 15252 发送请求。概述和示例请参阅 [Cloud](/docs/cli-reference/ip/cloud) 和 [Back To Home](/docs/network-management/cloud/back-to-home)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="ddns-enabled" typ="enum (auto | yes)">
路由器是否向云服务器注册 DNS 名称（`dns-name`）并使其持续指向路由器的公网地址。
- `auto`（默认）- 仅当 Back To Home 启用（`back-to-home-vpn=enabled`）时才开启 DDNS。DDNS 关闭时，路由器会请求云服务器删除该名称，名称将在几分钟内停止解析。
- `yes` - DDNS 始终开启。位于 NAT 后时，路由器每分钟发送一次更新。
</ArgTableRow>
<ArgTableRow arg="ddns-update-interval" typ="alt { ddns-update-interval: enum (none) { none:0 }
, ddns-update-interval: time [1m .. ]
 }">路由器向云服务器发送 DDNS 更新的间隔，此外还会发送路由器自行决定发送的更新。设置为 `none` 时，路由器仅发送自行决定的更新；位于 NAT 后时，即每分钟一次。最小值：1 分钟。默认值：none。</ArgTableRow>
<ArgTableRow arg="update-time" typ="bool">路由器启动时是否从云服务器设置时钟。仅当 NTP 客户端（`/system/ntp/client`）禁用时才会这样做，`ddns-enabled=auto` 时也是如此，并记录日志 `cloud change time <old> => <new>`。DDNS 更新和 `force-update` 不会设置时钟。时区由 `/system/clock` 中的 `time-zone-autodetect` 单独设置。默认值：yes。</ArgTableRow>
<ArgTableRow arg="back-to-home-vpn" typ="enum (revoked-and-disabled | enabled)" syscap="cloud-vpn">
Back To Home 是否运行。
- `revoked-and-disabled`（默认）- Back To Home 关闭。设置该值会移除 `back-to-home-vpn` 接口及其对等体、地址和动态防火墙规则，以及 [`back-to-home-user`](/docs/cli-reference/ip/cloud/back-to-home-user) 中的所有用户，并请求云服务器删除 `vpn-dns-name`。再次启用 Back To Home 会创建新密钥和新端口，因此每个客户端都需要新配置。
- `enabled` - 创建 WireGuard 接口 `back-to-home-vpn`，配置地址 192.168.216.1/24 和 fc00:0:0:216::1/64，添加动态防火墙和 NAT 规则，注册 `vpn-dns-name`；当无法直接访问路由器时，连接到中继。使用 `ddns-enabled=auto` 时，DDNS 也会开启。
</ArgTableRow>
<ArgTableRow arg="vpn-prefer-relay-code" typ="string" syscap="cloud-vpn">要使用的中继区域代码，取自 `vpn-relay-regions`，例如 `EUR1`。为空时，路由器使用往返时间最短的中继（`vpn-relay-rtts`）。默认：空。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="public-address" typ="ipAddr">云服务器所看到的该路由器的公网 IPv4 地址，即路由器请求的源地址。位于 NAT 后面时，该地址为 NAT 设备的地址。在收到云服务器的首次回复后显示，即使只运行时间更新时也会显示。</ArgTableRow>
<ArgTableRow arg="public-address-ipv6" typ="ip6Addr">云服务器所看到的该路由器的公网 IPv6 地址。当路由器通过 IPv6 访问云服务器时显示。</ArgTableRow>
<ArgTableRow arg="dns-name" typ="string">路由器的 DNS 名称：小写的序列号后接 `.sn.mynetname.net`。在名称注册后显示。该名称解析为 `public-address`，或在 [`advanced`](/docs/cli-reference/ip/cloud/advanced) 中设置 `use-local-address=yes` 时解析为路由器的本地地址，生存时间为 60 秒。</ArgTableRow>
<ArgTableRow arg="status" typ="string">
发往云服务器的上次请求的状态，例如：
- `updating...` - 路由器已发送请求并正在等待回复。若未收到回复，它会以不断增大的间隔持续重试。
- `updated` - 云服务器已确认上次请求。
- `failed to connect` - 云服务器未响应。
</ArgTableRow>
<ArgTableRow arg="vpn-dns-name" typ="string" syscap="cloud-vpn">Back To Home 端点的 DNS 名称：小写的序列号后接 `.vpn.mynetname.net`。该名称解析为路由器的公网地址；如果无法直接访问路由器，则解析为路由器使用的中继。客户端配置将其用作端点。</ArgTableRow>
<ArgTableRow arg="vpn-port" typ="num" syscap="cloud-vpn">`back-to-home-vpn` WireGuard 接口的 UDP 端口。启用 Back To Home 时由路由器选择。</ArgTableRow>
<ArgTableRow arg="vpn-status" typ="string" syscap="cloud-vpn">Back To Home 的状态，例如 `running`。</ArgTableRow>
<ArgTableRow arg="vpn-relay-rtts" typ="multi { code: string
 }" syscap="cloud-vpn">到各中继区域的 IPv4 和 IPv6 往返时间，例如 `EUR1(ip4: 0.976ms, ip6: timeout)`。</ArgTableRow>
<ArgTableRow arg="vpn-relay-ipv4-status" typ="string" syscap="cloud-vpn">客户端如何通过 IPv4 访问路由器：当客户端能够连接到路由器的公网地址时，显示为 `reachable directly (region: EUR1 ip: <relay address> rtt: 0.761ms)`；当客户端通过中继连接时，显示为 `reachable via relay (region: EUR1 ...)`。</ArgTableRow>
<ArgTableRow arg="vpn-relay-ipv6-status" typ="string" syscap="cloud-vpn">客户端如何通过 IPv6 访问路由器，格式与 `vpn-relay-ipv4-status` 相同，例如在路由器没有 IPv6 互联网访问权限时显示 `connecting (...)`。</ArgTableRow>
<ArgTableRow arg="vpn-relay-regions" typ="multi { code: string
 }" syscap="cloud-vpn">路由器可使用的中继区域，例如 `EUR1` 和 `USA1`。在 `vpn-prefer-relay-code` 中使用此列表中的代码。</ArgTableRow>
<ArgTableRow arg="vpn-relay-addresses" typ="multi { address: ipAddr
 }" syscap="cloud-vpn">中继服务器的 IPv4 地址，每个区域一个。</ArgTableRow>
<ArgTableRow arg="vpn-relay-addresses-ipv6" typ="multi { address: ip6Addr
 }" syscap="cloud-vpn">中继服务器的 IPv6 地址，每个区域一个。</ArgTableRow>
<ArgTableRow arg="vpn-private-key" typ="string" syscap="cloud-vpn">`back-to-home-vpn` WireGuard 接口的私钥。</ArgTableRow>
<ArgTableRow arg="vpn-public-key" typ="string" syscap="cloud-vpn">`back-to-home-vpn` WireGuard 接口的公钥。客户端配置将其用作路由器对端的密钥。</ArgTableRow>
<ArgTableRow arg="vpn-peer-private-key" typ="string" syscap="cloud-vpn">`vpn-wireguard-client-config` 中内置客户端配置的私钥。</ArgTableRow>
<ArgTableRow arg="vpn-peer-public-key" typ="string" syscap="cloud-vpn">内置客户端配置的公钥。路由器在 `back-to-home-vpn` 上有一个使用该密钥的动态对等体。</ArgTableRow>
<ArgTableRow arg="vpn-interface" typ="iface_enum" syscap="cloud-vpn">Back To Home 的 WireGuard 接口，即 `back-to-home-vpn`。</ArgTableRow>
<ArgTableRow arg="vpn-wireguard-client-config" typ="string" syscap="cloud-vpn">内置客户端的 WireGuard 配置，包含地址 192.168.216.2 和 fc00:0:0:216::2，以及路由器使用的 DNS 服务器。在一台设备上的 WireGuard 应用中导入该配置。如需更多设备，请在 [`back-to-home-user`](/docs/cli-reference/ip/cloud/back-to-home-user) 中添加用户。</ArgTableRow>
<ArgTableRow arg="vpn-wireguard-client-config-qrcode" typ="pic" syscap="cloud-vpn">将 `vpn-wireguard-client-config` 生成为二维码，供手机上的 WireGuard 应用使用。</ArgTableRow>
<ArgTableRow arg="warning" typ="string">针对路由器设置的警告，例如 `Router is behind a NAT. Remote connection might not work.` 仅在存在警告时显示。</ArgTableRow>
</ArgTable>
