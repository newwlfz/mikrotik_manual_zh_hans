---
sidebar_key: "firewall-and-quality-of-service/firewall/mangle"
sidebar_position: 5
title: "Mangle"
description: 'The firewall mangle table of RouterOS marks packets, connections and routing decisions for other facilities, such as queues and policy routing, and changes fields of the IP header, such as the TCP MSS and DSCP.'
tags:
  - 'firewall-mangle'
  - 'ip-header-modification'
  - 'packet-marking'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/firewall/mangle
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T04:16:59.345Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

Mangle 表为数据包打标记，以便后续处理。RouterOS 的其他功能（如队列、NAT 和路由）会根据标记查找数据包并相应地处理。标记有三种：数据包标记、连接标记和路由标记。标记只存在于路由器内部，不会被发送到网络中。

Mangle 表还用于修改 IP 头中的某些字段，例如 DSCP 和 TTL 字段，以及 TCP 连接的 MSS。

Mangle 规则位于 IPv4 的 `/ip/firewall/mangle` 菜单和 IPv6 的 `/ipv6/firewall/mangle` 菜单中。该表有五个预定义链，无法删除：

![Packet flow chains with the mangle stages marked: mangle prerouting, mangle input, mangle forward, mangle output and mangle postrouting](/img/741de7e87a2a3707.webp)

- **prerouting** - 在数据包到达接口时、路由决策之前处理数据包。
- **input** - 在数据包交给本地进程之前，处理发往路由器本身的数据包。
- **forward** - 处理经路由器转发的数据包。
- **output** - 处理路由器自身发出的数据包。
- **postrouting** - 在数据包通过接口离开时处理数据包。

本页示例使用默认配置中的 `WAN` 和 `LAN` 接口列表。请将示例中的地址替换为你主机的地址。

默认防火墙会对已建立的连接启用 [FastTrack](/docs/firewall-and-quality-of-service/connection-tracking#fasttrack)，而经过 FastTrack 的数据包会绕过 Mangle 规则。需要查看连接的所有数据包的 Mangle 规则，只有在连接不被 FastTrack 处理时才会生效。关于标记连接的章节说明了具体做法。

## Change MSS

由于封装开销，VPN 和 PPPoE 链路承载的数据包比以太网小。对于链路来说过大的数据包必须分片，但带有“Don't Fragment”标志的数据包无法分片，会被丢弃。在路径 MTU 发现（PMTUD）不起作用的链路上，这会导致使用大数据包的 TCP 连接中断：网页无法加载，FTP 和电子邮件出现问题。

要解决此问题，请减小经过该链路的 TCP 连接的最大分段大小（MSS）。MSS 是单个 TCP 数据包中数据的最大量，比数据包大小少 40 字节：对于 MTU 为 1340 字节的链路，MSS 为 1300。MSS 在连接的 SYN 数据包中设置，因此该规则匹配 MSS 大于新值的 SYN 数据包：

```ros
/ip/firewall/mangle
add chain=forward action=change-mss new-mss=1300 protocol=tcp \
    tcp-flags=syn tcp-mss=1301-65535 out-interface-list=WAN \
    comment="Clamp MSS"
```

用链路的接口代替 `WAN` 列表，例如 `out-interface=pppoe-out`。

要检查，请通过该链路打开一个 TCP 连接，然后查看该规则的计数器：

```ros
/ip/firewall/mangle/print stats where comment~"MSS"
```

```text
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN    ACTION      BYTES  PACKETS
;;; Clamp MSS
0 forward  change-mss     60        1
```

## 标记连接和数据包 {#mark-connections-and-packets}

要处理某些连接的所有数据包，例如用队列限制单个主机的流量，请先标记连接，再标记这些连接的数据包。匹配每个数据包的地址比匹配连接标记会给路由器带来更多开销：第一条规则只查看连接的第一个数据包，第二条规则则匹配连接跟踪所保存的标记。

```ros
/ip/firewall/mangle
add chain=forward action=mark-connection \
    new-connection-mark=client_conn connection-state=new \
    src-address=10.0.0.2 in-interface-list=LAN \
    comment="Mark the connections of the client"
add chain=forward action=mark-packet new-packet-mark=client_p \
    connection-mark=client_conn passthrough=no \
    comment="Mark the packets of the client"
```

第一条规则默认使用 `passthrough=yes`，因此数据包会继续进入下一条规则。第二条规则使用 `passthrough=no`：该链中剩余的 Mangle 规则不再处理该数据包。将已标记的数据包还必须经过的规则（例如 MSS 规则）放在它之前。

第一条规则匹配新连接。添加规则时已经建立的连接仍不带标记。

在队列中使用数据包标记，例如在 [queue tree](/docs/firewall-and-quality-of-service/queues/queue-tree) 中。使用 `parent=global` 的队列会同时限制两个方向的流量：

```ros
/queue/tree
add name=client parent=global packet-mark=client_p max-limit=5M
```

经过 FastTrack 的数据包会绕过 Mangle 规则和队列，但附加到接口的 queue tree 除外。使已标记的连接避开 FastTrack：此更改会使默认的 FastTrack 规则仅匹配不带连接标记的连接。

```ros
/ip/firewall/filter
set [find comment="defconf: fasttrack"] connection-mark=no-mark
```

用 `/ip/firewall/filter/print where action=fasttrack-connection` 检查结果：如果 FastTrack 规则使用的是其他注释，该命令不会做任何更改。

要检查标记，请从主机发送流量并查看 Mangle 规则的计数器。连接列表通过 `/ip/firewall/connection/print where connection-mark=client_conn` 显示已标记的连接。

```ros
/ip/firewall/mangle/print stats where comment~"client"
```

```text
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN    ACTION               BYTES  PACKETS
;;; Mark the connections of the client
1 forward  mark-connection         60        1
;;; Mark the packets of the client
2 forward  mark-packet      1 270 796    1 006
```

## 让部分流量经由其他提供商路由 {#route-some-traffic-through-another-provider}

路由标记使路由器在另一个路由表中查找数据包的路由。在此示例中，路由器有第二个提供商，其网关为 172.16.17.2，位于接口 `ether5` 上，而服务器 10.0.0.3 在向互联网发起连接时必须使用该提供商。

将第二个提供商的接口添加到 `WAN` 列表中，以便 masquerade 规则和默认配置的防火墙规则覆盖该接口：

```ros
/interface/list/member
add list=WAN interface=ether5
```

然后添加路由表、其默认路由和 Mangle 规则：

```ros
/routing/table
add name=to-isp2 fib
/ip/route
add dst-address=0.0.0.0/0 gateway=172.16.17.2 routing-table=to-isp2
/ip/firewall/mangle
add chain=prerouting action=mark-connection \
    new-connection-mark=isp2_conn connection-state=new \
    src-address=10.0.0.3 dst-address-type=!local \
    in-interface-list=LAN comment="Server through the second provider"
add chain=prerouting action=mark-routing new-routing-mark=to-isp2 \
    connection-mark=isp2_conn in-interface-list=LAN passthrough=no \
    comment="Server through the second provider"
```

- 第一条规则标记服务器发起的连接。`dst-address-type=!local` 排除发往路由器自身的连接。从互联网发起到服务器的连接（例如通过端口转发）不会被标记，并使用主路由表。
- 第二条规则为来自本地网络的、已标记连接的数据包设置路由标记。该标记在 `prerouting` 链中设置，位于路由决策之前。
- FastTrack 仅适用于主路由表。上一节中带有 `connection-mark=no-mark` 的 FastTrack 规则会使已标记的连接不进入 FastTrack。

当第二个提供商的接口处于 down 状态时，`to-isp2` 表的路由处于非活动状态，服务器会重新使用主路由表。

To check, open connections from the server and look at the counters:

```ros
/ip/firewall/mangle/print stats where comment~"second provider"
```

```text
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN       ACTION               BYTES  PACKETS
;;; Server through the second provider
0 prerouting  mark-connection        116        2
;;; Server through the second provider
1 prerouting  mark-routing     1 235 553      479
```

## Set the DSCP value

To set the DSCP field of packets, for example so that the devices after the router give priority to voice traffic, use `action=change-dscp`. This example sets DSCP 46 on the UDP packets that the PBX 10.0.0.3 sends to the internet. The rule changes only the packets that are not FastTracked.

```ros
/ip/firewall/mangle
add chain=postrouting action=change-dscp new-dscp=46 protocol=udp \
    src-address=10.0.0.3 out-interface-list=WAN passthrough=no \
    comment="Voice from the PBX"
```

```ros
/ip/firewall/mangle/print stats where comment~"Voice"
```

```text
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN        ACTION       BYTES  PACKETS
;;; Voice from the PBX
1 postrouting  change-dscp    255        5
```

All actions and properties are described in the CLI reference of [`/ip/firewall/mangle`](/docs/firewall-and-quality-of-service/firewall/mangle) and [`/ipv6/firewall/mangle`](/docs/firewall-and-quality-of-service/firewall/mangle).
