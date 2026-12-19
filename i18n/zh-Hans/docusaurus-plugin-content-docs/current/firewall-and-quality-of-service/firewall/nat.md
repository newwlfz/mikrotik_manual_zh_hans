---
sidebar_key: "firewall-and-quality-of-service/firewall/nat"
sidebar_position: 6
title: "NAT"
description: "RouterOS 中的网络地址转换：用于本地网络的 masquerade 和源 NAT、用于端口转发的目的 NAT、hairpin NAT、redirect、1:1 NAT、CGNAT、endpoint-independent NAT 以及 NAT helpers。"
tags:
  - 'nat'
  - 'source-nat'
  - 'destination-nat'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/firewall/nat
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T04:45:58.131Z"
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

当路由器的公网地址发生变化时，改用接口进行匹配，而不是地址。该规则将路由器 `WAN` 接口上任意地址的端口 8443 转发到服务器的端口 443。`dst-address-type=local` 将其限制为路由器自身的地址：

```ros
/ip/firewall/nat
add chain=dstnat action=dst-nat protocol=tcp dst-port=8443 \
    in-interface-list=WAN dst-address-type=local \
    to-addresses=10.0.0.3 to-ports=443 \
    comment="Web server, any public address"
```

## Hairpin NAT

Hairpin NAT 也称为 NAT 回环，允许本地网络中的主机通过路由器的公网地址访问同一网络中的另一台主机。

路由器为 Web 服务器配置了以下目的 NAT 规则：

```ros
/ip/firewall/nat
add chain=dstnat action=dst-nat protocol=tcp \
    dst-address=172.16.16.1 dst-port=443 \
    to-addresses=10.0.0.3 to-ports=443 comment="Web server"
```

当家用 PC 连接到 Web 服务器时，目的 NAT 按预期工作：

1. 客户端发送一个数据包，源地址为 192.168.88.1，目的地址为 172.16.16.1，端口为 443。
2. 路由器将目的地址替换为 10.0.0.3。源地址保持为 192.168.88.1。
3. 服务器回复，源地址为 10.0.0.3，目的地址为 192.168.88.1。
4. 路由器找到该回复所属的连接，并撤销目的 NAT：回复的源地址变为 172.16.16.1。
5. 客户端收到其预期的回复，连接建立。

![The office PC 10.0.0.2 sends a request to the public address 172.16.16.1 (1), the gateway forwards it to the server 10.0.0.3 (2), and the server replies directly to the PC (3)](/img/8e40bd6d38f0e7d5.webp)

与 Web 服务器位于同一网络的客户端在连接公网地址时会出现问题：

1. 客户端发送一个数据包，源地址为 10.0.0.2，目的地址为 172.16.16.1，端口为 443。
2. 路由器将目的地址替换为 10.0.0.3。源地址保持为 10.0.0.2。
3. 服务器回复。请求的源地址位于服务器自身所在的网络中，因此服务器不会将回复发送给路由器：它会以源地址 10.0.0.3 将回复直接发送到 10.0.0.2。
4. 客户端收到回复并将其丢弃，因为客户端预期收到来自 172.16.16.1 的回复，而不是来自 10.0.0.3 的回复。

要解决此问题，请为从本地网络到服务器的连接添加一条源 NAT 规则，即 hairpin NAT 规则：

```ros
/ip/firewall/nat
add chain=srcnat action=masquerade protocol=tcp \
    src-address=10.0.0.0/24 dst-address=10.0.0.3 \
    out-interface-list=LAN comment="Hairpin NAT"
```

按此规则：

1. 客户端发送一个源地址为 10.0.0.2、目的地址为 172.16.16.1、端口为 443 的数据包。
2. 路由器将目的地址替换为 10.0.0.3，同时将源地址替换为自身在本地网络中的地址 10.0.0.1。
3. 服务器向 10.0.0.1 回复。
4. 路由器撤销这两项转换：回复到达客户端时，源地址为 172.16.16.1，目的地址为 10.0.0.2。

服务器看到这些连接来自路由器的地址 10.0.0.1，而不是来自客户端的地址。

要验证，请从本地网络中的主机通过公网地址访问该服务，并查看这两条规则的计数器：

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

## 将 DNS 请求重定向到路由器 {#redirect-dns-requests-to-the-router}

`action=redirect` 将连接发送到路由器本身，而不是其目标地址。本示例使本地网络中的所有主机都使用路由器的 DNS 服务器，无论它们配置了哪个 DNS 服务器。路由器必须应答 DNS 请求：

```ros
/ip/dns
set allow-remote-requests=yes
```

使用该设置后，路由器会在所有接口上应答 DNS 请求。默认防火墙会丢弃来自互联网的请求；若路由器没有此类规则，请添加相应规则，以免路由器成为开放解析器。

```ros
/ip/firewall/nat
add chain=dstnat action=redirect protocol=udp dst-port=53 \
    in-interface-list=LAN to-ports=53 comment="DNS to the router"
add chain=dstnat action=redirect protocol=tcp dst-port=53 \
    in-interface-list=LAN to-ports=53 comment="DNS to the router"
```

本地网络中的主机向任意 DNS 服务器的端口 53 发起请求时，现在都会从路由器获得应答。使用 DNS over HTTPS 或 DNS over TLS 的请求使用其他端口，不会被重定向。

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

## 将公网子网映射到本地地址 {#map-a-public-subnet-to-local-addresses}

`action=netmap` 将一个完整子网逐地址（1:1 NAT）转换为另一个大小相同的子网。在本例中，运营商将公网子网 172.16.16.8/29 路由到路由器，该子网的每个地址都映射到末位相同的本地地址：172.16.16.11 映射到 10.0.0.11，以此类推。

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

第一条规则转换来自互联网、发往公网地址的连接。第二条规则转换本地主机发起的连接，使其以各自的公网地址发出。该规则必须位于 masquerade 规则之前，否则 masquerade 规则会先匹配。

:::warning
第一条规则使所映射主机的所有端口都可从互联网访问，因为默认防火墙接受经过目标 NAT 的连接。请在 forward 链中添加过滤规则，仅接受您希望提供的服务，详情请参阅 [Filter](/docs/firewall-and-quality-of-service/firewall/filter)。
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

运营商级 NAT 可节省公网 IPv4 地址。运营商在其网络内部使用共享地址空间 100.64.0.0/10（RFC 6598），并在边缘路由器上将其转换为一个或一组公网地址。该部署也称为 NAT444，因为涉及三个 IPv4 地址空间，而 NAT44 指单点 NAT。

CGNAT 配置与其他配置一样，也是一条源 NAT 规则。在本示例中，203.0.113.2 是公网地址：

```ros
/ip/firewall/nat
add chain=srcnat action=src-nat src-address=100.64.0.0/10 \
    out-interface-list=WAN to-addresses=203.0.113.2
```

NAT444 使用较少的公网 IPv4 地址，但存在以下主要缺点：

- 执行 CGNAT 的路由器会保留所有转换的状态，这需要大量内存和 CPU 资源。
- 当同一公网地址后的两个用户尝试互相连接时，部分主机游戏会失败。
- 出于法律原因跟踪用户需要额外日志，因为许多家庭共享一个公网地址。
- 所有需要入站连接的功能都会失效。对于单点 NAT，用户可以在其路由器上设置端口转发；使用 CGNAT 时则无法设置。用户无法托管 Web 服务器，且 IP 电话默认无法接收来电。
- 部分 Web 服务器会限制来自单个公网地址的连接数，以抵御 SYN 洪泛等 DoS 攻击。使用 CGNAT 时，该限制会更频繁地达到，服务质量可能受到影响。
- 6to4 需要全局可达地址，在地址可达性受限的网络中无法工作。

源地址或目的地址属于共享地址空间的数据包不得跨越提供商的网络边界转发，提供商必须在与其他网络的链路上对其进行过滤。在边缘路由器上，在防火墙过滤器中丢弃这些数据包。在执行 CGNAT 的路由器上，不要丢弃源地址为共享地址且发往互联网的数据包：过滤器在源 NAT 之前处理数据包，因此这类规则会丢弃用户的流量。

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

提供商可能被要求记录映射地址，这在大规模网络中是个问题。RFC 7422 描述了一种减少日志记录的方法：CGN 路由器不记录每个连接，而是将每个私有地址映射到一个公网地址，并为其分配固定范围的端口。每个映射需要一条规则：

| 内部 IP | 外部 IP 和端口范围 |
| :-- | :-- |
| 100.64.0.1 | 203.0.113.2:5000-5199 |
| 100.64.0.2 | 203.0.113.2:5200-5399 |
| 100.64.0.3 | 203.0.113.2:5400-5599 |
| 100.64.0.4 | 203.0.113.2:5600-5799 |

这些规则取代第一个示例中的单条源 NAT 规则：二者选其一使用。使用脚本创建这些规则，而不是手动编写。修改顶部的六个值以适配你的网络。将脚本保存到文件并使用 `/import` 运行，或将其存储在 `/system/script` 中，以便之后再次创建这些规则。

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

脚本会创建以下规则：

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

端点无关 NAT 会为本地网络的源地址和端口创建映射，并将同一映射用于来自该地址和端口的所有后续数据包，无论其目标为何。第一条规则用于创建映射，且必须位于 masquerade 规则之前：

```ros
/ip/firewall/nat
add chain=srcnat action=endpoint-independent-nat protocol=udp \
    out-interface-list=WAN comment="Endpoint-independent mapping" \
    place-before=[find comment="Masquerade the local network"]
add chain=dstnat action=endpoint-independent-nat protocol=udp \
    in-interface-list=WAN comment="Endpoint-independent filtering"
```

第二条规则启用端点无关过滤：来自互联网任意源、发往已映射地址和端口的数据包，都会转发到该映射对应的本地主机。只要映射存在，这就会将本地主机的每个已映射 UDP 端口向整个互联网开放。

端点无关 NAT 仅适用于 UDP：规则需要 `protocol=udp`。`randomise-ports` 选项会使路由器随机选择映射的公网端口。

背景信息请参阅 RFC 5128 第 2.2.3 节和 2.2.5 节。

## NAT helpers

某些协议会在其数据中携带地址或端口，或者会打开额外的连接，在没有辅助的情况下无法通过 NAT 正常工作。RouterOS 在 `/ip/firewall/service-port` 菜单中为这类协议提供了 NAT 助手：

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

- `ftp`、`tftp`、`irc`、`h323`、`sip`、`pptp` 和 `rtsp` 是这些协议的助手。可以分别禁用它们，其中部分助手还有 `ports` 设置。
- `sip` 助手有两个额外设置。`sip-direct-media` 允许 RTP 媒体流直接从主叫方发往被叫方，默认值为 `yes`。`sip-timeout` 是 SIP UDP 连接的超时时间，默认一小时；某些环境需要更小的值。
- `udplite`、`dccp` 和 `sctp` 内置于连接跟踪。它们无法单独禁用：只有当连接跟踪关闭时它们才会关闭。

当连接跟踪未启用时，所有服务端口都显示为无效，并带有 `I` 标志。

这些设置已在 [`/ip/firewall/service-port`](/docs/cli-reference/ip/firewall/service-port) 的 CLI 参考中说明。所有 NAT 属性均位于 [`/ip/firewall/nat`](/docs/firewall-and-quality-of-service/firewall/nat) 和 [`/ipv6/firewall/nat`](/docs/firewall-and-quality-of-service/firewall/nat) 的 CLI 参考中。
