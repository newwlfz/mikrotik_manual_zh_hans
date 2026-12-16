---
title: "Torch"
description: 'Torch shows the traffic that passes one interface right now, grouped into flows by address, protocol, port and DSCP, with the rate in each direction. Find the host that uses the bandwidth, watch one protocol or port, check VLAN tags and DSCP marking, see traffic that the firewall drops, and see which CPU handles it.'
tags:
  - 'traffic-monitoring'
  - 'ipv6'
source: https://manual.mikrotik.com/docs/7.25/diagnostics-monitoring-and-troubleshooting/torch
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T04:04:47.348Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

Torch 显示当前通过某个接口的流量。它将数据包分组为流：地址、协议、端口和 DSCP 值的每种组合对应一行，并显示每个流双向的速率。使用它可了解谁在使用链路、链路上运行哪些协议，或某个连接的数据包是否到达。

Torch 在防火墙过滤接收到的数据包之前即可看到这些数据包，因此被防火墙规则丢弃的流量仍会显示在数据包到达的接口上。路由器发送的数据包在离开时计数，因此在 forward 链中被丢弃的流量不会出现在出接口上。Torch 运行期间，路由器会关闭 IP fast path 和 FastTrack；[数据包嗅探器](/docs/diagnostics-monitoring-and-troubleshooting/packet-sniffer) 运行时也如此。在繁忙的路由器上，此期间 CPU 负载会上升。要查看数据包内容或将其保存到文件，请改用数据包嗅探器。

Torch 会一直运行，直到你按 <kbd>Control</kbd>+<kbd>C</kbd> 停止。要在设定时间后停止，请添加 `duration`，例如 `duration=10s`。

观看 [关于 Torch 的视频](https://youtu.be/45E2uwI3xhc)。

## 查看通过接口的流量 {#see-what-passes-an-interface}

向 Torch 指定要监视的接口。接口名可省略 `interface=`：

```ros
/tool/torch bridge
```

```text
Columns: MAC-PROTOCOL, IP-PROTOCOL, DSCP, SRC-ADDRESS, SRC-PORT, DST-ADDRESS, DST-PORT, TX, RX, TX-PACKETS, RX-PACKETS
MAC-PROTOCOL  IP-PROTOCOL  DSCP  SRC-ADDRESS    SRC-PORT  DST-ADDRESS   DST-PORT        TX         RX         TX-PACKETS  RX-PACKETS
ip            icmp            0  192.168.88.21            192.168.88.1                  197.3kbps  197.3kbps          48          48
ip            tcp             0  192.168.88.20     58910  192.168.88.1  2000 (btserv)   1152bps    1152bps             2           2
ip            udp             0  192.168.88.20      2257  192.168.88.1  2001 (glimpse)  2.0Mbps    0bps              172           0
```

该表每秒更新一次，直至停止 Torch。在本例中，192.168.88.21 对路由器执行 Ping，192.168.88.20 运行带宽测试并从路由器接收 2 Mbps。

每行表示两个地址之间的一条流：

- `SRC-ADDRESS` 和 `SRC-PORT` - 接口远端的地址和端口，即接口接收其流量的那一侧。即使会话由路由器发起，或流量由路由器转发，也适用此定义。
- `DST-ADDRESS` 和 `DST-PORT` - 流的另一端。端口号会显示相应的服务名称，例如 `2000 (btserv)`。
- `RX` - 接口从 `SRC-ADDRESS` 接收的流量速率，单位为比特每秒。
- `TX` - 接口向 `SRC-ADDRESS` 发送的流量速率，单位为比特每秒。
- `TX-PACKETS` 和 `RX-PACKETS` - 同样的两个方向，速率单位为数据包每秒。

仅当流有对应值时才显示该列：仅当存在 TCP 或 UDP 流时才显示端口列。

## 查找占用带宽的主机 {#find-the-host-that-uses-the-bandwidth}

在 LAN 接口上，`SRC-ADDRESS` 是 LAN 主机，因此 `TX` 表示该主机下载的流量，`RX` 表示该主机上传的流量。速率最高的行显示了谁在使用该连接。例如浏览器这类有许多连接的主机会占用多行；按其地址筛选即可一并查看。监视 LAN 接口，而不是 WAN 接口：经过源 NAT 后，WAN 接口上的流显示的是路由器的公网地址，而不是主机的地址。

监控单个主机时，按其地址筛选：

```ros
/tool/torch bridge src-address=192.168.88.21/32
```

```text
Columns: MAC-PROTOCOL, IP-PROTOCOL, DSCP, SRC-ADDRESS, DST-ADDRESS, TX, RX, TX-PACKETS, RX-PACKETS
MAC-PROTOCOL  IP-PROTOCOL  DSCP  SRC-ADDRESS    DST-ADDRESS   TX         RX         TX-PACKETS  RX-PACKETS
ip            icmp            0  192.168.88.21  192.168.88.1  197.3kbps  197.3kbps          48          48
```

地址过滤条件与 Torch 显示的列相对应：`src-address` 对应 `SRC-ADDRESS`，即接口的远端，`dst-address` 对应 `DST-ADDRESS`。在 LAN 接口上，使用 `src-address` 筛选主机；将 `dst-address` 设置为 LAN 主机通常在该接口上无匹配结果。对于 IPv6，使用 `src-address6` 和 `dst-address6`。

## 监控单个协议或端口 {#watch-one-protocol-or-port}

若只显示单个 IP 协议或单个端口，使用 `ip-protocol` 和 `port`：

```ros
/tool/torch bridge ip-protocol=tcp port=443
```

`port` 匹配 `SRC-PORT` 或 `DST-PORT` 中任意一个。该参数仅接受单个端口或 `any`；使用 `port=80,443` 这类列表将导致 `expected end of command` 错误。端口过滤仅适用于带有端口的流；不带端口的流（例如 ICMP）即使设置了端口过滤仍会显示。

## 检查 VLAN 标签和 DSCP 标记 {#check-vlan-tags-and-dscp-marking}

在承载带标签 VLAN 流量的接口上，Torch 会为带标签流量添加 `VLAN-ID` 列。若要检查流量是否到达正确的 VLAN 且 DSCP 值是否正确，例如 VLAN 99 中 DSCP 46 的语音流量（Expedited Forwarding），请在父接口上监视。本示例中，VLAN 99 内的测试 Ping 已标记 DSCP 46：

```ros
/tool/torch ether1
```

```text
Columns: VLAN-ID, MAC-PROTOCOL, IP-PROTOCOL, DSCP, SRC-ADDRESS, DST-ADDRESS, TX, RX, TX-PACKETS, RX-PACKETS
VLAN-ID  MAC-PROTOCOL  IP-PROTOCOL  DSCP  SRC-ADDRESS   DST-ADDRESS   TX         RX         TX-PACKETS  RX-PACKETS
     99  ip            icmp           46  198.51.100.1  198.51.100.2  237.3kbps  235.7kbps          48          48
         ip            icmp            0  203.0.113.1   203.0.113.2   120.5kbps  120.5kbps          48          48
```

第一行带有 VLAN 99 标签，并标记了 DSCP 46；第二行不带标签。`vlan-id=99` 或 `dscp=46` 仅显示匹配的流。在 VLAN 接口本身，数据帧已不带标签，因此该处不会出现 `VLAN-ID` 列。对于不带标签的设备，例如网桥端口上的电话，请监视网桥，并按该电话的地址过滤，例如 `src-address=192.168.88.30/32`。

The DSCP value is part of a flow, so when the two directions of a conversation are marked differently, they show as two rows: one with only `RX` and one with only `TX`. Here the requests arrive with DSCP 46 and the answers leave with DSCP 0:

```ros
/tool/torch ether1
```

```text
Columns: MAC-PROTOCOL, IP-PROTOCOL, DSCP, SRC-ADDRESS, DST-ADDRESS, TX, RX, TX-PACKETS, RX-PACKETS
MAC-PROTOCOL  IP-PROTOCOL  DSCP  SRC-ADDRESS  DST-ADDRESS  TX         RX         TX-PACKETS  RX-PACKETS
ip            icmp            0  203.0.113.1  203.0.113.2  165.6kbps  0bps               50           0
ip            icmp           46  203.0.113.1  203.0.113.2  0bps       165.6kbps           0          50
```

Torch does not show the VLAN priority (PCP) of the frames; use the [packet sniffer](/docs/diagnostics-monitoring-and-troubleshooting/packet-sniffer) to check it.

## See traffic that the firewall drops

Torch counts packets before the firewall, so it shows traffic that a firewall rule drops. In this example, a rule in the input chain drops the pings from 192.168.88.21:

```ros
/tool/torch bridge src-address=192.168.88.21/32
```

```text
Columns: MAC-PROTOCOL, IP-PROTOCOL, DSCP, SRC-ADDRESS, DST-ADDRESS, TX, RX, TX-PACKETS, RX-PACKETS
MAC-PROTOCOL  IP-PROTOCOL  DSCP  SRC-ADDRESS    DST-ADDRESS   TX    RX         TX-PACKETS  RX-PACKETS
ip            icmp            0  192.168.88.21  192.168.88.1  0bps  197.3kbps           0          48
```

The requests arrive (`RX`), and the router sends nothing back (`TX` is 0). The same picture, with traffic in one direction only, also shows a connection whose replies take another path or never come, so check the counters of the rule itself to confirm that it drops the traffic: `/ip/firewall/filter/print stats` (see [Filter](/docs/firewall-and-quality-of-service/firewall/filter)).

## See which CPU handles the traffic

On routers with several CPUs, `cpu=any` adds a `CPU` column, with one row for each CPU that handled packets of a flow. Use it to see whether one heavy flow keeps a single CPU busy:

```ros
/tool/torch bridge cpu=any
```

```text
Columns: CPU, MAC-PROTOCOL, IP-PROTOCOL, DSCP, SRC-ADDRESS, DST-ADDRESS, TX, RX, TX-PACKETS, RX-PACKETS
CPU  MAC-PROTOCOL  IP-PROTOCOL  DSCP  SRC-ADDRESS    DST-ADDRESS   TX         RX         TX-PACKETS  RX-PACKETS
  0  ip            icmp            0  192.168.88.20  192.168.88.1  170.3kbps  389.3kbps          21          48
  0  ip            icmp            0  192.168.88.21  192.168.88.1  201.4kbps  201.4kbps          49          49
  1  ip            icmp            0  192.168.88.20  192.168.88.1  32.4kbps   0bps                4           0
  3  ip            icmp            0  192.168.88.20  192.168.88.1  186.5kbps  0bps               23           0
```

Here the router's pings to 192.168.88.20 leave from CPUs 0, 1 and 3, and the replies are received on CPU 0.

## Technical details

### Fast path

While Torch runs, the router turns IP fast path and FastTrack off for all traffic, not only on the watched interface. Both come back on when Torch stops.

### Traffic that Torch does not see

Torch sees the packets that reach the router's CPU on the watched interface:

- On a bridge with hardware offloading, the switch chip forwards traffic between ports without the CPU, so Torch does not see it. Unknown unicast, broadcast and some multicast traffic still reach the CPU and remain visible. See [Packet flow with hardware offloading and MAC learning](/docs/bridging-and-switching/user-guides/layer2-misconfiguration#packet-flow-with-hardware-offloading-and-mac-learning).
- With [L3 hardware offloading](/docs/bridging-and-switching/l3-hardware-offloading), routed traffic that the switch chip forwards does not reach the CPU either.
- Unicast traffic between wireless clients with client-to-client forwarding enabled is not visible to Torch.

Torch shows protocols and IP addresses, not MAC addresses. To find the MAC address of a host, see its lease in the [DHCP server](/docs/network-management/dhcp/server#leases).

For all parameters, see [`/tool/torch`](/docs/cli-reference/tool/torch) in the CLI reference.
