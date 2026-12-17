---
sidebar_key: "authentication-authorization-accounting/ppp-aaa"
sidebar_position: 4
title: "PPP AAA"
description: "RouterOS 中的 PPP 用户和配置文件：为 PPPoE、L2TP、SSTP 及其他 PPP 服务器创建配置文件和密钥，分配地址、路由和 IPv6 前缀，限制速率和流量，过滤用户流量，在连接时运行脚本，并将认证交由 RADIUS 处理。"
tags:
  - 'ppp'
  - 'aaa'
  - 'radius'
source: https://manual.mikrotik.com/docs/authentication-authorization-accounting/ppp-aaa
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T12:44:42.589Z"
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

该设置会将所有 PPP 服务器合并计数：已连接到 L2TP 服务器的用户无法同时登录 SSTP 服务器。该设置同样适用于由 RADIUS 服务器进行身份验证的用户。

## 限制会话流量 {#limit-the-traffic-of-a-session}

`limit-bytes-in` 是用户在单个会话中可上传的字节数，`limit-bytes-out` 则是可下载的字节数：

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

达到任一限制时，路由器会断开该用户的连接。各项限制按会话分别计数：用户重新连接后将再次获得完整额度。

## 将用户地址放入地址列表 {#put-the-addresses-of-users-in-an-address-list}

使用 `address-list` 时，路由器会将该配置文件中每个已连接用户的地址添加到防火墙[地址列表](/docs/firewall-and-quality-of-service/firewall/address-lists)。随后，防火墙规则可匹配该配置文件的所有用户：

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

`interface-list` 对用户的接口和接口列表执行相同操作。

## 过滤用户流量 {#filter-the-traffic-of-users}

`incoming-filter` 和 `outgoing-filter` 指定用于配置文件用户收发数据包的防火墙过滤链。路由器会为每个已连接用户在链 `ppp` 中添加一条动态跳转规则。只有当某条规则跳转到链 `ppp` 时，防火墙才会进入该链：在每条需要应用用户规则的链中添加跳转规则，`forward` 用于经过路由器的流量，`input` 用于发往路由器本身的流量。以下示例阻止用户直接发送邮件：

```ros
/ip/firewall/filter/add chain=forward action=jump jump-target=ppp \
    comment="PPP user rules"
/ip/firewall/filter/add chain=vpn-in action=drop protocol=tcp \
    dst-port=25 comment="VPN users: no direct SMTP"
/ppp/profile/set vpn incoming-filter=vpn-in
```

该示例将跳转规则添加到 `forward` 链的末尾。在默认防火墙中，此位置有效：它之前的规则会接受已建立连接的数据包，而链 `ppp` 会获得用户每条新连接的第一个数据包。在规则更多的防火墙中，请将跳转规则放在任何接受或丢弃用户新连接的规则之前。

使用默认防火墙时，已连接用户可以访问 LAN 中的所有设备。对于路由器本身，用户只能对该地址执行 Ping。若要让用户仅访问一台设备（此处为文件服务器 192.168.88.10），请接受该地址并丢弃其余流量：

```ros
/ip/firewall/filter/add chain=vpn-in action=accept \
    dst-address=192.168.88.10
/ip/firewall/filter/add chain=vpn-in action=drop
```

配置文件中 `incoming-filter` 的更改会在用户再次连接时生效。

用户再次连接后，`ppp` 链中就会有该用户接口对应的规则：

```ros
[admin@MikroTik] > /ip/firewall/filter/print where chain=ppp
Flags: D - DYNAMIC
0 D chain=ppp action=jump jump-target=vpn-in in-interface=<l2tp-alice>
```

drop 规则的计数器显示了被拦截的数据包：

```ros
[admin@MikroTik] > /ip/firewall/filter/print stats where chain=vpn-in
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN   ACTION  BYTES  PACKETS
;;; VPN users: no direct SMTP
1 vpn-in  drop      240        4
```

## 用户连接时运行脚本 {#run-a-script-when-a-user-connects}

当配置中的用户连接和断开时，`on-up` 和 `on-down` 会运行脚本。脚本可以读取变量 `user`、`local-address`、`remote-address`、`caller-id`、`called-id` 和 `interface`：

```ros
/ppp/profile/set vpn \
    on-up=":log info \"PPP user \$user is up\"" \
    on-down=":log info \"PPP user \$user is down\""
```

日志随后会在 `script` 主题下包含 `PPP user alice is up` 和 `PPP user alice is down` 两行。

## 为用户分配 IPv6 前缀 {#give-users-ipv6-prefixes}

`remote-ipv6-prefix-pool` 为每个用户分配一个前缀，路由器会在该用户的接口上通告该前缀。`dhcpv6-pd-pool` 会在接口上添加 DHCPv6 服务器，由该服务器将前缀委派给用户的路由器：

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

在 PPP 接口上运行 DHCPv6 客户端的用户路由器将获得委派的前缀：

```ros
[admin@MikroTik] > /ipv6/dhcp-server/binding/print
Flags: D - DYNAMIC
Columns: ADDRESS, DUID, SERVER, STATUS
#   ADDRESS           DUID                    SERVER        STATUS
0 D 2001:db8:20::/56  0x0003000102ffe1f54851  <l2tp-alice>  bound
```

在 secret 中，`remote-ipv6-prefix` 可为单个用户提供固定前缀。[PPP 上的 IPv6 PD](/docs/virtual-private-networks/pppoe/ipv6-pd-over-ppp) 提供了完整示例。

## 限制用户的连接来源 {#restrict-where-a-user-connects-from}

在 secret 中，`caller-id` 仅允许用户从某一个地址接入：L2TP 和 PPTP 使用 IP 地址，PPPoE 使用大写的 MAC 地址。来自其他地址的登录会被拒绝，日志中会显示 `user alice called from ..., but was expected from ...`。

## 查看并断开用户连接 {#see-and-disconnect-users}

`/ppp/active/print` 列出已连接的用户。`R` 标志表示该用户已通过 RADIUS 认证。要断开某个用户：

```ros
/ppp/active/remove [find name=alice]
```

客户端可以立即重新连接。secret 会记录最后一次断开连接的时间、地址和原因：

```ros
[admin@MikroTik] > /ppp/secret/print detail
0  name="alice" service=l2tp caller-id="" profile=vpn remote-address=10.0.0.5
   routes="192.168.50.0/24 10.0.0.5 1" ipv6-routes="" limit-bytes-in=1000000000
   limit-bytes-out=10000000000 last-logged-out=2026-11-19 10:15:03
   last-caller-id="172.31.30.195" last-disconnect-reason=nas-request
```

## 使用 RADIUS 认证用户 {#authenticate-users-with-radius}

在 `/ppp/aaa` 中设置 `use-radius=yes` 后，对于路由器上没有 secret 的每个用户，路由器都会向 RADIUS 服务器查询。服务器可以为每个用户下发地址、速率限制以及配置文件中的大多数其他设置，路由器则将会话上报给它（`/ppp/aaa` 中的 `accounting` 和 `interim-update`）。对于服务器未下发的设置，RADIUS 用户从 PPP 服务器的默认配置文件中获取（服务器设置中的 `default-profile`），或从服务器在 Mikrotik-Group 属性中指定的配置文件中获取。有关配置方法和属性说明，请参阅 [RADIUS](/docs/authentication-authorization-accounting/radius)。

RADIUS 服务器的 Framed-MTU 属性不会生效：PPP 在认证之前就已通过 LCP 协商 MTU。

## 设置的合并方式 {#how-the-settings-are-combined}

- 用户的设置来自三个地方。优先级最高的是 secret，其次是 secret 的配置文件，最后是用户所连接的 PPP 服务器的默认配置文件。
- 值为 `default` 的配置文件设置，其取值来自 PPP 服务器的默认配置文件。
- 没有 `profile` 的用户使用配置文件 `default`。
- 在配置文件中，`local-address` 和 `remote-address` 可以接受地址或 IP 地址池的名称。secret 只接受地址，并且该地址优先于地址池。
- 两个内置配置文件 `default` 和 `default-encryption` 无法删除。两者都带有 `change-tcp-mss=yes`，而 `default-encryption` 还带有 `use-encryption=yes`。

## L2TP 隧道密钥 {#l2tp-tunnel-secrets}

`/ppp/l2tp-secret` 为 L2TP 隧道本身设置密钥，适用于从指定地址或网络连接的客户端。不使用该密钥的客户端无法连接。

## 阅读更多 {#read-more}

- [`/ppp/profile`](/docs/cli-reference/ppp/profile), [`/ppp/secret`](/docs/cli-reference/ppp/secret), [`/ppp/active`](/docs/cli-reference/ppp/active), [`/ppp/aaa`](/docs/cli-reference/ppp/aaa), [`/ppp/l2tp-secret`](/docs/cli-reference/ppp/l2tp-secret)
- [RADIUS](/docs/authentication-authorization-accounting/radius)
- [Simple queue](/docs/firewall-and-quality-of-service/queues/simple-queue)
- [PPPoE](/docs/virtual-private-networks/pppoe)
- [L2TP](/docs/virtual-private-networks/l2tp)
