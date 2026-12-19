---
sidebar_key: "firewall-and-quality-of-service/firewall/filter"
sidebar_position: 3
title: "过滤器"
description: "RouterOS 的防火墙过滤器在 input、forward 和 output 链中接受或丢弃数据包。向默认防火墙添加规则，例如允许来自互联网的服务、阻止某台设备或隔离访客网络，或从一开始就构建 IPv4 和 IPv6 防火墙。"
tags:
  - 'firewall'
  - 'filtering'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/firewall/filter
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T04:45:58.131Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "过滤器"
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

### 使访客网络与本地网络隔离 {#keep-a-guest-network-away-from-the-local-network}

默认防火墙不会将路由器后的各个网络彼此隔离：访客网络中的设备可以访问主网络中的设备。在本示例中，访客网络位于接口 `bridge-guest` 上。这些规则允许访客访问互联网和路由器的 DNS 服务器，但不会将访客设备彼此隔离。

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

- 转发规则丢弃从访客网络发往除互联网以外一切目标的新连接。由于它只匹配 `connection-state=new`，本地网络中的设备仍可向访客设备发起连接。
- 接口 `bridge-guest` 不得加入 `LAN` 列表：用 `/interface/list/member/print` 检查。这样，默认规则“drop all not coming from LAN”会使访客无法访问路由器本身，ICMP 除外。两条 input 规则为 DNS 设置例外，当 `/ip/dns` 中设置了 `allow-remote-requests=yes` 时，路由器会应答 DNS 请求。
- 通往互联网的接口必须加入 `WAN` 列表，否则转发规则也会丢弃访客的互联网流量。
- 路由器的 DHCP Server 无需防火墙规则即可为访客网络工作。
- 从访客到本地网络已建立的连接会保持打开。本页中关于阻止已打开连接的章节介绍了如何移除这些连接。

要检查规则，请从访客设备尝试访问本地网络中的设备，并查看计数器：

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

### 记录规则丢弃的内容 {#log-what-a-rule-drops}

要查看某条规则丢弃了哪些数据包，请为该规则启用日志记录。此示例记录默认防火墙在 input 链中丢弃的内容：

```ros
/ip/firewall/filter
set [find comment="defconf: drop all not coming from LAN"] \
    log=yes log-prefix="input-drop"
```

日志条目的开头会带有前缀。它们显示每个数据包的接口、地址、协议和端口：

```ros
/log/print where message~"input-drop"
```

该规则会丢弃并非来自 `LAN` 列表的内容，因此日志中也会显示来自其他本地网络（例如访客网络）的数据包。要记录防火墙在从互联网到本地网络的过程中丢弃的内容，请对 forward 链的规则执行相同操作：

```ros
/ip/firewall/filter
set [find comment="defconf: drop all from WAN not DSTNATed"] \
    log=yes log-prefix="forward-drop"
```

记录每个被丢弃的数据包会消耗 CPU 时间，并在遭受攻击的路由器上填满日志。获取所需信息后，请关闭该功能。forward 规则的命令相同，只需使用该规则的注释：

```ros
/ip/firewall/filter
set [find comment="defconf: drop all not coming from LAN"] log=no
```

## 阻止已建立的连接 {#block-a-connection-that-is-already-open}

在允许已建立连接的规则之后添加的 drop 规则仅阻止新连接：已建立的连接在结束之前会继续工作。

若要同时阻止已建立的连接，请将 drop 规则放在允许或 FastTrack 已建立连接的规则之前，然后从连接列表中移除这些连接。本例为路由器后面的所有主机阻止地址 203.0.113.10：

```ros
/ip/firewall/filter
add chain=forward action=drop dst-address=203.0.113.10 \
    comment="Block 203.0.113.10" \
    place-before=[find comment="defconf: fasttrack"]
/ip/firewall/connection
remove [find dst-address=203.0.113.10]
```

FastTracked 连接的数据包走快速路径时会绕过过滤规则。将该连接从列表中移除后，其后续数据包会再次经过规则，并到达丢弃规则。

在未设置 drop 规则的情况下移除连接并不能阻止该连接：在默认的 `loose-tcp-tracking=yes` 设置下，下一个数据包到达时，路由器会再次将该连接添加到列表中。详情请参阅 [连接跟踪](/docs/firewall-and-quality-of-service/connection-tracking)。

检查时，查看该规则的计数器，并确认连接列表中没有该地址的条目：`/ip/firewall/connection/print where dst-address=203.0.113.10`。

```ros
/ip/firewall/filter/print stats where comment~"Block"
```

```text
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN    ACTION   BYTES  PACKETS
;;; Block 203.0.113.10
0 forward  drop    38 532       17
```

## 构建 IPv4 防火墙 {#build-an-ipv4-firewall}

本节在没有过滤规则的 RouterOS 路由器上构建防火墙。它使用接口列表 `WAN` 表示通往互联网的接口，`LAN` 表示本地接口。如果路由器尚未创建这些列表，请先创建。在本示例中，`ether1` 是通往互联网的接口，`bridge` 是本地网桥：

```ros
/interface/list
add name=WAN
add name=LAN
/interface/list/member
add list=WAN interface=ether1
add list=LAN interface=bridge
```

过滤器不转换地址。要让使用私有地址的网络访问互联网，路由器还需要源 NAT 规则，请参阅 [NAT](/docs/firewall-and-quality-of-service/firewall/nat)。

遵循以下经验法则：

- 首先接受已建立和相关的连接，这样其余规则只需处理新连接。这可以降低路由器的负载。
- 接受所需的内容。
- 丢弃其余所有内容。可以在丢弃规则上设置 `log=yes` 以记录攻击者，但在大量攻击期间，日志记录会增加 CPU 负载。

### 保护路由器 {#protect-the-router}

input 链用于保护路由器本身。在本示例中，任何地址都可以向路由器发送 ICMP 数据包，例如 Ping。只有本地网络中的地址 192.168.88.2-192.168.88.254 可以访问其他所有内容。请将该范围替换为你的网络地址。

:::warning
该块中的最后一条规则会丢弃此前规则未接受的所有到路由器的连接。添加规则之前，请确保用于管理路由器的地址位于 `allowed_to_router` 列表中，且其接口位于 `LAN` 列表中，或者使用 [Safe Mode](/docs/management-tools/console#safe-mode)，以免将自己锁在外面。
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

接受管理地址的规则还会检查接口。来自互联网、仅声称拥有这些源地址之一的数据包不会匹配该规则。

### 保护本地网络中的设备 {#protect-the-devices-of-the-local-network}

forward 链保护路由器后方的设备。在本示例中，防火墙丢弃不需要的流量并接受其他所有流量。

首先创建一个地址列表，其中包含不能作为互联网数据包源地址或目的地址的地址：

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

然后添加规则：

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

规则按以下顺序执行：

- 对已建立连接和相关连接的数据包执行 FastTrack 并接受，使其余规则只能看到新连接和无效数据包。
- 丢弃无效数据包，并使用前缀“invalid”记录日志。
- 丢弃从本地网络发往互联网上不存在地址的数据包，并使用前缀“!public_from_LAN”记录日志。如果路由器位于另一台使用私有地址的路由器之后（例如运营商的调制解调器），或者其本地网络位于不在 `LAN` 列表中的接口上，请从列表中移除这些网络。
- 丢弃来自互联网且未经过目的 NAT 的新连接，即没有任何端口转发与之匹配的连接，并使用前缀“!NAT”记录日志。
- 丢弃来自互联网且源地址不是公共地址的数据包，并使用前缀“!public”记录日志。其前面的规则已经丢弃了没有任何端口转发匹配的新连接，因此该规则作用于经过端口转发的连接。
- 丢弃来自本地网络但其地址不属于本地网络（本例中为 192.168.88.0/24）的数据包，并使用前缀“LAN_!LAN”记录日志。如果路由器有更多本地网络，请修改该规则，使其也接受这些网络的地址。
- 将剩余的 ICMP 数据包发送到 `icmp` 链。该链由下一组规则创建。

这些规则会记录其丢弃的内容。对于不需要日志条目的规则，请移除 `log=yes`。

### 仅接受所需的 ICMP 消息 {#accept-only-the-needed-icmp-messages}

`icmp` 链接受网络所需的 ICMP 类型和代码，并丢弃其余部分。forward 链中的跳转规则会将 ICMP 数据包发送到该链。forward 链在跳转之前接受已建立的数据包和相关数据包，因此该链处理发起连接的 ICMP 数据包，例如 echo requests：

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

## 构建 IPv6 防火墙 {#build-an-ipv6-firewall}

IPv6 防火墙遵循与 IPv4 防火墙相同的思路，但 IPv6 需要更多协议才能正常工作，而且本地网络中的设备通常拥有公网地址。

### 保护路由器 {#protect-the-router-1}

先创建地址列表，包含本地网络的地址：链路本地地址、提供商已分配的公共前缀，以及所使用的 ULA 前缀（如有）。将 `2001:db8:1::/48` 和 `fd12:672e:6f65:8899::/64` 替换为你的前缀。下一节中本地网络设备也使用同一列表：地址不在列表中的设备只能向互联网发送 ICMPv6。

:::warning
该块的最后一条规则会丢弃此前规则未接受的、发往路由器的所有连接。添加规则前，请确保用于管理路由器的地址位于 `allowed` 列表中，且其接口位于 `LAN` 列表中，或使用[安全模式](/docs/management-tools/console#safe-mode)。
:::

然后添加 input 规则：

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

这些规则的作用如下：

- 接受处于 established、related 和 untracked 状态连接的数据包，并丢弃 invalid 数据包。
- 接受 ICMPv6，IPv6 需要它进行邻居发现。
- 接受 UDP traceroute。
- 接受路由器 DHCPv6 客户端收到的应答，这些应答用于前缀委派。
- 丢弃源地址为链路本地地址且来自互联网的数据包，并记录日志。
- 接受来自本地网络、源地址属于 `allowed` 列表的数据包。
- 丢弃其他所有数据包。

:::note
在部署了 DHCPv6 中继的环境中，DHCPv6 数据包的源地址可能不在链路本地地址范围内。此时，请从接受 DHCPv6 客户端前缀委派的规则中移除 `src-address`，或将其改为中继的地址。
:::

### 保护本地网络中的设备 {#protect-the-devices-of-the-local-network-1}

此步骤对 IPv6 比对 IPv4 更重要。在 IPv4 中，设备通常位于 NAT 后面并拥有私有地址，无法从互联网直接访问。在 IPv6 中，设备通常拥有公有地址，可以从互联网访问，因此需要保护它们的过滤规则。

对本地网络的基本防护：

- 接受established、related和untracked连接的数据包。
- 丢弃无效数据包。
- 接受来自本地网络的ICMPv6。
- 仅接受来自本地网络的、源地址在`allowed`列表中的新建连接。
- 丢弃其他所有数据包。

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

防火墙RAW表在连接跟踪之前丢弃或旁路数据包，从而降低CPU负载。它非常适合缓解DoS和DDoS攻击。

RAW表有自己的链`prerouting`和`output`，并且没有依赖连接跟踪的匹配器。链、属性和示例在[RAW](/docs/firewall-and-quality-of-service/firewall/raw)页面中描述。

## 阅读更多 {#read-more}

- [常见防火墙匹配器和动作](/docs/firewall-and-quality-of-service/firewall/common-firewall-matchers-and-actions) - 规则计数器与匹配器的顺序。
- [连接跟踪](/docs/firewall-and-quality-of-service/connection-tracking) - 连接状态和 FastTrack。
- [构建高级防火墙](/docs/firewall-and-quality-of-service/user-guides/building-advanced-firewall)
- [连接速率](/docs/firewall-and-quality-of-service/user-guides/connection-rate)
- [SSH 暴力破解防护](/docs/firewall-and-quality-of-service/user-guides/bruteforce-prevention)
- [Syn/DoS 防护](/docs/firewall-and-quality-of-service/user-guides/ddos-protection)
- CLI 参考：[`/ip/firewall/filter`](/docs/firewall-and-quality-of-service/firewall/filter)、[`/ipv6/firewall/filter`](/docs/firewall-and-quality-of-service/firewall/filter)
