---
sidebar_key: "user-guides/routing-and-networking-protocols/multicast/igmp-proxy"
sidebar_position: 2
title: "IGMP Proxy"
description: "使用 RouterOS IGMP Proxy 将组播从一个上游接口转发到 LAN：配置上游接口和下游接口，接收来自其他子网源的组播流，读取组播转发缓存，并了解其使用的 IGMP 版本。"
tags:
  - 'igmp'
  - 'multicast'
  - 'routing'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/multicast/igmp-proxy
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T11:12:45.709Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

Internet Group Management Protocol（IGMP）Proxy 将 IPv4 多播从一个上游接口转发到下游接口，无需多播路由协议。在以下方面，它遵循 [RFC 4605](https://www.rfc-editor.org/rfc/rfc4605) 基于 IGMP 的转发模型：

- 在下游接口上，路由器充当 IGMP 查询器：它发送 IGMPv2 查询，并通过成员关系报告获知接收者加入了哪些组。
- 在上游接口上，路由器充当主机：它为接收者已加入的组发送成员关系报告，以便上游路由器或交换机将这些组发送给它。
- 到达上游接口的多播数据会转发到有该组接收者的下游接口。

典型应用是 IPTV：服务提供商将电视频道（多播组）发送到路由器的 WAN 接口，LAN 上的机顶盒加入其要观看的频道。当服务提供商在 VLAN 中发送 IPTV 时，上游接口是 VLAN 接口。要将 LAN 上的流限制到有接收者的网桥端口，还需在网桥上启用 [IGMP snooping](/docs/bridging-and-switching/user-guides/bridge-igmp-mld-snooping)。

与 [PIM-SM](/docs/user-guides/routing-and-networking-protocols/multicast/pim-sm) 相比，IGMP Proxy 的配置更简单：无需多播路由协议，也无需汇聚点。它不适用于复杂的多播路由：它只有一个上游接口，且不会检测或避免路由环路，因此拓扑必须为树形。IGMP Proxy 仅处理 IPv4。对于 IPv6 多播，请使用 PIM-SM。

IGMP Proxy 是 RouterOS 主软件包的一部分。

## 将 IPTV 从 WAN 转发到 LAN {#forward-iptv-from-the-wan-to-the-lan}

本示例使用默认配置：WAN 接口 `ether1` 从运营商获取地址，LAN 网桥 `bridge` 的地址为 192.168.88.1/24，并包含连接机顶盒的 LAN 端口。将 `ether1` 添加为上游接口，将 `bridge` 添加为下游接口。两个接口都需要 IP 地址：路由器将其用作 IGMP 消息的源地址。

```ros
/routing/igmp-proxy/interface
add interface=ether1 upstream=yes
add interface=bridge
```

默认配置防火墙会丢弃上游路由器的 IGMP 查询（输入规则 `defconf: drop all not coming from LAN`）以及来自 WAN 的多播流（转发规则 `defconf: drop all from WAN not DSTNATed`）。在这些规则之前，接受到达 `ether1` 的 IGMP 和多播流量：

```ros
/ip/firewall/filter
add chain=input action=accept protocol=igmp in-interface=ether1 \
    comment="IGMP from upstream" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
add chain=forward action=accept dst-address=224.0.0.0/4 \
    in-interface=ether1 comment="multicast from upstream" \
    place-before=[find comment="defconf: drop all from WAN not DSTNATed"]
```

接收端的 IGMP 报告无需规则：它们到达 `bridge`，该接口位于 `LAN` 接口列表中。

下游接口显示其使用的查询器设置：

```ros
[admin@MikroTik] > /routing/igmp-proxy/interface/print
Columns: INTERFACE, UPSTREAM, THRESHOLD, ROBUSTNESS, QUERY-INTERVAL,
         QUERY-RESPONSE-INTERVAL, LAST-MEMBER-QUERY-INTERVAL
# INTERFACE  UPSTREAM  THRESHOLD  ROBUSTNESS  QUERY-INTERVAL  QUE  LA
0 ether1     yes               1
1 bridge     no                1           2  2m5s            10s  1s
```

机顶盒自行加入频道。若没有机顶盒，可使用 LAN 中的 RouterOS 设备作为接收端进行测试：通过[组管理协议](/docs/user-guides/routing-and-networking-protocols/multicast/group-management-protocol)加入组，并添加一条 Mangle 规则，用于统计到达该组的数据包：

```ros
/ip/address
add address=192.168.88.10/24 interface=ether2
/routing/gmp
add groups=239.1.1.1 interfaces=ether2
/ip/firewall/mangle
add chain=prerouting action=passthrough \
    dst-address=239.1.1.1 protocol=icmp
```

本示例中的发送端是上游网络中的 192.168.10.1。在实验环境中，RouterOS `ping` 发往组播组的数据包使用生存时间（TTL）为 1，IGMP Proxy 不会转发这些数据包。在作为测试发送端的 RouterOS 设备上，使用 Mangle 规则将 TTL 设置为 16，然后 ping 该组：

```ros
/ip/firewall/mangle
add chain=output dst-address=239.1.1.1 action=change-ttl new-ttl=set:16
/ping 239.1.1.1 interface=ether2 count=3
```

当接收者加入组且发送方开始发送流时，组播转发缓存（MFC）中会有一个针对源和组的条目。`active-downstream-interfaces` 列出有接收者的接口，`bytes` 和 `packets` 统计从源接收的数据：

```ros
[admin@MikroTik] > /routing/igmp-proxy/mfc/print detail
Flags: A - ACTIVE; D - DYNAMIC
0  AD group=239.1.1.1 source=192.168.10.1 upstream-interface=ether1
      downstream-interfaces=bridge active-downstream-interfaces=bridge
      bytes=168 packets=3 wrong-packets=0
```

接口计数器显示在上游接口接收并在下游接口发送的组播数据，且 `state.querier=yes` 表明路由器是下游接口上的查询器：

```ros
[admin@MikroTik] > /routing/igmp-proxy/interface/print detail
0  interface=ether1 upstream=yes threshold=1 alternative-subnets=""
   .source-ip-address=192.168.10.2 .rx-bytes=168 .rx-packets=3 .tx-bytes=0
   .tx-packets=0

1  interface=bridge upstream=no threshold=1 alternative-subnets="" robustness=2
   query-interval=2m5s query-response-interval=10s
   last-member-query-interval=1s state.querier=yes
   .source-ip-address=192.168.88.1 .rx-bytes=0 .rx-packets=0 .tx-bytes=168
   .tx-packets=3 .robustness=2 .query-interval=2m5s
```

发送方发送三个数据包后，接收方的计数器会显示这些数据包：

```ros
[admin@MikroTik] > /ip/firewall/mangle/print stats
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN       ACTION       BYTES  PACKETS
0 prerouting  passthrough    168        3
```

## 接受来自其他子网源的流 {#accept-streams-from-sources-in-other-subnets}

默认情况下，IGMP Proxy 仅转发来自上游接口子网内源的数据。当发送方位于其他子网（例如位于多台路由器之后的运营商 IPTV 服务器）时，MFC 条目没有上游接口和下游接口，数据不会被转发。该条目的 `source` 是发送方的地址，此处为 192.168.50.1：

```ros
[admin@MikroTik] > /routing/igmp-proxy/mfc/print detail
Flags: A - ACTIVE; D - DYNAMIC
0  AD group=239.1.1.1 source=192.168.10.1 upstream-interface=ether1
      downstream-interfaces=bridge active-downstream-interfaces=bridge
      bytes=168 packets=3 wrong-packets=0

1  AD group=239.1.1.1 source=192.168.50.1 upstream-interface=*FFFFFFFF
      downstream-interfaces="" active-downstream-interfaces="" bytes=0
      packets=0 wrong-packets=0
```

在上游接口的 `alternative-subnets` 中添加发送方子网：

```ros
/routing/igmp-proxy/interface
set [find upstream=yes] alternative-subnets=192.168.50.0/24
```

此时，该源对应的条目将包含上游接口和活动下游接口：

```ros
[admin@MikroTik] > /routing/igmp-proxy/mfc/print detail
Flags: A - ACTIVE; D - DYNAMIC
0  AD group=239.1.1.1 source=192.168.50.1 upstream-interface=ether1
      downstream-interfaces=bridge active-downstream-interfaces=bridge
      bytes=168 packets=3 wrong-packets=0
```

还可以在 [`/routing/igmp-proxy/mfc`](/docs/cli-reference/routing/igmp-proxy/mfc) 中为源和组添加静态转发条目。

## 当防火墙丢弃 IGMP 或流时 {#when-the-firewall-drops-igmp-or-the-streams}

如果没有这两条接受规则，路由器不会应答上游路由器的 IGMP 查询，流也无法到达接收端。MFC 条目仍会计数来自源的数据包，但接收端什么都收不到，并且默认丢弃规则的计数器会增长：

**Router**

```ros
[admin@MikroTik] > /routing/igmp-proxy/mfc/print detail
Flags: A - ACTIVE; D - DYNAMIC
0  AD group=239.1.1.1 source=192.168.50.1 upstream-interface=ether1
      downstream-interfaces=bridge active-downstream-interfaces=bridge
      bytes=168 packets=3 wrong-packets=0

1  AD group=239.1.1.1 source=192.168.10.1 upstream-interface=ether1
      downstream-interfaces=bridge active-downstream-interfaces=bridge
      bytes=168 packets=3 wrong-packets=0
[admin@MikroTik] > /ip/firewall/filter/print stats where comment~"defconf: drop all"
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN    ACTION  BYTES  PACKETS
;;; defconf: drop all not coming from LAN
0 input    drop    2 298       15
;;; defconf: drop all from WAN not DSTNATed
1 forward  drop      168        3
```

**Receiver**

```ros
[admin@MikroTik] > /ip/firewall/mangle/print stats
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN       ACTION       BYTES  PACKETS
0 prerouting  passthrough      0        0
```

启用接受规则后，其计数器会显示已接受的 IGMP 查询和流，接收端也能收到数据包：

**Router**

```ros
[admin@MikroTik] > /ip/firewall/filter/print stats where comment~"upstream"
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN    ACTION  BYTES  PACKETS
;;; IGMP from upstream
2 input    accept     88        3
;;; multicast from upstream
3 forward  accept    168        3
```

**Receiver**

```ros
[admin@MikroTik] > /ip/firewall/mangle/print stats
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN       ACTION       BYTES  PACKETS
0 prerouting  passthrough    168        3
```

## IGMP Proxy 的行为 {#how-the-igmp-proxy-behaves}

- 上游查询器：上游接口会应答由地址位于该接口子网之外的查询器发出的 IGMP 查询。此情况无需 `alternative-subnets`。
- 仅一个上游接口：第二个带 `upstream=yes` 的接口会被拒绝，并返回 `failure: only one upstream interface allowed`。
- 上游接口上的 IGMP 版本：路由器发送 IGMPv3 成员报告。收到 IGMPv1 或 IGMPv2 查询时，回退到相应版本。如果在旧版本查询器存在超时时间内未收到 IGMPv1 或 IGMPv2 查询，则恢复为 IGMPv3。
- 下游接口上的 IGMP 版本：路由器发送 IGMPv2 查询。支持 IGMPv3 的接收方以 IGMPv2 报告应答。IGMPv2 报告不包含源地址，因此位于 IGMP Proxy 之后的接收方无法请求来自特定源的组播组。
- 查询计时器：下游接口使用 [`/routing/igmp-proxy`](/docs/user-guides/routing-and-networking-protocols/multicast/igmp-proxy) 的 `robustness`、`query-interval`、`query-response-interval` 和 `last-member-query-interval` 值，除非接口设置了自己的值。
- 当最后一个接收方离开组播组，或某个下游接口被禁用时，路由器会在上游接口上发送针对该组的离开报告。
- 日志：IGMP Proxy 在 `igmp-proxy` 主题下记录日志。调试消息会显示其接收和发送的每个报告和查询，以及 MFC 的每次变更。

有关所有属性，请参阅 CLI 参考中的 [`/routing/igmp-proxy`](/docs/user-guides/routing-and-networking-protocols/multicast/igmp-proxy)、[`/routing/igmp-proxy/interface`](/docs/cli-reference/routing/igmp-proxy/interface) 和 [`/routing/igmp-proxy/mfc`](/docs/cli-reference/routing/igmp-proxy/mfc)。
