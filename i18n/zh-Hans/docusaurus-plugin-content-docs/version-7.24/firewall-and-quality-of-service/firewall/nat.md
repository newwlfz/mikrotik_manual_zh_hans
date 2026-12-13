---
title: "NAT"
description: 'NAT in MikroTik RouterOS enables IPv4 address translation between private and public networks, supporting both source NAT (masquerading) for hiding internal IPs and destination NAT for redirecting external traffic to specific internal devices. The documentation explains configuration rules, types of NAT, and troubleshooting tips for connection tracking issues.'
tags:
  - 'nat'
  - 'source-nat'
  - 'destination-nat'
source: https://manual.mikrotik.com/docs/7.24/firewall-and-quality-of-service/firewall/nat
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T07:12:47.148Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

网络地址转换（NAT）是一种互联网标准，允许局域网中的主机使用一组 IP 地址进行内部通信，并使用另一组 IP 地址进行外部通信。使用 NAT 的局域网称为 *NAT 网络*。要使 NAT 正常工作，每个 *NAT 网络* 中都应有一个 NAT 网关。NAT 网关（NAT 路由器）在数据包往返局域网的过程中执行 IP 地址重写。在 RouterOS 中，NAT 支持 IPv4。RouterOS 不支持 NAT64。

NAT 仅匹配连接的第一个数据包，连接跟踪会记住该操作，并对属于同一连接的所有其他数据包执行该操作。

:::danger
每当更改或添加 NAT 规则时，都应清除连接跟踪表；否则，在连接条目过期之前，NAT 规则可能看起来未正常工作。
:::

## NAT 类型 {#types-of-nat}

![](/img/cb0fefc65cae6a3e.webp)

NAT 有两种类型：

- **源 NAT 或 srcnat。**此类 NAT 作用于源自经 NAT 转换的网络的数据包。NAT 路由器会在 IP 数据包经过路由器时，将其私有源地址替换为新的公网 IP 地址。对反向传输的应答数据包则应用相反的操作。
- **目标 NAT 或 dstnat。**此类 NAT 作用于发往经 NAT 转换的网络的数据包。它最常用于使私有网络中的主机可从互联网访问。执行 dstnat 的 NAT 路由器会在 IP 数据包经过路由器前往私有网络时，替换该数据包的目标 IP 地址。

自 RouterOS v7 起，防火墙 NAT 新增了 *INPUT* 和 *OUTPUT* 两条链，本机运行的应用程序接收和发送的数据包会经过这两条链：

- **input** - 用于处理从某个接口进入路由器、且目标 IP 地址为路由器自身某个地址的数据包。经过路由器的数据包不会按照 input 链的规则处理。
- **output** - 用于处理由路由器产生并通过某个接口离开路由器的数据包。经过路由器的数据包不会按照 output 链的规则处理。

### 目的地址 NAT {#destination-nat}

![](/img/6cea619bfc3c118c.webp)

网络地址转换通过修改数据包 IP 报头中的网络地址信息来完成。下面来看一个常见场景：网络管理员希望从互联网访问办公服务器。

要允许从互联网连接到本地 IP 为 10.0.0.3 的办公服务器，此时必须在办公网关路由器上配置一条目的地址转换规则：

```ros
/ip/firewall/nat/add chain=dstnat action=dst-nat dst-address=172.16.16.1 dst-port=22 to-addresses=10.0.0.3 protocol=tcp
```

上述规则的含义是：当入站连接请求 TCP 端口 22 且目的地址为 172.16.16.1 时，使用 *dst-nat* 动作，并将数据包重定向到本地 IP 地址为 10.0.0.3、端口为 22 的设备。

:::tip
若只想允许来自家中 PC 的访问，可以用 *“src-address=192.168.88.1”* 改进 *dst-nat* 规则，该地址（在本例中）是家中 PC 的公网 IP 地址。这样也被认为更安全！
:::

### 源 NAT {#source-nat}

如果希望把本地设备隐藏在上游 ISP 分配的公网 IP 地址之后，应配置 MikroTik 路由器的源网络地址转换（masquerading）功能。
假设要将办公室的计算机和服务器都隐藏在公网 IP 172.16.16.1 之后，规则将如下所示：

```ros
/ip/firewall/nat/add chain=srcnat src-address=10.0.0.0/24 action=src-nat to-addresses=172.16.16.1 out-interface=WAN
```

现在，ISP 将看到所有以 IP 172.16.16.1 发出的请求，而看不到你 LAN 网络的 IP 地址。

#### Masquerade

防火墙 NAT `action=masquerade` 是 `action=srcnat` 的一个独特变体。它专为公网 IP 可能随机变化的场景而设计，例如 DHCP 服务器更改了分配的 IP，或 PPPoE 隧道在断开连接后获得不同的 IP，简而言之——**当公网 IP 为动态时**。

```ros
/ip/firewall/nat/add chain=srcnat src-address=10.0.0.0/24 action=masquerade out-interface=WAN
```

每当接口断开连接和/或其 IP 地址发生变化时，路由器都会清除与该接口相关的所有 masquerade 连接跟踪条目，从而缩短公网 IP 变化后的系统恢复时间。如果使用 `srcnat` 而不是 `masquerade`*,* 连接跟踪条目会保留，链路故障后连接可以直接恢复。

遗憾的是，当主链路断开后连接被路由到其他链路时，这可能会给不稳定的链路带来一些问题。在这种情况下，可能会发生以下情况：

- 断开连接时，所有相关的连接跟踪条目都会被清除。
- 来自每个已清除（先前经过 masquerade）的连接的下一个数据包会以 *new* 状态进入防火墙；并且，如果主接口尚未恢复，该数据包将通过备用路由（如果有）发出，从而创建一个新的 masquerade 连接。
- 主链路恢复，路由重新走主链路，因此属于现有连接的数据包会经主接口发送而不再经过 masquerade，从而将本地 IP 泄露到公网。

To work around this situation, a **blackhole** route can be created as an alternative to the route that might disappear on disconnect.

Hosts behind a NAT-enabled router do not have true end-to-end connectivity. Therefore, some Internet protocols might not work in scenarios with NAT. Services that require the initiation of a TCP connection from outside the private network or stateless protocols such as UDP can be disrupted.

To overcome these limitations, RouterOS includes a number of so-called NAT helpers that enable NAT traversal for various protocols.

:::tip
Though Source NAT and masquerading perform the same fundamental function: mapping one address space into another one, the details differ slightly. Most noticeably, masquerading chooses the source IP address for the outbound packet from the IP bound to the interface through which the packet will exit.
:::

#### CGNAT (NAT444)

![](/img/835ed7e13ebaaa1f.webp)

To combat IPv4 address exhaustion, RFC 6598 was deployed. The idea is to use the shared 100.64.0.0/10 address space inside the carrier's network and perform NAT on the carrier's edge router to a single public IP or public IP range.

Because of the nature of such a setup, it is also called NAT444, as opposed to a NAT44 network for a 'normal' NAT environment. Three different IPv4 address spaces are involved.

CGNAT configuration on RouterOS does not differ from any other regular source NAT configuration:

```ros
/ip/firewall/nat
 add chain=srcnat action=src-nat src-address=100.64.0.0/10 to-address=2.2.2.2 out-interface=<public_if>
```

Where:

- 2.2.2.2 - public IP address.
- public\_if - interface on the provider's edge router connected to the internet.

The advantage of NAT444 is obvious: fewer public IPv4 addresses are used. But this technique comes with major drawbacks:

- The service provider router performing CGNAT needs to maintain a state table for all the address translations: this requires a lot of memory and CPU resources.
- Console gaming problems. Some games fail when two subscribers using the same outside public IPv4 address try to connect to each other.
- Tracking users for legal reasons means extra logging, as multiple households go behind one public address.
- Anything requiring incoming connections is broken. While this already was the case with regular NAT, end-users could usually still set up port forwarding on their NAT router. CGNAT makes this impossible. This means no web servers can be hosted here, and IP Phones cannot receive incoming calls by default either.
- Some web servers only allow a maximum number of connections from the same public IP address, as a means to counter DoS attacks like SYN floods. Using CGNAT, this limit is reached more often and some services may be of poor quality.
- 6to4 requires globally reachable addresses and will not work in networks that employ addresses with a limited topological span.

Packets with Shared Address Space source or destination addresses MUST NOT be forwarded across Service Provider boundaries. Service Providers MUST filter such packets on ingress links. In RouterOS this can be easily done with firewall filters on edge routers:

```ros
/ip/firewall/filter
 add chain=input src-address=100.64.0.0/10 action=drop in-interface=<public_if>
 add chain=output dst-address=100.64.0.0/10 action=drop out-interface=<public_if>
 add chain=forward src-address=100.64.0.0/10 action=drop in-interface=<public_if>
 add chain=forward src-address=100.64.0.0/10 action=drop out-interface=<public_if>
 add chain=forward dst-address=100.64.0.0/10 action=drop out-interface=<public_if>
```

Service providers may be required to log mapped addresses, in a large CGN deployed network which may be a problem. Fortunately, RFC 7422 suggests a way to manage CGN translations in such a way as to significantly reduce the amount of logging required while providing traceability for abuse response.

RFC states that instead of logging each connection, CGNs could deterministically map customer private addresses (received on the customer-facing interface of the CGN, a.k.a. internal side) to public addresses extended with port ranges.

That means that separate NAT rules have to be added to achieve individual mappings such as the ones seen in the example below:

|  |  |
| :-- | :-- |
| **Inside IP** | **Outside IP/Port range** |
| 100.64.0.1 | 2.2.2.2:5000-5199 |
| 100.64.0.2 | 2.2.2.2:5200-5399 |
| 100.64.0.3 | 2.2.2.2:5400-5599 |
| 100.64.0.4 | 2.2.2.2:5600-5799 |
| 100.64.0.5 | 2.2.2.2:5800-5999 |

Instead of writing the rules by hand, it is suggested to use a script instead. The following example could be adapted to any requirements of your setup.

```ros
{
######## Adjustable values #########
:local StartingAddress 100.64.0.1
:local ClientCount 5
:local AddressesPerClient 2
:local PublicAddress 2.2.2.2
:local StartingPort 5000
:local PortsPerAddress 200
####################################

# All client chain jump
/ip/firewall/nat/add chain=srcnat action=jump jump-target=clients \
    src-address="$StartingAddress-$($StartingAddress + ($ClientCount * $AddressesPerClient) - 1)"

:local currentPort $StartingPort

:for c from=1 to=$ClientCount do={
    # Specific client chain jumps
    :if ($AddressesPerClient > 1) do={
      /ip/firewall/nat/add chain=clients action=jump jump-target="client-$c" \
      src-address="$($StartingAddress + ($AddressesPerClient * ($c - 1)))-$($StartingAddress + ($AddressesPerClient * $c -1))"
    } else={
      /ip/firewall/nat/add chain=clients action=jump jump-target="client-$c" \
      src-address="$($StartingAddress + ($AddressesPerClient * ($c - 1)))"
    }

    # Translation rules
    :for a from=1 to=$AddressesPerClient do={
      /ip/firewall/nat/add chain="client-$c" action=src-nat protocol=tcp \
      src-address="$($StartingAddress + (($c -1) * $AddressesPerClient) + $a - 1)" to-address=$PublicAddress to-ports="$currentPort-$($currentPort + $PortsPerAddress - 1)"
      /ip/firewall/nat/add chain="client-$c" action=src-nat protocol=udp \
      src-address="$($StartingAddress + (($c -1) * $AddressesPerClient) + $a - 1)" to-address=$PublicAddress to-ports="$currentPort-$($currentPort + $PortsPerAddress - 1)"
      :set currentPort ($currentPort + $PortsPerAddress)
    }
}
}
```

The six local values can be adjusted, and the script can be either simply pasted in the terminal or it can be stored in the system script section, in case the configuration needs to be regenerated later.

After execution, you should get a set of rules:

```ros
[admin@MikroTik] > ip firewall nat print
Flags: X - disabled, I - invalid; D - dynamic
 0    chain=srcnat action=jump jump-target=clients
      src-address=100.64.0.1-100.64.0.10

 1    chain=clients action=jump jump-target=client-1
      src-address=100.64.0.1-100.64.0.2

 2    chain=client-1 action=src-nat to-addresses=2.2.2.2 to-ports=5000-5199
      protocol=tcp src-address=100.64.0.1

 3    chain=client-1 action=src-nat to-addresses=2.2.2.2 to-ports=5000-5199
      protocol=udp src-address=100.64.0.1

 4    chain=client-1 action=src-nat to-addresses=2.2.2.2 to-ports=5200-5399
      protocol=tcp src-address=100.64.0.2

 5    chain=client-1 action=src-nat to-addresses=2.2.2.2 to-ports=5200-5399
      protocol=udp src-address=100.64.0.2

 6    chain=clients action=jump jump-target=client-2
      src-address=100.64.0.3-100.64.0.4

 7    chain=client-2 action=src-nat to-addresses=2.2.2.2 to-ports=5400-5599
      protocol=tcp src-address=100.64.0.3

 8    chain=client-2 action=src-nat to-addresses=2.2.2.2 to-ports=5400-5599
      protocol=udp src-address=100.64.0.3

 9    chain=client-2 action=src-nat to-addresses=2.2.2.2 to-ports=5600-5799
      protocol=tcp src-address=100.64.0.4

10    chain=client-2 action=src-nat to-addresses=2.2.2.2 to-ports=5600-5799
      protocol=udp src-address=100.64.0.4

11    chain=clients action=jump jump-target=client-3
      src-address=100.64.0.5-100.64.0.6

12    chain=client-3 action=src-nat to-addresses=2.2.2.2 to-ports=5800-5999
      protocol=tcp src-address=100.64.0.5

13    chain=client-3 action=src-nat to-addresses=2.2.2.2 to-ports=5800-5999
      protocol=udp src-address=100.64.0.5

14    chain=client-3 action=src-nat to-addresses=2.2.2.2 to-ports=6000-6199
      protocol=tcp src-address=100.64.0.6

15    chain=client-3 action=src-nat to-addresses=2.2.2.2 to-ports=6000-6199
      protocol=udp src-address=100.64.0.6

[...]
```

#### Hairpin NAT

Hairpin network address translation (*NAT Loopback*) is where a device on the LAN can access another machine on the LAN via the public IP address of the gateway router.

![](/img/6cea619bfc3c118c.webp)

In the above example, the gateway router has the following `dst-nat` configuration rule:

```ros
/ip/firewall/nat/add chain=dstnat action=dst-nat dst-address=172.16.16.1 dst-port=443 to-addresses=10.0.0.3 to-ports=443 protocol=tcp
```

When a user from the PC at home establishes a connection to the web server, the router performs DST NAT as configured:

1. The client sends a packet with a source IP address of 192.168.88.1 to a destination IP address of 172.16.16.1 on port 443 to request some web resources.
2. The router destination NATs the packet to 10.0.0.3 and replaces the destination IP address in the packet accordingly. The source IP address stays the same: 192.168.88.1.
3. The server replies to the client's request and the reply packet has a source IP address of 10.0.0.3 and a destination IP address of 192.168.88.1.
4. The router determines that the packet is part of a previous connection and undoes the destination NAT, and puts the original destination IP address into the source IP address field. The destination IP address is 192.168.88.1, and the source IP address is 172.16.16.1.
5. The client receives the reply packet it expects, and the connection is established.

![](/img/8e40bd6d38f0e7d5.webp)

But there will be a **problem** when a client on the same network as the web server requests a connection to the web server's **public** IP address:

1. The client sends a packet with a source IP address of 10.0.0.2 to a destination IP address of 172.16.16.1 on port 443 to request some web resources.
2. The router destination NATs the packet to 10.0.0.3 and replaces the destination IP address in the packet accordingly. The source IP address stays the same: 10.0.0.2.
3. The server replies to the client's request. However, the source IP address of the request is on the same subnet as the web server. The web server does not send the reply back to the router but sends it back directly to 10.0.0.2 with a source IP address in the reply of 10.0.0.3.
4. The client receives the reply packet, but it discards it because it expects a packet back from 172.16.16.1, and not from 10.0.0.3.

To resolve this issue, we will configure a new *src-nat* rule (the hairpin NAT rule) as follows:

```ros
/ip/firewall/nat
add action=masquerade chain=srcnat dst-address=10.0.0.3 out-interface=LAN protocol=tcp src-address=10.0.0.0/24
```

After configuring the rule above:

1. The client sends a packet with a source IP address of 10.0.0.2 to a destination IP address of 172.16.16.1 on port 443 to request some web resources.
2. The router destination NATs the packet to 10.0.0.3 and replaces the destination IP address in the packet accordingly. It also source NATs the packet and replaces the source IP address in the packet with the IP address on its LAN interface. The destination IP address is 10.0.0.3, and the source IP address is 10.0.0.1.
3. The web server replies to the request and sends the reply with a source IP address of 10.0.0.3 back to the router's LAN interface IP address of 10.0.0.1.
4. The router determines that the packet is part of a previous connection and undoes both the source and destination NAT and puts the original destination IP address of 172.16.16.1 into the source IP address field and the original source IP address of 10.0.0.2 into the destination IP address field.

### Endpoint-Independent NAT

Endpoint-independent NAT creates a mapping in the source NAT and uses the same mapping for all subsequent packets with the same source IP and port. This mapping is created with the following rule:

```ros
/ip/firewall/nat
add action=endpoint-independent-nat chain=srcnat out-interface=WAN protocol=udp
```

This mapping allows running source-independent filtering, which allows forwarding packets from any source from WAN to the mapped internal IP and port. The following rule enables filtering:

```ros
/ip/firewall/nat
add action=endpoint-independent-nat chain=dstnat in-interface=WAN protocol=udp
```

:::danger
Endpoint-independent NAT works only with the UDP protocol.
:::

Additionally, endpoint-independent-nat can take a few other parameters:

- `randomize-port` - randomize which public port connections will be mapped to.

More info [RFC 5128](https://www.ietf.org/rfc/rfc5128.txt) section 2.2.3 and 2.2.5

## NAT Helpers

Hosts behind a NAT-enabled router do not have true end-to-end connectivity. Therefore, some Internet protocols might not work in scenarios with NAT. To overcome these limitations RouterOS includes a number of NAT helpers that enable NAT traversal for various protocols.

Nat helpers can be managed from the `/ip/firewall/service-ports` menu.

List of available nat helpers:

| Helper | Description |
| :-- | :-- |
| **FTP** | FTP service helper |
| **H323** | H323 service helper |
| **IRC** | IRC service helper |
| **PPTP** | PPTP (GRE) tunneling helper |
| **UDPLITE** | UDP-Lite service helper |
| **DCCP** | DCCP service helper |
| **SCTP** | SCTP service helper |
| **SIP** | SIP helper. Additional options: `sip-direct-media` allows redirecting the RTP media stream to go directly from the caller to the callee. The default value is `yes`. `sip-timeout` allows adjusting TTL of SIP UDP connections. Default: 1 hour. In some setups, you have to reduce that. |
| **TFTP** | TFTP service helper |
| **RTSP** | RTSP service helper |

:::warning
If connection tracking is not enabled then firewall service ports will be shown as inactive

**Warning:** **udplite**, **dccp**, and **sctp** are built-in services of the connection tracking. Since these are not separately loaded modules, they cannot be disabled separately; they are disabled together with the connection tracking.
:::
