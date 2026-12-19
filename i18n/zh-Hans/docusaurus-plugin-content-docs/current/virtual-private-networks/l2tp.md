---
sidebar_key: "virtual-private-networks/l2tp"
title: "L2TP"
description: 'L2TP in RouterOS: set up an L2TP server and client, protect the tunnel with IPsec, open the firewall for it, carry large packets and bridge Ethernet over the PPP link, use L2TPv3, and connect two sites at layer 2 with L2TP Ether.'
tags:
  - 'l2tp'
  - 'ppp'
  - 'ipsec'
source: https://manual.mikrotik.com/docs/virtual-private-networks/l2tp
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T12:11:35.278Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

第二层隧道协议（L2TP，[RFC 2661](https://tools.ietf.org/html/rfc2661)）通过 IP 网络承载 PPP 链路。RouterOS 以两种方式使用它：

- L2TP 服务器为远程用户和远程路由器提供接入网络的 PPP 连接。用户及其设置位于 PPP 用户数据库或 RADIUS 服务器上：请参阅 [PPP AAA](/docs/authentication-authorization-accounting/ppp-aaa)。
- L2TP Ether 在第 2 层连接两个站点：它使用 L2TPv3（[RFC 3931](https://tools.ietf.org/html/rfc3931)）承载以太网帧。

L2TP 运行于 IPv4 和 IPv6 之上。控制数据包和数据包均使用 UDP 端口 1701，因此可通过大多数防火墙和 NAT。

:::warning
L2TP 不对流量进行加密。当隧道穿越不受信任的网络时，请与 IPsec 配合使用。
:::

在示例中，服务器拥有公网地址 203.0.113.1,以及隧道内的地址 10.0.0.1。客户端从地址池 10.0.0.10-10.0.0.100 中获取地址：

```mermaid
graph LR
    c["<b>L2TP client</b><br />public 203.0.113.2<br />tunnel 10.0.0.100"] ---|"L2TP tunnel over the internet<br />UDP 1701"| s["<b>L2TP server</b><br />public 203.0.113.1<br />tunnel 10.0.0.1"]
    s --- lan["Office network<br />192.168.88.0/24"]
```

## 配置服务器和客户端 {#set-up-a-server-and-a-client}

在服务器上添加地址池、配置文件和用户，并启用 L2TP 服务器。路由器在隧道内获得地址 10.0.0.1:

```ros
/ip/pool/add name=vpn-pool ranges=10.0.0.10-10.0.0.100
/ppp/profile/add name=vpn local-address=10.0.0.1 \
    remote-address=vpn-pool
/ppp/secret/add name=alice password=Example-pass-1 profile=vpn \
    service=l2tp
/interface/l2tp-server/server/set enabled=yes default-profile=vpn
```

在客户端（本示例中为一台 RouterOS 路由器）上添加 L2TP 客户端，并填写服务器的地址：

```ros
/interface/l2tp-client/add name=l2tp-office connect-to=203.0.113.1 \
    user=alice password=Example-pass-1 disabled=no
```

客户端显示链路的状态和地址：

```ros
[admin@Client] > /interface/l2tp-client/monitor l2tp-office once
               status: connected           
               uptime: 10s                 
             encoding:                     
                  mtu: 1450                
                  mru: 1450                
        local-address: 10.0.0.100          
       remote-address: 10.0.0.1            
   local-ipv6-address: fe80::978e:f47e:0:5 
  remote-ipv6-address: fe80::2562:b1b9:f0:0
```

服务器为用户添加动态接口，并在 `/ppp/active` 中列出该用户：

```ros
[admin@Server] > /interface/l2tp-server/print detail
Flags: D - DYNAMIC; R - RUNNING
0 DR name="<l2tp-alice>" user="alice" mtu=1450 mru=1450
     client-address="203.0.113.2" uptime=10s encoding=""
```

- `encoding` 为空表示链路未加密。
- 若要通过隧道发送办公网络的流量，请在客户端上添加一条路由，将客户端接口作为网关；或者设置 `add-default-route=yes`，让所有流量都经由该接口发送。
- 客户端和服务器均使用 UDP 端口 1701。设置 `random-source-port=yes` 后，客户端将使用随机源端口。

## 使用 IPsec 保护隧道 {#protect-the-tunnel-with-ipsec}

使用 `use-ipsec` 时，服务器和客户端会自行添加隧道的 IPsec 配置。双方需要相同的 `ipsec-secret`：

```ros
/interface/l2tp-server/server/set use-ipsec=required \
    ipsec-secret=Example-ipsec-secret-1
```

```ros
/interface/l2tp-client/set l2tp-office use-ipsec=yes \
    ipsec-secret=Example-ipsec-secret-1
```

- 服务器上的 `use-ipsec=yes` 接受使用和不使用 IPsec 的客户端。`use-ipsec=required` 拒绝未使用 IPsec 的客户端，服务器日志中会记录 `L2TP connection rejected no IPsec encryption while it was required`。
- 服务器添加动态 IPsec peer `l2tp-in-server`，并为每个客户端在传输模式下为 UDP 端口 1701 添加动态策略。客户端添加以其接口名称命名的动态 peer 和策略。
- 在此模式下，位于同一 NAT 地址后的多个客户端无法同时使用带 IPsec 的 L2TP。
- Microsoft Windows 默认使用带 IPsec 的 L2TP。
- 如果路由器上还有静态 IPsec peer，请谨慎操作：L2TP 服务器的动态 peer 监听所有地址。

当 IPsec 保护链路时，`encoding` 会显示所用的算法：

```ros
[admin@Server] > /interface/l2tp-server/print detail
Flags: D - DYNAMIC; R - RUNNING
0 DR name="<l2tp-alice>" user="alice" mtu=1450 mru=1450
     client-address="203.0.113.2" uptime=25s encoding="cbc(aes) + hmac(sha1)"
```

## 在防火墙中允许 L2TP {#allow-l2tp-in-the-firewall}

默认防火墙会丢弃来自互联网的连接。对于使用 IPsec 的 L2TP，仅在 IPsec 提供保护时接受 IKE、IPsec ESP 和 UDP 端口 1701。将规则放在默认丢弃规则之前：

```ros
/ip/firewall/filter
add chain=input action=accept protocol=udp dst-port=500,4500 \
    in-interface-list=WAN comment="accept IKE" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
add chain=input action=accept protocol=ipsec-esp \
    in-interface-list=WAN comment="accept IPsec ESP" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
add chain=input action=accept protocol=udp dst-port=1701 \
    ipsec-policy=in,ipsec in-interface-list=WAN \
    comment="accept L2TP over IPsec" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
```

三条规则均缺少不可：只有最后一条规则添加后，客户端才能连接。当客户端与服务器之间存在 NAT 时，使用 UDP 端口 4500。

对于不使用 IPsec 的 L2TP，一条规则接受 UDP 端口 1701，无需 `ipsec-policy`。

已连接的用户可以访问 LAN 中的设备，但无法访问路由器的服务。[PPP AAA](/docs/authentication-authorization-accounting/ppp-aaa) 说明了如何限制用户可访问的内容。

## 连接分支机构 {#connect-a-branch-office}

分支机构路由器上的 L2TP 客户端将分支机构网络连接到办公室网络。该隧道是一条路由链路，因此两端都需要一条通往对端网络的路由。在本示例中，办公室 LAN 为 192.168.88.0/24，分支机构 LAN 为 192.168.2.0/24。

在办公室路由器上，在用户条目中为分支机构指定固定地址以及通往其 LAN 的路由。路由器会在分支机构连接时添加该路由：

```ros
/ppp/secret/add name=branch1 password=Example-pass-2 profile=vpn \
    service=l2tp remote-address=10.0.0.5 \
    routes="192.168.2.0/24 10.0.0.5 1"
```

在分支机构路由器上，添加客户端以及经由该客户端通往办公室 LAN 的路由：

```ros
/interface/l2tp-client/add name=l2tp-office connect-to=203.0.113.1 \
    user=branch1 password=Example-pass-2 use-ipsec=yes \
    ipsec-secret=Example-ipsec-secret-1 disabled=no
/ip/route/add dst-address=192.168.88.0/24 gateway=l2tp-office
```

- 两个 LAN 必须使用不同的网络。
- 对于两个使用静态地址的路由器之间的隧道，[IPsec](/docs/virtual-private-networks/ipsec/site-to-site) 或 [WireGuard](/docs/virtual-private-networks/wireguard) 不需要 PPP 用户。

## 发送大尺寸数据包并桥接以太网 {#send-large-packets-and-bridge-ethernet}

L2TP 链路的 MTU 默认为 1450 字节，因此不允许分片的 1500 字节数据包无法通过。多链路 PPP 会拆分这类数据包，并在另一端重新合并。在服务器和客户端上设置 `mrru`：

```ros
/interface/l2tp-server/server/set mrru=1600
```

```ros
/interface/l2tp-client/set l2tp-office mrru=1600
```

PPP 链路还可以通过桥接控制协议（BCP）承载以太网帧。在两侧的 PPP 配置文件中指定一个网桥，当用户连接时，路由器会将该链路作为动态端口添加到网桥中：

```ros
/ppp/profile/set vpn bridge=bridge
```

- 同时设置 `mrru`，以便完整尺寸的以太网帧能够通过。
- PPP 链路没有 MAC 地址。网桥需要类似以太网的端口，或需要你设置的 MAC 地址（`admin-mac`）。
- 如果只需在两个站点之间建立二层连接，L2TP Ether 更简单。

## Use L2TPv3

客户端默认使用 L2TP 版本 2。`l2tp-proto-version` 可选择通过 UDP 使用版本 3（`l2tpv3-udp`），或直接通过 IP 使用版本 3（`l2tpv3-ip`，IP 协议 115）。版本 3 需要在客户端上配置电路 ID：

```ros
/interface/l2tp-client/set l2tp-office \
    l2tp-proto-version=l2tpv3-udp l2tpv3-circuit-id=office
```

服务器默认接受两种版本。服务器的 `accept-proto-version` 将其限制为一种版本，`accept-pseudowire-type` 将其限制为 PPP 会话（`ppp`）或以太网会话（`ether`）。

## 使用 L2TP Ether 连接两个站点的二层网络 {#connect-two-sites-at-layer-2-with-l2tp-ether}

L2TP Ether 隧道在两台路由器之间传输以太网帧。一台路由器连接到另一台：

- 主动端有一个 `/interface/l2tp-ether` 条目，并在 `connect-to` 中填写另一台路由器的地址。
- 被动端已启用 L2TP 服务器。

在被动端，启用服务器并为隧道添加接口。`connect-to=0.0.0.0` 使其等待连接，`circuit-id` 用于命名隧道：

```ros
/interface/l2tp-server/server/set enabled=yes
/interface/l2tp-ether/add name=l2tp-site1 connect-to=0.0.0.0 \
    circuit-id=site1
```

在主动端，使用相同的 circuit ID：

```ros
/interface/l2tp-ether/add name=l2tp-ether1 connect-to=203.0.113.1 \
    circuit-id=site1
```

在每一侧的 LAN 网桥上添加接口（主动侧为 `l2tp-ether1`），两个网络即成为一个二层网络。随后两侧共享同一个网络：使用一个 DHCP 服务器，并为两个路由器配置不同的地址。

```ros
/interface/bridge/port/add bridge=bridge interface=l2tp-site1
```

`monitor` 显示隧道的状态：

```ros
[admin@Client] > /interface/l2tp-ether/monitor l2tp-ether1 once
           status: link up    
       circuit-id: site1      
    cookie-length: 0          
    header-format: L2TPv3 UDP 
      l2-sublayer: no         
   remote-sess-id: 33         
    local-sess-id: 125        
  control-conn-id: 104        
     peer-address: 203.0.113.1
           uptime: 17s        
```

- 接口的 MTU 为 1450 字节。确认网桥及其后接设备可在该 MTU 下正常工作。
- 主动侧使用 `l2tp-proto-version=l2tpv3-ip` 直接通过 IP 承载隧道，而不是通过 UDP。
- `use-ipsec` 和 `ipsec-secret` 以与 L2TP 客户端相同的方式保护隧道，并且适用于带 IPsec 的 L2TP 的防火墙规则也会生效。在被动侧，这些设置以及 cookie 和 digest 设置位于 `/interface/l2tp-server/server` 中，而不在接口中。
- 也可以使用不带控制连接的静态隧道：使用 `unmanaged-mode`，并手动设置隧道 ID、会话 ID 和 cookie。请参阅 [CLI 参考](/docs/cli-reference/interface/l2tp-ether)。

### 被动侧的动态接口 {#dynamic-interfaces-on-the-passive-side}

When the active side has no circuit ID, the passive side does not need an interface: the server adds a dynamic one for each tunnel.

```ros
[admin@Server] > /interface/l2tp-ether/print detail
Flags: D - DYNAMIC; R - RUNNING
0 DR name="<l2eth-23>" mtu=auto actual-mtu=1450 connect-to=0.0.0.0
     mac-address=FE:36:0B:1B:B5:5E use-ipsec=no allow-fast-path=no
     l2tp-proto-version=l2tpv3-udp circuit-id="<l2eth-23>" cookie-length=0
     digest-hash=md5 use-l2-specific-sublayer=no
```

A dynamic interface gets a new name with each connection. To use it in a bridge, set `l2tpv3-ether-interface-list` of the server: the server adds each dynamic interface to this interface list, and a bridge port can be an interface list.

```ros
/interface/list/add name=l2tp-ether-ports
/interface/l2tp-server/server/set \
    l2tpv3-ether-interface-list=l2tp-ether-ports
/interface/bridge/port/add bridge=bridge interface=l2tp-ether-ports
```

### Troubleshoot L2TP Ether

Log the `l2tp` topic on the passive side to see why a tunnel does not come up:

```ros
/system/logging/add topics=l2tp,debug action=memory
```

| What you see | What to check |
| :-- | :-- |
| The active side shows `status: link down`. The log of the passive side has `has reached maximum session count, disconnecting`, and the server answers with CDN and `Result-Code=4`. | The server found no interface for the session. If the active side has a `circuit-id`, the passive side needs an `l2tp-ether` interface with `connect-to=0.0.0.0` and the same `circuit-id`. Also check `max-sessions` of the server. |
| The tunnel does not come up at all. | `accept-proto-version` of the server must allow `l2tpv3`, and `accept-pseudowire-type` must allow `ether`. In a firewall, accept UDP port 1701, or IP protocol 115 for `l2tpv3-ip`. |
| The tunnel does not come up after a change of `digest-hash`. | With `digest-hash=none` on one side and a hash on the other, the tunnel stays down. Use the same value on the active side and in `l2tpv3-digest-hash` of the server. |

## Read more

- [`/interface/l2tp-server/server`](/docs/cli-reference/interface/l2tp-server/server), [`/interface/l2tp-server`](/docs/cli-reference/interface/l2tp-server), [`/interface/l2tp-client`](/docs/cli-reference/interface/l2tp-client), [`/interface/l2tp-ether`](/docs/cli-reference/interface/l2tp-ether)
- [PPP AAA](/docs/authentication-authorization-accounting/ppp-aaa)
- [IPsec](/docs/virtual-private-networks/ipsec)
- [LAC and LNS setup with Cisco as LAC](/docs/virtual-private-networks/l2tp/lac-and-lns-setup-with-cisco-as-lac)
