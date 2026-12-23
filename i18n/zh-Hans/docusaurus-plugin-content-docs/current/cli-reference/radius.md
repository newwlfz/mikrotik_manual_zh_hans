---
sidebar_key: "cli-reference/radius"
title: "radius"
source: https://manual.mikrotik.com/docs/cli-reference/radius
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## radius 
**类型：** Directory

路由器服务用于认证和计费的 RADIUS 服务器。条目按列表顺序使用。完整指南请参阅 [RADIUS](/docs/cli-reference/radius)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该条目已禁用，不会被使用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="service" typ="ubit (ppp, login, hotspot, wireless, dhcp, ipsec, dot1x)">
使用此服务器的 Router 服务。每个服务也各有自己的设置来启用 RADIUS。
- `ppp` - PPP 服务器。
- `login` - Router 用户。
- `hotspot` - HotSpot。
- `wireless` - 无线客户端认证。
- `dhcp` - DHCP Server。设备的 MAC 地址作为 User-Name 发送。
- `ipsec` - IPsec 客户端认证。
- `dot1x` - Dot1X。
</ArgTableRow>
<ArgTableRow arg="called-id" typ="string">该条目仅用于具有此 Called-Station-Id 的请求。对于 PPPoE，它是服务名称；对于 PPTP 和 L2TP，它是服务器的 IP 地址。空值匹配所有请求。默认值：空。</ArgTableRow>
<ArgTableRow arg="domain" typ="string">该条目仅用于登录名中包含此域名的用户（`DOMAIN\name` 或 `name@domain`）。空值匹配所有用户。默认值：空。</ArgTableRow>
<ArgTableRow arg="address" typ="address (flags=46v)" mandatory="1">RADIUS 服务器的 IPv4 或 IPv6 地址。使用 IPv6 地址时，路由器会发送 NAS-IPv6-Address 而不是 NAS-IP-Address。若要通过 VRF 访问该服务器，请添加 VRF 名称：`address@vrf`。</ArgTableRow>
<ArgTableRow arg="secret" typ="string">路由器与服务器之间的共享密钥。使用 `protocol=radsec` 时不使用此参数。该参数为[敏感](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)参数。</ArgTableRow>
<ArgTableRow arg="authentication-port" typ="num">服务器用于认证请求的 UDP 端口。使用 `protocol=radsec` 时不使用。取值范围：1..65535。默认值：1812。</ArgTableRow>
<ArgTableRow arg="accounting-port" typ="num">服务器用于计费请求的 UDP 端口。使用 `protocol=radsec` 时不使用。取值范围：1..65535。默认值：1813。</ArgTableRow>
<ArgTableRow arg="timeout" typ="time">收到应答前再次发送请求的等待时间。默认值：1100ms。</ArgTableRow>
<ArgTableRow arg="radsec-timeout" typ="time">通过 RadSec 收到应答前再次发送请求的等待时间。默认值：3300ms。</ArgTableRow>
<ArgTableRow arg="accounting-backup" typ="bool">
服务器是否获取计费请求的副本。
- `no`（默认）- 按列表顺序，该条目用于认证和计费。
- `yes` - 除应答的条目外，该条目还会获取其服务的每个计费请求的副本。它不接收认证请求。
</ArgTableRow>
<ArgTableRow arg="realm" typ="string">该条目 Access-Requests 中 Mikrotik-Realm 属性的值。若未设置，该属性使用用户名的域；当用户名没有域时，不发送该属性。默认值：空。</ArgTableRow>
<ArgTableRow arg="src-address" typ="alt { ip-address: ipAddr
, ipv6-address: ip6Addr
 }">发送到服务器的数据包的源 IPv4 或 IPv6 地址。同一地址作为 NAS-IP-Address 发送。默认：未设置，由路由器选择地址。</ArgTableRow>
<ArgTableRow arg="protocol" typ="enum (udp | radsec)">
请求的传输方式。
- `udp`（默认）- 基于 UDP 的 RADIUS，发送到 `authentication-port` 和 `accounting-port`。
- `radsec` - 基于 TLS 的 RADIUS，发送到 TCP 端口 2083。需要 `certificate`。
</ArgTableRow>
<ArgTableRow arg="certificate" typ="enum (none) { none:0 }">用于 `protocol=radsec` 的客户端证书及其私钥。服务器的证书颁发机构必须是路由器上受信任的证书，并且服务器的证书必须包含 `address` 的值。默认：无。</ArgTableRow>
<ArgTableRow arg="require-message-auth" typ="enum (no | yes-for-request-resp)">
Access-Request 的应答是否必须包含 Message-Authenticator 属性。无论取哪个值，路由器都会将该属性添加到每个 Access-Request。
- `yes-for-request-resp`（默认）- 不含该属性的应答将被丢弃并计入 `bad-replies`。
- `no` - 接受不含该属性的应答。
</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="status" typ="string">条目最近一次连接错误，例如 `error: Connection refused`。使用 `protocol=radsec` 时，TLS 连接的状态：`connecting`、`performing TLS handshake`、`TLS connected`，或错误，例如 `connect:Connection refused` 或 `client certificate required`。</ArgTableRow>
</ArgTable>
