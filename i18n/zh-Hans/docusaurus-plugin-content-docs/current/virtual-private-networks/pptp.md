---
sidebar_key: "virtual-private-networks/pptp"
sidebar_position: 9
title: "PPTP"
description: "PPTP 是一种传统 VPN 协议，通过 TCP 1723 和 GRE 承载 PPP 会话。本页涵盖路由器到路由器的客户端与服务器示例、PPP 认证和加密配置文件、MTU、静态和动态服务器接口、防火墙要求以及故障排除。"
tags:
  - 'pptp'
  - 'vpn'
source: https://manual.mikrotik.com/docs/virtual-private-networks/pptp
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T12:40:13.013Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

PPTP（Point-to-Point Tunneling Protocol）是一种传统 VPN 协议，用于在客户端与服务器之间承载 PPP 会话。RouterOS 可充当任一端：[`/interface/pptp-client`](/docs/cli-reference/interface/pptp-client) 连接到远程服务器，[`/interface/pptp-server`](/docs/cli-reference/interface/pptp-server) 接受客户端连接。PPTP 内置于 Windows 和许多较旧的设备中，因此在以兼容性为主要需求的场景中仍在使用。

:::warning
PPTP 不安全。其身份验证和加密机制按当前标准较为薄弱，各实现也存在历史漏洞。暴露在外的 PPTP 服务器会带来安全风险；请保持 RouterOS 为最新版本，并仅将 PPTP 用于传统客户端。新部署请使用 [L2TP/IPsec](/docs/virtual-private-networks/l2tp)、[SSTP](/docs/virtual-private-networks/sstp)、[OpenVPN](/docs/virtual-private-networks/openvpn) 或 [WireGuard](/docs/virtual-private-networks/wireguard)。
:::

PPTP 运行在 IPv4 之上。控制连接使用 TCP 端口 1723，隧道中传输的 PPP 帧通过 GRE（IP 协议 47）传送。两者都必须在端点之间允许通过。PPP 会话可根据 PPP 配置文件承载 IPv4 和 IPv6 流量。

身份验证、加密和计费均由 PPP 提供。用户在 `/ppp/secret` 中或 RADIUS 服务器上配置，会话选项来自
[PPP 配置文件](/docs/authentication-authorization-accounting/ppp-aaa)。
默认的 `default-encryption` 配置文件启用 MPPE 加密，这要求使用 MSCHAP 身份验证；`default` 配置文件不加密。有关 RADIUS 的内容，请参阅
[PPP AAA](/docs/authentication-authorization-accounting/ppp-aaa)。

## PPTP 的工作原理 {#how-pptp-works}

客户端在端口 1723 上向服务器发起 TCP 连接并建立隧道，随后通过 GRE 数据包交换隧道内的 PPP 帧。在服务器上，每个已连接的用户都由一个 PPP 接口提供服务：该接口可以是动态接口，也可以是对该用户的静态条目。客户端条目同样会创建一个接口，但该接口仅在隧道连接期间处于运行状态（标志 `R`）。

两端均设有最大传输单元和最大接收单元（`max-mtu` 和 `max-mru`），默认值为 1450。当两端的值不同时，隧道会以较小的值建立。客户端的 `/interface/pptp-client/monitor` 会显示协商后的 MTU、加密方式以及本地和远程隧道地址。

## 示例：两台路由器 {#example-two-routers}

本示例通过 IPv4 链路将作为 PPTP 客户端的 RouterOS 连接到作为 PPTP 服务器的 RouterOS。客户端的 ether5 为 192.0.2.2/24，服务器的 ether5 为 192.0.2.1/24；隧道中客户端使用 10.0.0.100，服务器使用 10.0.0.1。

```mermaid
graph LR
    client["<b>PPTP client</b><br />ether5 192.0.2.2<br />tunnel 10.0.0.100"] ---|"TCP 1723, GRE 47"| server["<b>PPTP server</b><br />ether5 192.0.2.1<br />tunnel 10.0.0.1"]
```

### Server

启用 PPTP 服务器并为客户端创建 PPP 密钥：

```ros
/interface/pptp-server/server/set enabled=yes
/ppp/secret/add name=pptp-test password=<password> service=pptp \
    profile=default-encryption local-address=10.0.0.1 \
    remote-address=10.0.0.100
```

服务器监听 TCP 端口 1723。该密钥包含用户名、密码和隧道地址；在密钥中，`local-address` 为服务器侧的隧道地址，`remote-address` 为客户端侧的隧道地址。PPP 配置文件提供认证和加密设置。服务器默认接受 MSCHAP1 和 MSCHAP2；`/interface/pptp-server/server` 中的 `authentication` 设置可更改此行为。不支持 MPPE 的客户端可以使用 `default` 配置文件，并采用其支持的认证方法（例如 PAP）；此时隧道将在不加密的情况下建立。用户也可以通过 RADIUS 进行认证。

### 客户端 {#client}

使用服务器地址和相同的凭据创建客户端条目：

```ros
/interface/pptp-client/add connect-to=192.0.2.1 name=pptp-out1 user=pptp-test \
    password=<password> profile=default-encryption disabled=no
```

新建的 PPTP 客户端默认处于禁用状态，因此需要使用 `disabled=no` 将其启用。检查接口：

```ros
/interface/pptp-client/print
Flags: R - RUNNING
0 R name="pptp-out1" max-mtu=1450 max-mru=1450 mrru=disabled
    connect-to=192.0.2.1 user="pptp-test" profile=default-encryption
    keepalive-timeout=60 use-peer-dns=no add-default-route=no dial-on-demand=no
    allow=pap,chap,mschap1,mschap2
```

服务器会为已连接的用户显示一个动态接口：

```ros
/interface/pptp-server/print
Flags: D - DYNAMIC; R - RUNNING
Columns: NAME, USER, MTU, CLIENT-ADDRESS, UPTIME, ENCODING
#    NAME              USER        MTU  CLIENT-ADDRESS  UPTIME  ENCODING
0 DR <pptp-pptp-test>  pptp-test  1450  192.0.2.2      4s      MPPE128 stateless
```

`CLIENT-ADDRESS` 列显示的是客户端的外部 IPv4 地址（192.0.2.2），而不是其隧道地址。

客户端可以访问服务器的隧道地址：

```ros
/ping 10.0.0.1 count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 10.0.0.1                                   56  64 469us
    1 10.0.0.1                                   56  64 374us
    2 10.0.0.1                                   56  64 350us
    sent=3 received=3 packet-loss=0% min-rtt=350us avg-rtt=397us
   max-rtt=469us
```

到对端隧道地址（`10.0.0.1/32`）的路由会自动添加。要访问服务器的 LAN，请添加一条经由该隧道到达该网络的路由。要将所有流量都经由隧道转发，请在客户端上使用 `add-default-route=yes`。该参数会添加一条 IPv4 默认路由，但不会更改 DNS；如果客户端还应使用来自对端的 DNS 服务器，请设置 `use-peer-dns=yes`。

### 静态和动态服务器接口 {#static-and-dynamic-server-interfaces}

动态接口仅在用户已连接时存在。该接口以用户名命名，例如 `<pptp-pptp-test>`，因此会在断开连接时消失，并且无法在配置中引用。

当防火墙规则或其他配置需要稳定的接口名称时，在服务器上为该用户添加静态条目：

```ros
/interface/pptp-server/add name=pptp-in1 user=pptp-test
```

无论用户是否已连接，静态接口都存在；当该用户连接时，服务器会使用该静态接口，而不是动态接口。如果该用户已通过静态接口建立活动会话，则第二次连接会获得一个动态接口，因为两个接口不能共用同一名称。静态条目仅用于命名接口；该用户仍然必须存在于 `/ppp/secret` 或 RADIUS 中，否则认证会失败。

## Firewall

服务器必须接受来自客户端的 TCP 端口 1723 和 GRE。客户端必须接受来自服务器的 GRE。在默认配置下，input 链的末尾有一条针对非 LAN 流量的丢弃规则，因此这些规则必须放在它之前：

```ros
/ip/firewall/filter/add chain=input protocol=tcp dst-port=1723 action=accept \
    place-before=[find comment="defconf: drop all not coming from LAN"]
/ip/firewall/filter/add chain=input protocol=gre action=accept \
    place-before=[find comment="defconf: drop all not coming from LAN"]
```

在没有该规则的路由器上，将这两条规则放在任何丢弃流量的规则之前。这些是服务器上的规则；在客户端上，只需要 GRE 规则。在采用默认配置的路由器上，input 链接受已建立和相关连接的流量，但 GRE 是独立的协议；来自 WAN 的 GRE 流量除非被显式接受，否则会被丢弃。请尽可能将这些规则限制到 WAN 接口或对端地址。

如果 PPTP 服务器位于 NAT 之后，则 TCP 1723 和 GRE 都必须能够到达该服务器。并非所有 NAT 设备都能正确转发 GRE；为服务器分配公网地址可避免此问题。服务器转发到其 LAN 的客户端流量会经过 forward 链，需要像其他流量一样配置转发规则和路由。

## MTU

隧道 MTU 两端默认均为 1450。PPTP 不进行路径 MTU 发现，因此应选择适合端点之间路径的值。可在任一端设置 `max-mtu` 来更改；当两端取值不同时，隧道会以较小的值建立。即使服务器允许 1450，使用 `max-mtu=1400` 的客户端仍会使隧道以 MTU 1400 建立。

当大尺寸数据包停滞，或连接已建立但数据传输失败时（例如端点之间的路径 MTU 小于 1500），应降低 MTU。PPP 配置文件也可以调整 TCP MSS 以适应隧道 MTU（`change-tcp-mss`）。

## 故障排除 {#troubleshooting}

### 客户端无法连接 {#the-client-does-not-connect}

- **客户端已禁用。** 新添加的 PPTP 客户端为 `disabled=yes`；请在客户端条目中启用它。客户端仅在已连接时显示 `R` 标志。
- **TCP 端口 1723 被阻止。** 客户端无法连接，接口没有 `R` 标志。检查服务器上的 input 链，以及任何丢弃 TCP 1723 的规则的计数器。
- **凭据错误。** 服务器日志报告 `user <name> authentication failed`。检查 `/ppp/secret` 条目或 RADIUS 服务器。
- **服务器未启用。** 检查 `/interface/pptp-server/server/print`；`enabled` 必须为 `yes`。

### 隧道已建立但没有流量通过 {#the-tunnel-is-up-but-no-traffic-passes}

- **任意一端的 GRE 被阻止。** TCP 控制连接保持建立，接口保留 `R` 标志，但 Ping 和其他数据会超时。检查两端路由器上的 input 链是否存在丢弃 `protocol=gre` 的规则；`/ip/firewall/filter/print stats` 会显示该规则是否匹配。
- **没有到远程网络的路由。** 路由器会为对端的隧道地址添加一条 /32 路由。远程 LAN 需要有自己的、经由隧道的路由，或在客户端上设置 `add-default-route=yes`。
- **forward 链阻止了流量。** 服务器在隧道与其 LAN 之间转发的流量会经过 forward 链。
- **MTU 对于路径来说过高。** 小数据包可以通过，但大数据包会停滞。降低客户端或服务器上的 `max-mtu`。

### 大包停滞 {#large-packets-stall}

降低任意一端的 `max-mtu`，并检查 PPP 配置文件的 TCP MSS 设置（`change-tcp-mss`）。隧道会取客户端和服务器 MTU 值中较小者建立。

## 技术细节 {#technical-details}

PPTP 承载 PPP 会话：控制连接通过 TCP 1723 管理呼叫，PPP 帧在 GRE 中传输。身份验证和加密属于 PPP 的功能，而非 PPTP 的功能，因此相同的密钥、配置文件和 RADIUS 设置同样适用于 PPTP、L2TP、PPPoE 及其他 PPP 服务。

MPPE 加密由 MSCHAP 身份验证交换派生。使用 `default` 配置文件且服务器仅允许 PAP 时，隧道会在不加密的情况下建立；此时客户端的 monitor 显示 `encoding` 字段为空。

由于 PPTP 运行在 IPv4 GRE 之上，外层数据包无法使用 IPv6。当 PPP 配置文件启用 IPv6 时，PPP 会话仍可承载 IPv6 流量。

菜单及其参数在 [`/interface/pptp-client`](/docs/cli-reference/interface/pptp-client)、[`/interface/pptp-server`](/docs/cli-reference/interface/pptp-server) 和 [`/interface/pptp-server/server`](/docs/cli-reference/interface/pptp-server/server) CLI 参考中说明。
