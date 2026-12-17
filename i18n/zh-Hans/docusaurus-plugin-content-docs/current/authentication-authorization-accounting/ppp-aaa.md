---
sidebar_key: "authentication-authorization-accounting/ppp-aaa"
sidebar_position: 4
title: "PPP AAA"
description: 'PPP users and profiles in RouterOS: create profiles and secrets for PPPoE, L2TP, SSTP and other PPP servers, assign addresses, routes and IPv6 prefixes, limit speed and traffic, filter user traffic, run scripts on connect, and hand authentication over to RADIUS.'
tags:
  - 'ppp'
  - 'aaa'
  - 'radius'
source: https://manual.mikrotik.com/docs/authentication-authorization-accounting/ppp-aaa
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T11:55:27.088Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

RouterOS 的所有 PPP 服务器（[PPPoE](/docs/virtual-private-networks/pppoe)、[L2TP](/docs/virtual-private-networks/l2tp)、[SSTP](/docs/virtual-private-networks/sstp)、[OpenVPN](/docs/virtual-private-networks/openvpn)、[PPTP](/docs/virtual-private-networks/pptp)）共用一个用户数据库：

- `/ppp/secret` 包含用户：名称、密码以及单个用户的设置。
- `/ppp/profile` 包含配置文件：多个用户共享的设置，例如地址、DNS 服务器、速率限制和防火墙链。
- `/ppp/active` 列出已连接的用户。
- `/ppp/aaa` 对在路由器上没有 secret 的用户，将身份验证交给 [RADIUS](/docs/authentication-authorization-accounting/radius) 服务器。

示例使用 L2TP 服务器。配置文件与 secret 在其他 PPP 服务器上的用法相同；CLI 参考中列出了少数并非适用于所有服务器的设置。

## 创建配置文件和用户 {#create-a-profile-and-a-user}

示例：以下配置为路由器在隧道内分配地址 10.0.0.1，并为用户从地址池分配地址：

```ros
/ip/pool/add name=vpn-pool ranges=10.0.0.10-10.0.0.100
/ppp/profile/add name=vpn local-address=10.0.0.1 \
    remote-address=vpn-pool
/ppp/secret/add name=alice password=Example-pass-1 profile=vpn \
    service=l2tp
```

`service` 将用户限制为某一类 PPP 服务器。若不设置，用户可登录任意一类 PPP 服务器。

用户连接到 PPP 服务器，该服务器必须已启用。对于 L2TP：

```ros
/interface/l2tp-server/server/set enabled=yes default-profile=vpn
```

默认防火墙会丢弃来自互联网的连接，因此在防火墙放行服务器端口之前，用户无法连接。对于不带 IPsec 的 L2TP，该端口为 UDP 端口 1701：

```ros
/ip/firewall/filter/add chain=input action=accept protocol=udp \
    dst-port=1701 in-interface-list=WAN comment="accept L2TP" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
```

[L2TP](/docs/virtual-private-networks/l2tp) 介绍了服务器以及与之配合使用的 IPsec。

配置文件中的 `dns-server` 会在链路建立时向客户端提供一个或两个 DNS 服务器（RFC 1877 的 IPCP DNS 选项）。客户端只有在请求时才会使用它们：RouterOS PPP 客户端可通过 `use-peer-dns=yes` 请求。当该地址为路由器自身时，路由器必须应答 DNS 请求（在 `/ip/dns` 中设置 `allow-remote-requests=yes`），并且其防火墙必须接受来自 PPP 用户的这类请求。

当用户连接时，`/ppp/active` 会显示会话、用户连接的来源地址以及从地址池分配的地址：

```ros
[admin@MikroTik] > /ppp/active/print
Columns: NAME, SERVICE, CALLER-ID, ADDRESS, UPTIME, ENCODING
# NAME   SERVICE  CALLER-ID      ADDRESS    UPTIME  ENCODING
0 alice  l2tp     172.31.30.195  10.0.0.99  8s      MPPE128 stateless
```

## 为用户分配固定地址和路由 {#give-a-user-a-fixed-address-and-a-route}

远程办公点每次都需要相同的地址，路由器也需要一条通往其后方网络的路由。在 secret 中同时设置这两项：

```ros
/ppp/secret/set alice remote-address=10.0.0.5 \
    routes="192.168.50.0/24 10.0.0.5 1"
```

路由的格式为 `dst-address gateway metric`。多条路由之间用逗号分隔。该路由在用户连接期间有效：

```ros
[admin@MikroTik] > /ip/route/print where dst-address=192.168.50.0/24
Flags: D - DYNAMIC; A - ACTIVE; v - VPN
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
    DST-ADDRESS      GATEWAY   ROUTING-TABLE  DISTANCE
DAv 192.168.50.0/24  10.0.0.5  main                  1
```

secret 中的地址优先于 profile 的地址或地址池。`ipv6-routes` 对 IPv6 网络的作用相同。

## 限制速度 {#limit-the-speed}

profile 中的 `rate-limit` 用于限制该 profile 的每个用户。第一个值为用户的上传速率，第二个为下载速率：

```ros
/ppp/profile/set vpn rate-limit=5M/10M
```

该限制在用户重新连接时生效。路由器随后会为该用户的接口添加一个动态简单队列：

```ros
[admin@MikroTik] > /queue/simple/print where dynamic
Flags: D - DYNAMIC
0 D name="<l2tp-alice>" target=<l2tp-alice> parent=none packet-marks=""
    priority=8/8 queue=default-small/default-small limit-at=5M/10M
    max-limit=5M/10M burst-limit=0/0 burst-threshold=0/0 burst-time=0s/0s
    bucket-size=0.1/0.1
```

当用户在链路允许范围内收发数据时，队列的 `rate` 保持在限制值上，而 `dropped` 会统计超出限制的数据包：

```ros
[admin@MikroTik] > /queue/simple/print stats where dynamic
Flags: D - DYNAMIC
0 D name="<l2tp-alice>" target=<l2tp-alice> rate=5.0Mbps/9.9Mbps
    total-rate=0bps packet-rate=791/1063 total-packet-rate=0 queued-bytes=0/0
    total-queued-bytes=0 queued-packets=0/0 total-queued-packets=0
    bytes=8368364/56349507 total-bytes=0 packets=17379/42613 total-packets=0
    dropped=3219/2273 total-dropped=0
```

默认配置中包含一条 FastTrack 规则，而简单队列不会限制经 FastTrack 处理的连接。有关如何让简单队列与其配合工作，请参阅[简单队列](/docs/firewall-and-quality-of-service/queues/simple-queue)。

该值还可设置突发量、优先级和保证速率；[RADIUS](/docs/authentication-authorization-accounting/radius) 页面介绍了格式。`parent-queue` 使用户队列成为现有简单队列的子队列，`queue-type` 设置上传和下载的队列类型，`insert-queue-before` 设置队列在列表中的位置。

## 允许每个用户一个会话 {#allow-one-session-for-each-user}

默认情况下，用户可使用同一名称多次连接。要在第一个连接处于活动状态时拒绝第二个连接：

```ros
/ppp/profile/set vpn only-one=yes
```

第二个连接失败，路由器日志中会显示消息 `user alice is already active`。

The setting counts all PPP servers together: a user who is connected to the L2TP server cannot log in to the SSTP server at the same time. It also applies to users that a RADIUS server authenticates.

## Limit the traffic of a session

`limit-bytes-in` is the number of bytes the user can upload in one session, and `limit-bytes-out` the number the user can download:

```ros
/ppp/secret/set alice limit-bytes-in=1000000000 \
    limit-bytes-out=10000000000
```

```ros
[admin@MikroTik] > /ppp/active/print detail
0  name="alice" service=l2tp caller-id="172.31.30.195" address=10.0.0.5
   uptime=9s encoding="MPPE128 stateless" session-id=0x81100056
   limit-bytes-in=1000000000 limit-bytes-out=10000000000
```

When a limit is reached, the router disconnects the user. The limits count each session separately: a user who connects again gets the full amount again.

## Put the addresses of users in an address list

With `address-list`, the router adds the address of each connected user of the profile to a firewall [address list](/docs/firewall-and-quality-of-service/firewall/address-lists). Firewall rules can then match all users of the profile:

```ros
/ppp/profile/set vpn address-list=vpn-users
```

```ros
[admin@MikroTik] > /ip/firewall/address-list/print where list=vpn-users
Flags: D - DYNAMIC
Columns: LIST, ADDRESS, CREATION-TIME
#   LIST       ADDRESS   CREATION-TIME
0 D vpn-users  10.0.0.5  2026-11-19 10:13:38
```

`interface-list` does the same with the interfaces of the users and an interface list.

## Filter the traffic of users

`incoming-filter` and `outgoing-filter` name firewall filter chains for the packets from and to the users of a profile. The router adds a dynamic jump rule to the chain `ppp` for each connected user. The firewall reaches the chain `ppp` only when a rule jumps to it: add a jump rule to each chain that applies the user rules, `forward` for the traffic through the router and `input` for the traffic to the router itself. This example stops the users from sending mail directly:

```ros
/ip/firewall/filter/add chain=forward action=jump jump-target=ppp \
    comment="PPP user rules"
/ip/firewall/filter/add chain=vpn-in action=drop protocol=tcp \
    dst-port=25 comment="VPN users: no direct SMTP"
/ppp/profile/set vpn incoming-filter=vpn-in
```

The example adds the jump rule at the end of the `forward` chain. With the default firewall this place works: the rules before it accept the packets of established connections, and the chain `ppp` gets the first packet of each new connection of a user. In a firewall with more rules, put the jump rule before any rule that accepts or drops the new connections of the users.

With the default firewall, a connected user can reach all devices of the LAN. Of the router itself, the user can only ping the address. To let the users reach one device only, here the file server 192.168.88.10, accept this address and drop the rest:

```ros
/ip/firewall/filter/add chain=vpn-in action=accept \
    dst-address=192.168.88.10
/ip/firewall/filter/add chain=vpn-in action=drop
```

A change of `incoming-filter` in the profile applies when the user connects again.

After the user connects again, the chain `ppp` has the rule for the interface of the user:

```ros
[admin@MikroTik] > /ip/firewall/filter/print where chain=ppp
Flags: D - DYNAMIC
0 D chain=ppp action=jump jump-target=vpn-in in-interface=<l2tp-alice>
```

The counters of the drop rule show the blocked packets:

```ros
[admin@MikroTik] > /ip/firewall/filter/print stats where chain=vpn-in
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN   ACTION  BYTES  PACKETS
;;; VPN users: no direct SMTP
1 vpn-in  drop      240        4
```

## Run a script when a user connects

`on-up` and `on-down` run a script when a user of the profile connects and disconnects. The script can read the variables `user`, `local-address`, `remote-address`, `caller-id`, `called-id` and `interface`:

```ros
/ppp/profile/set vpn \
    on-up=":log info \"PPP user \$user is up\"" \
    on-down=":log info \"PPP user \$user is down\""
```

The log then has the lines `PPP user alice is up` and `PPP user alice is down` under the topic `script`.

## Give users IPv6 prefixes

`remote-ipv6-prefix-pool` gives each user a prefix that the router advertises on the interface of the user. `dhcpv6-pd-pool` adds a DHCPv6 server on the interface that delegates a prefix to the router of the user:

```ros
/ipv6/pool/add name=vpn-v6 prefix=2001:db8:10::/48 prefix-length=64
/ipv6/pool/add name=vpn-pd prefix=2001:db8:20::/48 prefix-length=56
/ppp/profile/set vpn remote-ipv6-prefix-pool=vpn-v6 \
    dhcpv6-pd-pool=vpn-pd
```

```ros
[admin@MikroTik] > /ipv6/nd/prefix/print where dynamic
Flags: D - DYNAMIC
0 D prefix=2001:db8:10::/64 6to4-interface=none interface=<l2tp-alice>
    on-link=yes autonomous=yes dhcp6-pd-preferred=no valid-lifetime=4w2d
    preferred-lifetime=1w
```

A user router that runs a DHCPv6 client on the PPP interface gets the delegated prefix:

```ros
[admin@MikroTik] > /ipv6/dhcp-server/binding/print
Flags: D - DYNAMIC
Columns: ADDRESS, DUID, SERVER, STATUS
#   ADDRESS           DUID                    SERVER        STATUS
0 D 2001:db8:20::/56  0x0003000102ffe1f54851  <l2tp-alice>  bound
```

`remote-ipv6-prefix` in a secret gives one user a fixed prefix. [IPv6 PD over PPP](/docs/virtual-private-networks/pppoe/ipv6-pd-over-ppp) has a complete example.

## Restrict where a user connects from

`caller-id` in a secret accepts the user only from one address: an IP address for L2TP and PPTP, a MAC address in capital letters for PPPoE. A login from another address is refused, and the log has `user alice called from ..., but was expected from ...`.

## See and disconnect users

`/ppp/active/print` lists the connected users. The `R` flag marks a user that RADIUS authenticated. To disconnect a user:

```ros
/ppp/active/remove [find name=alice]
```

The client can connect again immediately. The secret keeps the time, the address and the reason of the last disconnect:

```ros
[admin@MikroTik] > /ppp/secret/print detail
0  name="alice" service=l2tp caller-id="" profile=vpn remote-address=10.0.0.5
   routes="192.168.50.0/24 10.0.0.5 1" ipv6-routes="" limit-bytes-in=1000000000
   limit-bytes-out=10000000000 last-logged-out=2026-11-19 10:15:03
   last-caller-id="172.31.30.195" last-disconnect-reason=nas-request
```

## Authenticate users with RADIUS

With `use-radius=yes` in `/ppp/aaa`, the router asks a RADIUS server about each user that has no secret on the router. The server can send the address, the rate limit and most other settings of the profile for each user, and the router reports the sessions to it (`accounting` and `interim-update` in `/ppp/aaa`). A RADIUS user gets the settings that the server does not send from the default profile of the PPP server (`default-profile` in the settings of the server), or from the profile that the server names in the Mikrotik-Group attribute. See [RADIUS](/docs/authentication-authorization-accounting/radius) for the setup and the attributes.

The Framed-MTU attribute of a RADIUS server is not applied: PPP negotiates the MTU with LCP before the authentication.

## How the settings are combined

- The settings of a user come from three places. The secret has the highest priority, then the profile of the secret, then the default profile of the PPP server that the user connects to.
- A profile setting with the value `default` takes the value from the default profile of the PPP server.
- A user without `profile` uses the profile `default`.
- In a profile, `local-address` and `remote-address` accept an address or the name of an IP pool. A secret takes an address only, and that address takes precedence over a pool.
- The two built-in profiles, `default` and `default-encryption`, cannot be removed. Both have `change-tcp-mss=yes`, and `default-encryption` has `use-encryption=yes`.

## L2TP tunnel secrets

`/ppp/l2tp-secret` sets a secret for the L2TP tunnel itself, for clients that connect from the given address or network. A client that does not use this secret cannot connect.

## Read more

- [`/ppp/profile`](/docs/cli-reference/ppp/profile), [`/ppp/secret`](/docs/cli-reference/ppp/secret), [`/ppp/active`](/docs/cli-reference/ppp/active), [`/ppp/aaa`](/docs/cli-reference/ppp/aaa), [`/ppp/l2tp-secret`](/docs/cli-reference/ppp/l2tp-secret)
- [RADIUS](/docs/authentication-authorization-accounting/radius)
- [Simple queue](/docs/firewall-and-quality-of-service/queues/simple-queue)
- [PPPoE](/docs/virtual-private-networks/pppoe)
- [L2TP](/docs/virtual-private-networks/l2tp)
