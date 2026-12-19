---
sidebar_key: "firewall-and-quality-of-service/firewall/filter"
sidebar_position: 3
title: "Filter"
description: 'The firewall filter of RouterOS accepts or drops packets in the input, forward and output chains. Add rules to the default firewall, for example to allow a service from the internet, block a device or isolate a guest network, or build an IPv4 and IPv6 firewall from the start.'
tags:
  - 'firewall'
  - 'filtering'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/firewall/filter
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T04:16:59.345Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

防火墙过滤决定路由器接受哪些数据包、丢弃哪些数据包：经过路由器进出网络的数据包、发往路由器自身的数据包，以及路由器发出的数据包。

过滤规则位于 IPv4 的 `/ip/firewall/filter` 菜单和 IPv6 的 `/ipv6/firewall/filter` 菜单中。MikroTik 家庭和办公路由器的默认配置已包含保护路由器和本地网络免受互联网侵害的防火墙。本页第一部分向该防火墙添加规则，第二部分从头构建防火墙。

## 链和规则顺序 {#chains-and-rule-order}

过滤器有三个预定义链，无法删除。在路由决策之后，数据包经过 input 链或 forward 链，而路由器发出的数据包经过 output 链：

```mermaid
graph LR
    in(["In-interface"]) --> pre["Prerouting<br />raw, connection tracking,<br />mangle, dst-nat"] --> rd{"Routing<br />decision"}
    rd -->|"for the router"| mi["Mangle input"] --> fi["<b>Filter input</b>"] --> proc["Router<br />processes"]
    rd -->|"through the router"| mf["Mangle forward"] --> ff["<b>Filter forward</b>"] --> post["Postrouting<br />mangle, src-nat, queues"]
    proc --> mo["Raw output, connection<br />tracking, mangle output"] --> fo["<b>Filter output</b>"] --> post
    post --> out(["Out-interface"])
```

[RouterOS 中的数据包流](/docs/firewall-and-quality-of-service/packet-flow-in-routeros#chains)展示了各个链中所有步骤的顺序。

- **input** - 处理进入路由器且目的地址为路由器自身地址之一的数据包。穿过路由器的数据包不会经过 input 链规则的匹配。
- **forward** - 处理穿过路由器的数据包。
- **output** - 处理路由器自身发出的数据包。穿过路由器的数据包不会经过 output 链规则的匹配。

路由器会从上到下依次将数据包与链中的规则进行匹配。第一条匹配的规则决定数据包的处理方式。执行 `accept`、`drop` 或 `reject` 等动作后，路由器不再检查其余规则。执行 `action=passthrough` 后，路由器继续检查下一条规则。未匹配任何规则的数据包会被接受。因此规则的顺序很重要：位于已匹配的 `accept` 或 `drop` 规则之后的规则不会看到该数据包。

你可以添加自定义链，并使用 `action=jump` 将数据包发送到这些链中。本页中关于 ICMP 的部分给出了一个示例。

构建过滤器有两种方式：

- 接受所需的流量并丢弃其他所有流量。这种方式更安全，在服务配置错误时能限制损害范围，但每新增一项服务都必须添加一条规则。
- 只丢弃不需要的流量并接受其他所有流量。在无法列出用户所需全部服务的网络中（例如客户网络），这种方式工作量更小。

默认防火墙对来自互联网的流量采用第一种方式。

## 向默认防火墙添加规则 {#add-rules-to-the-default-firewall}

本节示例适用于默认配置包含防火墙的路由器。请在 WinBox 或 WebFig 的终端中，或通过 SSH 输入命令。这些示例使用默认配置中的 `WAN` 和 `LAN` 接口列表：`WAN` 包含连接互联网的接口，`LAN` 包含本地网桥。

每个示例都使用 `place-before=[find comment="..."]` 将其规则放在默认防火墙的某条规则之前，该参数通过注释查找那条规则。如果路由器上不存在该注释，命令将失败并提示“no such item”：请使用 `/ip/firewall/filter/print` 查看规则，并使用新规则必须位于其前面的那条规则的注释。未使用 `place-before` 添加的规则会放到链的末尾，即丢弃流量的规则之后。

默认防火墙通过其前几条规则接受已建立连接的数据包。因此，大多数规则只需处理连接的第一个数据包。

这些示例是 IPv4 规则。如果网络还使用 IPv6，请在 `/ipv6/firewall/filter` 中添加对应的规则：IPv4 规则无法阻止 IPv6 流量。

### 允许从互联网访问路由器的服务 {#allow-access-to-a-service-of-the-router-from-the-internet}

默认防火墙会丢弃从互联网到达路由器自身的数据，ICMP 除外。要从另一个具有固定公网地址的位置使用 WinBox 管理路由器，请在丢弃其余流量的规则之前，接受来自该地址的 TCP 端口 8291。将 198.51.100.7 替换为发起连接的公网地址：

```ros
/ip/firewall/filter
add chain=input action=accept protocol=tcp dst-port=8291 \
    src-address=198.51.100.7 in-interface-list=WAN \
    comment="WinBox from the office" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
```

仅接受来自可信地址的管理服务，切勿接受来自整个互联网的此类访问。对于来自会变化的地址的访问，请使用 VPN。

要检查规则，请从该地址连接并查看规则的计数器：

```ros
/ip/firewall/filter/print stats where comment~"WinBox"
```

```text
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN  ACTION  BYTES  PACKETS
;;; WinBox from the office
0 input  accept     60        1
```

### 允许路由协议 {#allow-routing-protocols}

默认防火墙会丢弃从 `LAN` 接口列表之外的接口到达的路由协议数据包。在此类接口上运行的路由协议（例如在通往另一台路由器的链路上运行 OSPF）将无法获得邻居。请在丢弃其余数据包的规则之前接受该协议，并匹配接口或邻居的地址，以免该规则将该协议开放给整个互联网。`bridge` 的端口不需要规则：其数据包从网桥到达，而网桥位于 `LAN` 列表中。

| Protocol | Rule matcher |
| :-- | :-- |
| OSPF | `protocol=ospf` (IP protocol 89), in `/ip/firewall/filter` and, for OSPFv3, in `/ipv6/firewall/filter` |
| BFD (single hop) | `protocol=udp dst-port=3784`, in `/ip/firewall/filter` and, for BFD over IPv6, in `/ipv6/firewall/filter` |
| BFD (multihop, also `check-gateway=bfd`) | `protocol=udp dst-port=4784` with the neighbor's `src-address` |
| RIP | `protocol=udp dst-port=520` |
| RIPng | `protocol=udp dst-port=521`, in `/ipv6/firewall/filter` |
| BGP | `protocol=tcp dst-port=179` |

要在 ether2 上运行 OSPF 和 BFD（ether2 是通往另一台路由器且不是网桥端口的链路）：

```ros
/ip/firewall/filter
add chain=input action=accept protocol=ospf in-interface=ether2 \
    comment="OSPF on ether2" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
add chain=input action=accept protocol=udp dst-port=3784 \
    in-interface=ether2 comment="BFD on ether2" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
```

对于 OSPFv3，请将相同的 OSPF 规则添加到 IPv6 防火墙：

```ros
/ipv6/firewall/filter
add chain=input action=accept protocol=ospf in-interface=ether2 \
    comment="OSPF on ether2" \
    place-before=[find comment="defconf: drop everything else not coming from LAN"]
```

BGP 使用 TCP 连接。当路由器自身向邻居发起连接时，回复会作为已建立的连接通过。当邻居主动发起连接时，路由器需要一条针对 TCP 端口 179 的规则。匹配邻居的地址：

```ros
/ip/firewall/filter
add chain=input action=accept protocol=tcp dst-port=179 \
    src-address=198.51.100.1 in-interface-list=WAN \
    comment="BGP from 198.51.100.1" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
```

该规则仅在 `WAN` 接口上接受邻居的地址，因此源地址为该地址、但出现在其他接口上的数据包不会匹配。

这些规则会接受该链路上所有设备的协议流量。当其他设备可以访问该链路时，请使用[身份验证](/docs/user-guides/routing-and-networking-protocols/unicast/ospf)保护 OSPF。

要检查规则，请查看规则的计数器以及每种协议的邻居：

```ros
/ip/firewall/filter/print stats where comment~"on ether2|BGP from"
/routing/ospf/neighbor/print
/routing/bfd/session/print
/routing/bgp/session/print
```

其余设置请参阅以下协议页面：[OSPF](/docs/user-guides/routing-and-networking-protocols/unicast/ospf)、[BFD](/docs/user-guides/routing-and-networking-protocols/unicast/bfd)、[RIP](/docs/user-guides/routing-and-networking-protocols/unicast/rip) 和 [BGP](/docs/user-guides/routing-and-networking-protocols/unicast/bgp/peering-sessions)。

### 阻止设备访问互联网 {#block-a-device-from-the-internet}

要阻止本地网络中的某台设备访问互联网，请在 forward 链中丢弃其数据包。在本示例中，IP 摄像机的地址为 192.168.88.50。请在 `/ip/dhcp-server/lease` 中为该设备配置静态租约，以免其地址发生变化。

```ros
/ip/firewall/filter
add chain=forward action=drop src-address=192.168.88.50 \
    out-interface-list=WAN comment="No internet for the camera" \
    place-before=[find comment="defconf: fasttrack"]
```

该规则位于 FastTrack 和接受已建立连接的规则之前，因此也会匹配已经打开的连接的数据包。本页中关于阻止已打开连接的章节介绍了如何处理经 FastTrack 处理的连接。摄像机仍可访问路由器和本地网络中的设备。

当摄像头尝试访问互联网时，该规则的计数器会增加：

```ros
/ip/firewall/filter/print stats where comment~"camera"
```

```text
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN    ACTION  BYTES  PACKETS
;;; No internet for the camera
1 forward  drop      168        3
```

### 拒绝而非丢弃 {#reject-instead-of-drop}

被丢弃的数据包不会收到任何回应，因此发送主机上的应用程序会一直等待直至超时。使用 `action=reject` 时，路由器会返回错误响应，应用程序随即立即失败。此示例通过 TCP 重置拒绝本地网络中的主机经路由器发起的 Telnet 连接：

```ros
/ip/firewall/filter
add chain=forward action=reject reject-with=tcp-reset \
    protocol=tcp dst-port=23 in-interface-list=LAN \
    comment="No Telnet from the LAN" \
    place-before=[find comment="defconf: fasttrack"]
```

本地网络中的主机发起 Telnet 连接后，现在会立即收到“connection refused”，无需等待。对于自己网络中的主机使用 `reject`，对于来自互联网的流量使用 `drop`，这样路由器就不会响应端口扫描。

```ros
/ip/firewall/filter/print stats where comment~"Telnet"
```

```text
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN    ACTION  BYTES  PACKETS
;;; No Telnet from the LAN
5 forward  reject     60        1
```

### Keep a guest network away from the local network

The default firewall does not separate the networks behind the router from each other: a device in a guest network can reach the devices of the main network. In this example the guest network is on the interface `bridge-guest`. The rules let the guests reach the internet and the DNS server of the router. They do not separate the guest devices from each other.

```ros
/interface/list
add name=GUEST
/interface/list/member
add list=GUEST interface=bridge-guest
/ip/firewall/filter
add chain=forward action=drop connection-state=new \
    in-interface-list=GUEST out-interface-list=!WAN \
    comment="Guests reach only the internet" \
    place-before=[find comment="defconf: fasttrack"]
add chain=input action=accept protocol=udp dst-port=53 \
    in-interface-list=GUEST comment="DNS for guests" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
add chain=input action=accept protocol=tcp dst-port=53 \
    in-interface-list=GUEST comment="DNS for guests" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
```

- The forward rule drops new connections from the guest network to everything that is not the internet. Because it matches only `connection-state=new`, the devices of the local network can still open connections to the guest devices.
- The interface `bridge-guest` must not be in the `LAN` list: check with `/interface/list/member/print`. The default rule "drop all not coming from LAN" then keeps the guests away from the router itself, except for ICMP. The two input rules make an exception for DNS, which the router answers when `allow-remote-requests=yes` is set in `/ip/dns`.
- The interface to the internet must be in the `WAN` list, or the forward rule also drops the guests' internet traffic.
- The DHCP server of the router works for the guest network without a firewall rule.
- Connections from guests to the local network that are already open stay open. The section about blocking an open connection on this page shows how to remove them.

To check the rules, try to reach a device of the local network from a guest device, and look at the counters:

```ros
/ip/firewall/filter/print stats where in-interface-list=GUEST
```

```text
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN    ACTION  BYTES  PACKETS
;;; DNS for guests
2 input    accept     56        1
;;; DNS for guests
3 input    accept      0        0
;;; Guests reach only the internet
4 forward  drop      168        3
```

### Log what a rule drops

To see which packets a rule drops, turn on logging for the rule. This example logs what the default firewall drops in the input chain:

```ros
/ip/firewall/filter
set [find comment="defconf: drop all not coming from LAN"] \
    log=yes log-prefix="input-drop"
```

The log entries start with the prefix. They show the interface, the addresses, the protocol and the ports of each packet:

```ros
/log/print where message~"input-drop"
```

This rule drops what does not come from the `LAN` list, so the log also shows packets from other local networks, such as a guest network. To log what the firewall drops on the way from the internet to the local network, do the same for the rule of the forward chain:

```ros
/ip/firewall/filter
set [find comment="defconf: drop all from WAN not DSTNATed"] \
    log=yes log-prefix="forward-drop"
```

Logging every dropped packet costs CPU time and fills the log on a router that is under attack. Turn it off when you have what you need. The command for the forward rule is the same, with the comment of that rule:

```ros
/ip/firewall/filter
set [find comment="defconf: drop all not coming from LAN"] log=no
```

## Block a connection that is already open

A drop rule that you add after the rules that accept established connections stops only new connections: connections that are already open keep working until they end.

To stop open connections too, put the drop rule before the rules that accept or FastTrack established connections, and then remove the connections from the connection list. This example blocks the address 203.0.113.10 for all hosts behind the router:

```ros
/ip/firewall/filter
add chain=forward action=drop dst-address=203.0.113.10 \
    comment="Block 203.0.113.10" \
    place-before=[find comment="defconf: fasttrack"]
/ip/firewall/connection
remove [find dst-address=203.0.113.10]
```

The packets of a FastTracked connection that take the fast path bypass the filter rules. When the connection is removed from the list, its next packets go through the rules again and reach the drop rule.

Removing a connection without the drop rule does not stop it: with the default `loose-tcp-tracking=yes` setting, the router adds the connection to the list again when its next packet arrives. See [Connection tracking](/docs/firewall-and-quality-of-service/connection-tracking).

To check, look at the counters of the rule, and make sure that the connection list has no entry for the address: `/ip/firewall/connection/print where dst-address=203.0.113.10`.

```ros
/ip/firewall/filter/print stats where comment~"Block"
```

```text
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN    ACTION   BYTES  PACKETS
;;; Block 203.0.113.10
0 forward  drop    38 532       17
```

## Build an IPv4 firewall

This section builds a firewall on a router that has no filter rules. It uses the interface lists `WAN` for the interfaces towards the internet and `LAN` for the local interfaces. If the router does not have the lists, create them first. In this example `ether1` is the interface to the internet and `bridge` is the local bridge:

```ros
/interface/list
add name=WAN
add name=LAN
/interface/list/member
add list=WAN interface=ether1
add list=LAN interface=bridge
```

The filter does not translate addresses. For internet access of a network with private addresses, the router also needs a source NAT rule, see [NAT](/docs/firewall-and-quality-of-service/firewall/nat).

Follow these rules of thumb:

- Accept established and related connections first, so that the remaining rules work only with new connections. This decreases the load on the router.
- Accept what you need.
- Drop everything else. You can set `log=yes` on the drop rules to log attackers, but logging adds load to the CPU during heavy attacks.

### Protect the router

The input chain protects the router itself. In this example, any address can send ICMP packets to the router, for example a ping. Only the addresses 192.168.88.2-192.168.88.254 of the local network have access to everything else. Replace the range with the addresses of your network.

:::warning
The last rule of this block drops every connection to the router that the rules before it do not accept. Before you add the rules, make sure that the address from which you manage the router is in the `allowed_to_router` list and that its interface is in the `LAN` list, or use [Safe Mode](/docs/management-tools/console#safe-mode), so that you do not lock yourself out.
:::

```ros
/ip/firewall/address-list
add list=allowed_to_router address=192.168.88.2-192.168.88.254
/ip/firewall/filter
add chain=input action=accept \
    connection-state=established,related,untracked \
    comment="Accept established, related, untracked"
add chain=input action=drop connection-state=invalid \
    comment="Drop invalid"
add chain=input action=accept src-address-list=allowed_to_router \
    in-interface-list=LAN \
    comment="Accept from the management addresses"
add chain=input action=accept protocol=icmp comment="Accept ICMP"
add chain=input action=drop comment="Drop everything else"
```

The rule that accepts the management addresses also checks the interface. A packet from the internet that only claims to have one of these source addresses does not match it.

### Protect the devices of the local network

The forward chain protects the devices behind the router. In this example the firewall drops unwanted traffic and accepts everything else.

First create an address list with the addresses that cannot be the source or the destination of a packet on the internet:

```ros
/ip/firewall/address-list
add list=not_in_internet address=0.0.0.0/8 comment=RFC6890
add list=not_in_internet address=172.16.0.0/12 comment=RFC6890
add list=not_in_internet address=192.168.0.0/16 comment=RFC6890
add list=not_in_internet address=10.0.0.0/8 comment=RFC6890
add list=not_in_internet address=169.254.0.0/16 comment=RFC6890
add list=not_in_internet address=127.0.0.0/8 comment=RFC6890
add list=not_in_internet address=224.0.0.0/4 comment=Multicast
add list=not_in_internet address=198.18.0.0/15 comment=RFC6890
add list=not_in_internet address=192.0.0.0/24 comment=RFC6890
add list=not_in_internet address=192.0.2.0/24 comment=RFC6890
add list=not_in_internet address=198.51.100.0/24 comment=RFC6890
add list=not_in_internet address=203.0.113.0/24 comment=RFC6890
add list=not_in_internet address=100.64.0.0/10 comment=RFC6890
add list=not_in_internet address=240.0.0.0/4 comment=RFC6890
```

Then add the rules:

```ros
/ip/firewall/filter
add chain=forward action=fasttrack-connection \
    connection-state=established,related comment="FastTrack"
add chain=forward action=accept \
    connection-state=established,related,untracked \
    comment="Accept established, related, untracked"
add chain=forward action=drop connection-state=invalid \
    log=yes log-prefix=invalid comment="Drop invalid"
add chain=forward action=drop dst-address-list=not_in_internet \
    in-interface-list=LAN out-interface-list=!LAN \
    log=yes log-prefix=!public_from_LAN \
    comment="Drop tries to reach not public addresses from LAN"
add chain=forward action=drop connection-state=new \
    connection-nat-state=!dstnat in-interface-list=WAN \
    log=yes log-prefix=!NAT \
    comment="Drop incoming packets that are not NATed"
add chain=forward action=drop src-address-list=not_in_internet \
    in-interface-list=WAN log=yes log-prefix=!public \
    comment="Drop incoming from internet which is not public IP"
add chain=forward action=drop src-address=!192.168.88.0/24 \
    in-interface-list=LAN log=yes log-prefix=LAN_!LAN \
    comment="Drop packets from LAN that do not have LAN IP"
add chain=forward action=jump jump-target=icmp protocol=icmp \
    comment="Jump to ICMP filters"
```

The rules do the following, in this order:

- FastTrack and accept the packets of established and related connections, so that the remaining rules see only new connections and invalid packets.
- Drop invalid packets and log them with the prefix "invalid".
- Drop packets from the local network to addresses that do not exist on the internet, and log them with the prefix "!public_from_LAN". If the router is behind another router with private addresses, for example the modem of the provider, or has local networks on interfaces that are not in the `LAN` list, remove those networks from the list.
- Drop new connections from the internet that are not destination NATed, which means that no port forward matches them, and log them with the prefix "!NAT".
- Drop packets from the internet whose source address is not a public address, and log them with the prefix "!public". The rule before it has already dropped the new connections that no port forward matches, so this rule works on the port-forwarded connections.
- Drop packets from the local network that do not have an address of the local network, 192.168.88.0/24 in this example, and log them with the prefix "LAN_!LAN". If the router has more local networks, change the rule so that it accepts their addresses too.
- Send the remaining ICMP packets to the `icmp` chain. The chain is created by the rules of the next block.

The rules log what they drop. Remove `log=yes` from the rules whose log entries you do not need.

### Accept only the needed ICMP messages

The `icmp` chain accepts the ICMP types and codes that the network needs and drops the rest. The jump rule in the forward chain sends ICMP packets to it. The forward chain accepts established and related packets before the jump, so the chain processes the ICMP packets that start a connection, such as echo requests:

```ros
/ip/firewall/filter
add chain=icmp action=accept protocol=icmp icmp-options=0:0 \
    comment="Echo reply"
add chain=icmp action=accept protocol=icmp icmp-options=3:0 \
    comment="Net unreachable"
add chain=icmp action=accept protocol=icmp icmp-options=3:1 \
    comment="Host unreachable"
add chain=icmp action=accept protocol=icmp icmp-options=3:4 \
    comment="Fragmentation required"
add chain=icmp action=accept protocol=icmp icmp-options=8:0 \
    comment="Echo request"
add chain=icmp action=accept protocol=icmp icmp-options=11:0 \
    comment="Time exceeded"
add chain=icmp action=accept protocol=icmp icmp-options=12:0 \
    comment="Parameter problem"
add chain=icmp action=drop comment="Drop all other types"
```

## Build an IPv6 firewall

The IPv6 firewall follows the same idea as the IPv4 firewall, but IPv6 needs more protocols to work, and the devices of the local network usually have public addresses.

### Protect the router

First create an address list with the addresses of your local network: the link-local addresses, the public prefix that your provider has assigned, and a ULA prefix if you use one. Replace `2001:db8:1::/48` and `fd12:672e:6f65:8899::/64` with your prefixes. The same list is used for the devices of the local network in the next section: a device whose address is not in the list can send only ICMPv6 to the internet.

:::warning
The last rule of this block drops every connection to the router that the rules before it do not accept. Before you add the rules, make sure that the address from which you manage the router is in the `allowed` list and that its interface is in the `LAN` list, or use [Safe Mode](/docs/management-tools/console#safe-mode).
:::

Then add the input rules:

```ros
/ipv6/firewall/address-list
add list=allowed address=fe80::/10 comment="Link-local"
add list=allowed address=2001:db8:1::/48 comment="Public prefix"
add list=allowed address=fd12:672e:6f65:8899::/64 comment="ULA prefix"
/ipv6/firewall/filter
add chain=input action=accept \
    connection-state=established,related,untracked \
    comment="Accept established, related, untracked"
add chain=input action=drop connection-state=invalid \
    comment="Drop invalid"
add chain=input action=accept protocol=icmpv6 comment="Accept ICMPv6"
add chain=input action=accept protocol=udp dst-port=33434-33534 \
    comment="Accept UDP traceroute"
add chain=input action=accept protocol=udp dst-port=546 \
    src-address=fe80::/10 \
    comment="Accept DHCPv6 client prefix delegation"
add chain=input action=drop src-address=fe80::/10 \
    in-interface-list=WAN log=yes log-prefix=dropLL_from_public \
    comment="Drop link-local from the internet"
add chain=input action=accept src-address-list=allowed \
    in-interface-list=LAN \
    comment="Accept from the allowed addresses"
add chain=input action=drop comment="Drop everything else"
```

The rules do the following:

- Accept the packets of established, related and untracked connections, and drop invalid packets.
- Accept ICMPv6, which IPv6 needs for neighbor discovery.
- Accept UDP traceroute.
- Accept the answers to the DHCPv6 client of the router, which it uses for prefix delegation.
- Drop packets with a link-local source address that arrive from the internet, and log them.
- Accept packets from the addresses of the `allowed` list that arrive from the local network.
- Drop everything else.

:::note
In setups with a DHCPv6 relay, the source address of the DHCPv6 packets can be outside the link-local range. In that case, remove the `src-address` from the rule that accepts the DHCPv6 client prefix delegation, or change it to the address of the relay.
:::

### Protect the devices of the local network

This step is more important for IPv6 than for IPv4. With IPv4, the devices mostly have private addresses behind NAT and cannot be reached directly from the internet. With IPv6, the devices usually have public addresses and can be reached from the internet, so they need filter rules that protect them.

A basic protection of the local network:

- Accepts the packets of established, related and untracked connections.
- Drops invalid packets.
- Accepts ICMPv6 from the local network.
- Accepts new connections only from the local network, from the addresses of the `allowed` list.
- Drops everything else.

```ros
/ipv6/firewall/filter
add chain=forward action=accept \
    connection-state=established,related,untracked \
    comment="Accept established, related, untracked"
add chain=forward action=drop connection-state=invalid \
    log=yes log-prefix=ipv6,invalid comment="Drop invalid"
add chain=forward action=accept protocol=icmpv6 \
    in-interface-list=LAN comment="Accept ICMPv6 from the LAN"
add chain=forward action=accept src-address-list=allowed \
    in-interface-list=LAN comment="Accept new connections from the LAN"
add chain=forward action=drop comment="Drop everything else"
```

## RAW filtering

The firewall RAW table drops or bypasses packets before connection tracking, which reduces the load on the CPU. It is well suited for DoS and DDoS attack mitigation.

The RAW table has its own chains, `prerouting` and `output`, and does not have matchers that depend on connection tracking. Chains, properties and examples are described on the [RAW](/docs/firewall-and-quality-of-service/firewall/raw) page.

## Read more

- [Common Firewall Matchers and Actions](/docs/firewall-and-quality-of-service/firewall/common-firewall-matchers-and-actions) - rule counters and the order of the matchers.
- [Connection tracking](/docs/firewall-and-quality-of-service/connection-tracking) - connection states and FastTrack.
- [Building advanced firewall](/docs/firewall-and-quality-of-service/user-guides/building-advanced-firewall)
- [Connection Rate](/docs/firewall-and-quality-of-service/user-guides/connection-rate)
- [SSH brute-force protection](/docs/firewall-and-quality-of-service/user-guides/bruteforce-prevention)
- [Syn/DoS protection](/docs/firewall-and-quality-of-service/user-guides/ddos-protection)
- CLI reference: [`/ip/firewall/filter`](/docs/firewall-and-quality-of-service/firewall/filter), [`/ipv6/firewall/filter`](/docs/firewall-and-quality-of-service/firewall/filter)
