---
sidebar_key: "firewall-and-quality-of-service/firewall/nat"
sidebar_position: 6
title: "NAT"
description: 'Network address translation in RouterOS: masquerade and source NAT for a local network, destination NAT for port forwarding, hairpin NAT, redirect, 1:1 NAT, CGNAT, endpoint-independent NAT and the NAT helpers.'
tags:
  - 'nat'
  - 'source-nat'
  - 'destination-nat'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/firewall/nat
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T04:16:59.345Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

网络地址转换（NAT）允许本地网络中的主机在内部使用一组 IP 地址，而在外部使用另一组地址。NAT 路由器会重写进出本地网络的数据包的地址。

IPv4 的 NAT 规则位于 `/ip/firewall/nat` 菜单中，IPv6 的 NAT 规则位于 `/ipv6/firewall/nat` 菜单中。RouterOS 不支持 NAT64。

NAT 规则仅匹配连接的第一个数据包。[连接跟踪](/docs/firewall-and-quality-of-service/connection-tracking)会记录该转换，并将其应用于该连接的所有其他数据包。

:::note
添加、更改或删除 NAT 规则不会影响已经建立的连接：它们会保持原有的转换，直到连接结束。如需立即将新规则应用于这些连接，请从连接列表中移除这些连接，详情请参阅[连接跟踪](/docs/firewall-and-quality-of-service/connection-tracking)。
:::

本页示例使用图示中的网络：本地网络 10.0.0.0/24 位于网关 10.0.0.1 之后，通往互联网的接口上的公网地址为 172.16.16.1。接口列表 `WAN` 和 `LAN` 分别包含通往互联网的接口和本地网桥，与默认配置中相同。在你自己的规则中，请将本地网络 10.0.0.0/24、服务器 10.0.0.3 和公网地址 172.16.16.1 替换为你的值。

当一条链中有多条 NAT 规则匹配同一连接时，使用列表中的第一条规则。因此，部分示例将自己的规则放在 masquerade 规则之前，并通过本页 masquerade 示例所添加的注释找到该规则。在你的路由器上，请使用你自己针对本地网络的源 NAT 规则的注释，无论它是 masquerade 规则还是 `src-nat` 规则。

## NAT 与链的类型 {#types-of-nat-and-chains}

![Packet flow chains with the NAT stages marked: dst-nat in prerouting, NAT input, NAT output, and src-nat in postrouting](/img/cb0fefc65cae6a3e.webp)

NAT 有两种类型：

- **Source NAT**（`chain=srcnat`）应用于离开本地网络的数据包。路由器将数据包的私有源地址替换为公共地址，并对回复数据包执行相反的操作。
- **Destination NAT**（`chain=dstnat`）应用于发往本地网络的数据包。路由器将数据包的目标地址替换为本地网络中主机的地址。它最常用于使本地网络中的主机可从互联网访问。

NAT 表还有 `input` 和 `output` 链，分别用于交付给路由器本身的数据包和路由器本身发送的数据包：

- **input** - 处理进入路由器且目标地址为路由器某一地址的数据包。经过路由器的数据包不会由此链的规则处理。
- **output** - 处理路由器本身发送的数据包。经过路由器的数据包不会由此链的规则处理。

## Source NAT

### Masquerade

要允许本地网络中的主机通过路由器的公共地址访问互联网，请使用 `action=masquerade`。路由器将源地址替换为数据包离开时所使用的接口地址。默认配置中已包含此规则。

```ros
/ip/firewall/nat
add chain=srcnat action=masquerade src-address=10.0.0.0/24 \
    out-interface-list=WAN comment="Masquerade the local network"
```

Masquerade 用于可变化的公网地址，例如来自提供商 DHCP 服务器的地址或来自 PPPoE 连接的地址。

当接口关闭或其地址发生变化时，路由器会从连接列表中移除该接口的所有 masqueraded 连接。这样可以加快地址变化后的恢复速度。在具有第二条互联网访问途径的不稳定链路上，这可能会产生副作用：

- 当链路关闭时，路由器会移除 masqueraded 连接。
- 每个被移除连接的下一个数据包到达防火墙时会作为新连接处理。如果主链路尚未恢复，该数据包会经由另一条路由发出，并在那里创建新的 masqueraded 连接。
- 当主链路恢复时，路由会重新使用它，而这些连接的数据包会经由主接口发出但不会被 masquerade。本地地址会泄露到公网。

为避免这种情况，请添加一条 blackhole 路由作为可能消失的路由的替代方案。

### 固定地址的源 NAT {#source-nat-to-a-fixed-address}

当公网地址不变时，可以使用 `action=src-nat` 代替 masquerade，并在 `to-addresses` 中设置地址。对相同流量禁用或删除 masquerade 规则，或将此规则放在它前面：

```ros
/ip/firewall/nat
add chain=srcnat action=src-nat src-address=10.0.0.0/24 \
    out-interface-list=WAN to-addresses=172.16.16.1 \
    comment="Source NAT to the public address"
```

运营商现在看到所有请求都来自 172.16.16.1，而看不到本地网络的地址。使用 `src-nat` 时，接口断开后连接仍保留在连接列表中。

要检查源 NAT 规则，请从本地网络发送流量并查看计数器。该规则会为每个新连接计一个数据包：

```ros
/ip/firewall/nat/print stats where comment~"Source NAT"
```

```text
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN   ACTION   BYTES  PACKETS
;;; Source NAT to the public address
0 srcnat  src-nat     56        1
```

位于 NAT 后的主机不具备真正的端到端连接能力。需要从外部发起连接的协议，以及 UDP 等无连接协议，都可能无法正常工作。本页介绍的 NAT helpers 和 destination NAT 可以绕过这些限制。

## Destination NAT

办公室在网关后有一台 PC 和一台服务器。管理员从互联网上的家用 PC 发起连接。示例使用 172.16.16.1 和 192.168.88.1 代替公网地址：

```mermaid
graph LR
    pc["Office PC<br />10.0.0.2/24"] --- gw
    srv["Office server<br />10.0.0.3/24, SSH"] --- gw
    gw["<b>Gateway</b><br />bridge1 10.0.0.1/24<br />ether1 172.16.16.1"] --- net(("Internet"))
    net --- home["Home PC<br />192.168.88.1"]
```

Destination NAT（通常称为端口转发）使本地网络中的主机可以从互联网访问。在此示例中，管理员希望从家中访问办公室服务器 10.0.0.3 的 SSH 服务。该规则将发往公网地址 172.16.16.1 的 TCP 端口 22 的连接转换到该服务器：

```ros
/ip/firewall/nat
add chain=dstnat action=dst-nat protocol=tcp \
    dst-address=172.16.16.1 dst-port=22 to-addresses=10.0.0.3 \
    comment="SSH to the server"
```

默认防火墙接受经 destination NAT 转换的转发连接，因此不需要过滤规则。在自行构建的防火墙中，请在 forward 链中接受这些连接，详情请参阅 [Filter](/docs/firewall-and-quality-of-service/firewall/filter)。

转发端口不再到达路由器本身：使用该规则后，对公网地址的 SSH 连接会打开服务器，而不是路由器。

要检查该规则，从互联网连接并查看计数器：

```ros
/ip/firewall/nat/print stats where comment~"SSH"
```

```text
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN   ACTION   BYTES  PACKETS
;;; SSH to the server
0 dstnat  dst-nat     60        1
```

端口转发会向互联网上的所有人开放服务。在可能的情况下，将其限制为需要的地址。若要只允许家庭 PC（在示意图中其公网地址为 192.168.88.1），请将其地址添加到规则中：

```ros
/ip/firewall/nat
set [find comment="SSH to the server"] src-address=192.168.88.1
```

要将公网端口转发到服务器的另一个端口，请设置 `to-ports`。此规则将公网地址的 8080 端口转发到服务器的 80 端口上的 Web 服务器：

```ros
/ip/firewall/nat
add chain=dstnat action=dst-nat protocol=tcp \
    dst-address=172.16.16.1 dst-port=8080 \
    to-addresses=10.0.0.3 to-ports=80 \
    comment="Web server on port 8080"
```

When the public address of the router changes, match the interface in place of the address. This rule forwards port 8443 of any address of the router on the `WAN` interfaces to port 443 of the server. `dst-address-type=local` limits it to the addresses of the router itself:

```ros
/ip/firewall/nat
add chain=dstnat action=dst-nat protocol=tcp dst-port=8443 \
    in-interface-list=WAN dst-address-type=local \
    to-addresses=10.0.0.3 to-ports=443 \
    comment="Web server, any public address"
```

## Hairpin NAT

Hairpin NAT, also called NAT loopback, lets a host of the local network reach another host of the same network through the public address of the router.

The router has this destination NAT rule for the web server:

```ros
/ip/firewall/nat
add chain=dstnat action=dst-nat protocol=tcp \
    dst-address=172.16.16.1 dst-port=443 \
    to-addresses=10.0.0.3 to-ports=443 comment="Web server"
```

When the home PC connects to the web server, destination NAT works as expected:

1. The client sends a packet with the source address 192.168.88.1 to the destination address 172.16.16.1, port 443.
2. The router replaces the destination address with 10.0.0.3. The source address stays 192.168.88.1.
3. The server replies with the source address 10.0.0.3 to the destination address 192.168.88.1.
4. The router finds the connection of the reply and undoes the destination NAT: the source address of the reply becomes 172.16.16.1.
5. The client receives the reply that it expects, and the connection is established.

![The office PC 10.0.0.2 sends a request to the public address 172.16.16.1 (1), the gateway forwards it to the server 10.0.0.3 (2), and the server replies directly to the PC (3)](/img/8e40bd6d38f0e7d5.webp)

A client in the same network as the web server has a problem when it connects to the public address:

1. The client sends a packet with the source address 10.0.0.2 to the destination address 172.16.16.1, port 443.
2. The router replaces the destination address with 10.0.0.3. The source address stays 10.0.0.2.
3. The server replies. The source address of the request is in its own network, so the server does not send the reply to the router: it sends it directly to 10.0.0.2, with the source address 10.0.0.3.
4. The client receives the reply and discards it, because it expects a reply from 172.16.16.1 and not from 10.0.0.3.

To solve this, add a source NAT rule for connections from the local network to the server, the hairpin NAT rule:

```ros
/ip/firewall/nat
add chain=srcnat action=masquerade protocol=tcp \
    src-address=10.0.0.0/24 dst-address=10.0.0.3 \
    out-interface-list=LAN comment="Hairpin NAT"
```

With this rule:

1. The client sends a packet with the source address 10.0.0.2 to the destination address 172.16.16.1, port 443.
2. The router replaces the destination address with 10.0.0.3, and also replaces the source address with its own address in the local network, 10.0.0.1.
3. The server replies to 10.0.0.1.
4. The router undoes both translations: the reply reaches the client with the source address 172.16.16.1 and the destination address 10.0.0.2.

The server sees these connections coming from the address of the router, 10.0.0.1, and not from the address of the client.

To check, open the service from a host of the local network through the public address, and look at the counters of both rules:

```ros
/ip/firewall/nat/print stats where comment~"Hairpin|Web server"
```

```text
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN   ACTION      BYTES  PACKETS
;;; Web server on port 8080
0 dstnat  dst-nat        60        1
;;; Web server
1 dstnat  dst-nat       180        3
;;; Hairpin NAT
2 srcnat  masquerade     60        1
```

## Redirect DNS requests to the router

`action=redirect` sends a connection to the router itself instead of its destination. This example makes all hosts of the local network use the DNS server of the router, whatever DNS server they are configured with. The router must answer DNS requests:

```ros
/ip/dns
set allow-remote-requests=yes
```

With this setting the router answers DNS requests on all interfaces. The default firewall drops the requests that arrive from the internet; on a router without such rules, add them, so that the router is not an open resolver.

```ros
/ip/firewall/nat
add chain=dstnat action=redirect protocol=udp dst-port=53 \
    in-interface-list=LAN to-ports=53 comment="DNS to the router"
add chain=dstnat action=redirect protocol=tcp dst-port=53 \
    in-interface-list=LAN to-ports=53 comment="DNS to the router"
```

A host of the local network that asks any DNS server on port 53 now gets its answer from the router. Requests with DNS over HTTPS or DNS over TLS use other ports and are not redirected.

```ros
/ip/firewall/nat/print stats where comment~"DNS"
```

```text
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN   ACTION    BYTES  PACKETS
;;; DNS to the router
3 dstnat  redirect     56        1
;;; DNS to the router
4 dstnat  redirect      0        0
```

## Map a public subnet to local addresses

`action=netmap` translates a whole subnet to another subnet of the same size, address by address (1:1 NAT). In this example the provider routes the public subnet 172.16.16.8/29 to the router. Each address of it is mapped to the local address with the same last bits: 172.16.16.11 to 10.0.0.11, and so on.

```ros
/ip/firewall/nat
add chain=dstnat action=netmap dst-address=172.16.16.8/29 \
    in-interface-list=WAN to-addresses=10.0.0.8/29 \
    comment="1:1 NAT, to the local addresses"
add chain=srcnat action=netmap src-address=10.0.0.8/29 \
    out-interface-list=WAN to-addresses=172.16.16.8/29 \
    comment="1:1 NAT, to the public addresses" \
    place-before=[find comment="Masquerade the local network"]
```

The first rule translates connections from the internet to the public addresses. The second rule translates the connections that the local hosts open, so that they leave with their own public address. It has to be before the masquerade rule, which would otherwise match first.

:::warning
The first rule makes every port of the mapped hosts reachable from the internet, because the default firewall accepts destination NATed connections. Add filter rules in the forward chain that accept only the services that you want to offer, see [Filter](/docs/firewall-and-quality-of-service/firewall/filter).
:::

```ros
/ip/firewall/nat/print stats where comment~"1:1"
```

```text
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN   ACTION  BYTES  PACKETS
;;; 1:1 NAT, to the public addresses
0 srcnat  netmap     56        1
;;; 1:1 NAT, to the local addresses
1 dstnat  netmap     56        1
```

## CGNAT (NAT444)

![A customer network with RFC 1918 addresses behind a CE router, the carrier network 100.64.0.0/10 (RFC 6598) between the CE router and the CGN router, and the internet behind the CGN router](/img/835ed7e13ebaaa1f.webp)

Carrier-grade NAT saves public IPv4 addresses. The provider uses the shared address space 100.64.0.0/10 (RFC 6598) inside its network and translates it to one public address, or to a range of them, on its edge router. The setup is also called NAT444, because three IPv4 address spaces are involved, as opposed to NAT44 for NAT in one place.

The CGNAT configuration is a source NAT rule like any other. In this example 203.0.113.2 is the public address:

```ros
/ip/firewall/nat
add chain=srcnat action=src-nat src-address=100.64.0.0/10 \
    out-interface-list=WAN to-addresses=203.0.113.2
```

NAT444 uses fewer public IPv4 addresses, but it has major drawbacks:

- The router that does CGNAT keeps the state of all translations, which needs a lot of memory and CPU resources.
- Some console games fail when two subscribers behind the same public address try to connect to each other.
- Tracking users for legal reasons needs extra logging, because many households share one public address.
- Everything that needs incoming connections is broken. With NAT in one place, users can set up port forwarding on their router; with CGNAT they cannot. They cannot host a web server, and IP phones cannot receive incoming calls by default.
- Some web servers limit the number of connections from one public address, to counter DoS attacks such as SYN floods. With CGNAT this limit is reached more often, and the service quality can suffer.
- 6to4 needs globally reachable addresses and does not work in networks with addresses of limited reach.

Packets with a source or destination address of the shared address space must not be forwarded across the borders of the provider's network, and providers must filter them on the links to other networks. On the edge router, drop them in the firewall filter. Do not drop packets with a shared source address on their way out to the internet on the router that does the CGNAT: the filter processes a packet before source NAT, so such a rule would drop the traffic of the subscribers.

```ros
/ip/firewall/filter
add chain=input action=drop src-address=100.64.0.0/10 \
    in-interface-list=WAN
add chain=output action=drop dst-address=100.64.0.0/10 \
    out-interface-list=WAN
add chain=forward action=drop src-address=100.64.0.0/10 \
    in-interface-list=WAN
add chain=forward action=drop dst-address=100.64.0.0/10 \
    out-interface-list=WAN
```

Providers can be required to log the mapped addresses, which is a problem in a large network. RFC 7422 describes a way to reduce the logging: instead of logging each connection, the CGN router maps each private address to a public address with a fixed range of ports. This needs a rule for each mapping:

| Inside IP | Outside IP and port range |
| :-- | :-- |
| 100.64.0.1 | 203.0.113.2:5000-5199 |
| 100.64.0.2 | 203.0.113.2:5200-5399 |
| 100.64.0.3 | 203.0.113.2:5400-5599 |
| 100.64.0.4 | 203.0.113.2:5600-5799 |

These rules replace the single source NAT rule of the first example: use one or the other. Create the rules with a script instead of writing them by hand. Change the six values at the top to fit your network. Save the script to a file and run it with `/import`, or store it in `/system/script` to create the rules again later.

```ros
{
######## Adjustable values #########
:local StartingAddress 100.64.0.1
:local ClientCount 2
:local AddressesPerClient 2
:local PublicAddress 203.0.113.2
:local StartingPort 5000
:local PortsPerAddress 200
####################################

# All client chain jump
:local count ($ClientCount * $AddressesPerClient)
:local last ($StartingAddress + $count - 1)
/ip/firewall/nat/add chain=srcnat action=jump jump-target=clients \
    src-address="$StartingAddress-$last"

:local currentPort $StartingPort

:for c from=1 to=$ClientCount do={
    # Specific client chain jumps
    :local first ($StartingAddress + ($AddressesPerClient * ($c - 1)))
    :local range $first
    :if ($AddressesPerClient > 1) do={
        :set range "$first-$($first + $AddressesPerClient - 1)"
    }
    /ip/firewall/nat/add chain=clients action=jump \
        jump-target="client-$c" src-address=$range

    # Translation rules
    :for a from=1 to=$AddressesPerClient do={
        :local addr ($first + $a - 1)
        :local lastPort ($currentPort + $PortsPerAddress - 1)
        :local ports "$currentPort-$lastPort"
        /ip/firewall/nat/add chain="client-$c" action=src-nat \
            protocol=tcp src-address=$addr \
            to-addresses=$PublicAddress to-ports=$ports
        /ip/firewall/nat/add chain="client-$c" action=src-nat \
            protocol=udp src-address=$addr \
            to-addresses=$PublicAddress to-ports=$ports
        :set currentPort ($currentPort + $PortsPerAddress)
    }
}
}
```

The script creates these rules:

```ros
/ip/firewall/nat/print
```

```text
 0  chain=srcnat action=jump jump-target=clients
    src-address=100.64.0.1-100.64.0.4
 
 1  chain=clients action=jump jump-target=client-1
    src-address=100.64.0.1-100.64.0.2
 
 2  chain=client-1 action=src-nat to-addresses=203.0.113.2 to-ports=5000-5199
    protocol=tcp src-address=100.64.0.1
 
 3  chain=client-1 action=src-nat to-addresses=203.0.113.2 to-ports=5000-5199
    protocol=udp src-address=100.64.0.1
 
 4  chain=client-1 action=src-nat to-addresses=203.0.113.2 to-ports=5200-5399
    protocol=tcp src-address=100.64.0.2
 
 5  chain=client-1 action=src-nat to-addresses=203.0.113.2 to-ports=5200-5399
    protocol=udp src-address=100.64.0.2
 
 6  chain=clients action=jump jump-target=client-2
    src-address=100.64.0.3-100.64.0.4
 
 7  chain=client-2 action=src-nat to-addresses=203.0.113.2 to-ports=5400-5599
    protocol=tcp src-address=100.64.0.3
 
 8  chain=client-2 action=src-nat to-addresses=203.0.113.2 to-ports=5400-5599
    protocol=udp src-address=100.64.0.3
 
 9  chain=client-2 action=src-nat to-addresses=203.0.113.2 to-ports=5600-5799
    protocol=tcp src-address=100.64.0.4
 
10  chain=client-2 action=src-nat to-addresses=203.0.113.2 to-ports=5600-5799
    protocol=udp src-address=100.64.0.4
```

## Endpoint-independent NAT

Endpoint-independent NAT creates a mapping for a source address and port of the local network, and uses the same mapping for all later packets from that address and port, whatever their destination. The first rule creates the mappings. It has to be before the masquerade rule:

```ros
/ip/firewall/nat
add chain=srcnat action=endpoint-independent-nat protocol=udp \
    out-interface-list=WAN comment="Endpoint-independent mapping" \
    place-before=[find comment="Masquerade the local network"]
add chain=dstnat action=endpoint-independent-nat protocol=udp \
    in-interface-list=WAN comment="Endpoint-independent filtering"
```

The second rule enables endpoint-independent filtering: a packet from any source on the internet that arrives for a mapped address and port is forwarded to the local host of the mapping. This opens each mapped UDP port of the local hosts to the whole internet for as long as the mapping exists.

Endpoint-independent NAT works only with UDP: the rules need `protocol=udp`. The `randomise-ports` option makes the router choose the public port of a mapping at random.

See RFC 5128, sections 2.2.3 and 2.2.5, for the background.

## NAT helpers

Some protocols carry addresses or ports inside their data, or open additional connections, and do not work through NAT without help. RouterOS has NAT helpers for such protocols in the `/ip/firewall/service-port` menu:

```ros
/ip/firewall/service-port/print
```

```text
Flags: X - DISABLED, I - INVALID
Columns: NAME, PORTS
#   NAME     PORTS
0   ftp         21
1   tftp        69
2 X irc       6667
3   h323          
4   sip       5060
              5061
5   pptp          
6 X rtsp       554
7   udplite       
8   dccp          
9   sctp          
```

- `ftp`, `tftp`, `irc`, `h323`, `sip`, `pptp` and `rtsp` are helpers for these protocols. You can disable each of them, and some have a `ports` setting.
- The `sip` helper has two more settings. `sip-direct-media` allows the RTP media stream to go directly from the caller to the callee; the default is `yes`. `sip-timeout` is the timeout of SIP UDP connections, one hour by default; some setups need a lower value.
- `udplite`, `dccp` and `sctp` are built into connection tracking. They cannot be disabled separately: they are off only when connection tracking is off.

When connection tracking is not active, all service ports are shown as invalid, with the `I` flag.

The settings are described in the CLI reference of [`/ip/firewall/service-port`](/docs/cli-reference/ip/firewall/service-port). All NAT properties are in the CLI reference of [`/ip/firewall/nat`](/docs/firewall-and-quality-of-service/firewall/nat) and [`/ipv6/firewall/nat`](/docs/firewall-and-quality-of-service/firewall/nat).
