---
sidebar_key: "user-guides/routing-and-networking-protocols/multicast/pim-sm"
sidebar_position: 3
title: "PIM-SM"
description: "在 RouterOS 中使用 PIM-SM 路由 IP 组播：同一台路由器上两个网络之间的组播路由、多台路由器使用静态汇聚点（RP）、通过引导路由器（BSR）进行 RP 选举、IGMP 和 MLD 查询器，以及邻居和组播组检查。"
tags:
  - 'pim-sm'
  - 'igmp'
  - 'ospf'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/multicast/pim-sm
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T11:12:45.709Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

IP 组播将相同的数据传送给多个接收方。发送方向组播组地址传输数据，接收方告知网络自己希望接收发送到该组的数据。网络将数据从发送方传送至接收方。

当组的发送方和接收方位于同一网段时，无需路由器，并且启用 [IGMP snooping](/docs/bridging-and-switching/user-guides/bridge-igmp-mld-snooping) 的交换机会将流量限制在连接有接收方的端口。当它们位于不同网段时，组播路由协议会在它们之间建立路径。

Protocol Independent Multicast - Sparse Mode（PIM-SM，[RFC 7761](https://www.rfc-editor.org/rfc/rfc7761)）是 RouterOS 的组播路由协议。协议无关是指 PIM 不依赖于特定的单播路由协议：它使用路由表中的路由，无论这些路由由哪个协议创建。稀疏模式是指仅将数据传送至有接收方请求接收该数据的网段。为了查找其直连网络上的接收方，路由器对 IPv4 使用 Internet Group Management Protocol（IGMP），对 IPv6 使用 Multicast Listener Discovery（MLD）。

![Multicast sender, two PIM routers, an IGMP snooping switch and a client. PIM runs between the routers, IGMP between the second router, the switch and the client, and the multicast traffic flows from the sender to the client.](/img/6708aabff35dbf61.webp)

PIM-SM 是 RouterOS 主软件包的一部分。它在 SMIPS 设备（hAP lite、hAP lite TC 和 hAP mini）上不可用。

该配置包含以下部分，各部分位于各自的菜单中：

- 实例（[`/routing/pimsm/instance`](/docs/cli-reference/routing/pimsm/instance)）：每个地址族一个，
  `afi=ip`（默认）或 `afi=ipv6`。
- PIM 接口（[`/routing/pimsm/interface-template`](/docs/cli-reference/routing/pimsm/interface-template)）：
  与其他路由器交换 PIM 消息并转发组播的接口。
- IGMP 和 MLD 查询器
  （[`/routing/pimsm/igmp-interface-template`](/docs/cli-reference/routing/pimsm/igmp-interface-template)）：
  连接接收方的接口。路由器在此发送 IGMP（或 MLD）查询，并从报告中获知组播组。
- 汇聚点（RP）：某个组的共享树的根。在
  [`/routing/pimsm/static-rp`](/docs/cli-reference/routing/pimsm/static-rp) 中手动设置，或由引导路由器（BSR）
  分发（[`/routing/pimsm/bsr`](/docs/cli-reference/routing/pimsm/bsr)）。

## 在单台路由器上为两个网络之间路由组播 {#route-multicast-between-two-networks-on-one-router}

拥有两个网络的路由器通过其直连路由在两者之间转发单播流量。在配置组播路由之前，组播不会被转发。本示例中，发送方位于 `ether2`，客户端位于 `ether3`。

```mermaid
graph LR
    S["<b>Sender</b><br/>ether2 192.168.10.10/24"]
    R["<b>Router</b>"]
    C["<b>Client</b><br/>ether2 192.168.20.10/24"]
    S ---|"ether2<br/>192.168.10.1/24"| R
    R ---|"ether3<br/>192.168.20.1/24"| C
```

添加 IP 地址，使用默认设置创建 PIM 实例，在朝向发送方的接口上启用 PIM，并在朝向客户端的接口上运行 IGMP 查询器，以便路由器学习客户端加入的组：

```ros
/ip/address
add address=192.168.10.1/24 interface=ether2
add address=192.168.20.1/24 interface=ether3
/routing/pimsm/instance
add name=pimsm-instance-1
/routing/pimsm/interface-template
add instance=pimsm-instance-1 interfaces=ether2
/routing/pimsm/igmp-interface-template
add instance=pimsm-instance-1 interfaces=ether3
```

要测试配置，请使用 RouterOS 设备作为发送方和客户端。在客户端上，使用 [Group Management Protocol](/docs/user-guides/routing-and-networking-protocols/multicast/group-management-protocol) 加入组 239.1.1.1，并添加一条 mangle 规则，用于统计到达该组的数据包：

```ros
/ip/address
add address=192.168.20.10/24 interface=ether2
/routing/gmp
add groups=239.1.1.1 interfaces=ether2
/ip/firewall/mangle
add chain=prerouting action=passthrough \
    dst-address=239.1.1.1 protocol=icmp
```

在发送方上，添加地址和一条 mangle 规则，将发往该组的数据包的生存时间（TTL）设置为指定值，然后向该组发送 ICMP echo 请求。在实验室中，RouterOS `ping` 到组播组时发送的数据包 TTL 为 1，路由器不会转发此类数据包。该 mangle 规则将 TTL 设置为 16：

```ros
/ip/address
add address=192.168.10.10/24 interface=ether2
/ip/firewall/mangle
add chain=output dst-address=239.1.1.1 action=change-ttl new-ttl=set:16
/ping 239.1.1.1 interface=ether2 count=5
```

也可以使用发送方上的[流量生成器](/docs/diagnostics-monitoring-and-troubleshooting/traffic-generator)发送连续流。流量生成器仅在[Device-mode](/docs/system-information-and-utilities/device-mode)中启用 `traffic-gen` 时才能工作：

```ros
/tool/traffic-generator/packet-template
add interface=ether2 ip-dst=239.1.1.1 \
    mac-dst=01:00:5E:01:01:01/FF:FF:FF:FF:FF:FF name=multicast
/tool/traffic-generator/quick tx-template=multicast mbps=10
```

在客户端，Mangle 规则的计数器显示已收到这五个数据包。也可以使用
[Torch](/docs/diagnostics-monitoring-and-troubleshooting/torch) 或
[Packet Sniffer](/docs/diagnostics-monitoring-and-troubleshooting/packet-sniffer)：

```ros
[admin@MikroTik] > /ip/firewall/mangle/print stats
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN       ACTION       BYTES  PACKETS
0 prerouting  passthrough    280        5
```

在路由器上，PIM 接口显示每个接口上运行的内容：`P` 表示 PIM，`G` 表示 IGMP querier：

```ros
[admin@MikroTik] > /routing/pimsm/interface/print
Flags: D - DYNAMIC; P - PIM-ENABLED; G - GMP-ENABLED; R - DESIGNATED-ROUTER
       J - JOIN-TRACKING
0  DP RJ instance=pimsm-instance-1 interface=ether2 address=192.168.10.1
         pim.priority=1 .propagation-delay=500ms .override-interval=2s500ms

1  D G   instance=pimsm-instance-1 interface=ether3 address=192.168.20.1
         gmp.robustness=2 .query-interval=2m5s .query-response-interval=10s
         .last-member-query-interval=1s .querier=yes gmp.state.robustness=2
         .query-interval=2m5s
```

客户端加入的组位于 (\*,G) 列表中，向这些组发送数据的源位于 (S,G) 列表中：

```ros
[admin@MikroTik] > /routing/pimsm/uib-g/print
Columns: INSTANCE, GROUP
# INSTANCE          GROUP
0 pimsm-instance-1  239.1.1.1
[admin@MikroTik] > /routing/pimsm/uib-sg/print
Flags: K - KEEPALIVE; S - SPT-BIT
Columns: INSTANCE, GROUP, SOURCE
#    INSTANCE          GROUP      SOURCE
0 KS pimsm-instance-1  239.1.1.1  192.168.10.10
```

## 使用静态 RP 跨多台路由器路由组播 {#route-multicast-across-several-routers-with-a-static-rp}

PIM-SM 为每个组构建一棵共享树，其根位于汇聚点（RP）。接收方朝 RP 方向加入该树，而发送方之后的第一个路由器会向 RP 注册源。所有路由器必须将同一个组映射到同一个 RP。使用静态 RP 时，需要在每台路由器上手动设置 RP 地址。下一节介绍引导路由器（bootstrap router）如何取而代之完成该地址的分发。

在此示例中，R1 为 RP，发送方位于 R2 之后，客户端位于 R3 之后。OSPF 提供单播路由，其中包括到 R1 的 loopback 地址（即 RP 地址）的路由。

```mermaid
graph TB
    R1["<b>R1 (RP)</b><br/>lo 10.0.0.1"]
    R2["<b>R2</b><br/>lo 10.0.0.2"]
    R3["<b>R3</b><br/>lo 10.0.0.3"]
    S["<b>Sender</b><br/>192.168.20.10/24"]
    C["<b>Client</b><br/>192.168.30.10/24"]
    R1 ---|"ether2 - ether2<br/>10.0.1.0/24"| R2
    R1 ---|"ether3 - ether2<br/>10.0.2.0/24"| R3
    R2 ---|"ether3<br/>192.168.20.1/24"| S
    R3 ---|"ether3<br/>192.168.30.1/24"| C
```

配置 IP 地址和 OSPF（参见 [OSPF](/docs/user-guides/routing-and-networking-protocols/unicast/ospf)）。发送方和客户端的网络为 passive OSPF 接口：OSPF 通告这些网络，但不会在其中查找邻居。

**R1 (RP)**

```ros
/ip/address
add address=10.0.0.1/32 interface=lo
add address=10.0.1.1/24 interface=ether2
add address=10.0.2.1/24 interface=ether3
/routing/ospf/instance
add name=ospf-instance-1 router-id=10.0.0.1
/routing/ospf/area
add instance=ospf-instance-1 name=ospf-area-1
/routing/ospf/interface-template
add area=ospf-area-1 interfaces=lo,ether2,ether3
```

**R2**

```ros
/ip/address
add address=10.0.0.2/32 interface=lo
add address=10.0.1.2/24 interface=ether2
add address=192.168.20.1/24 interface=ether3
/routing/ospf/instance
add name=ospf-instance-1 router-id=10.0.0.2
/routing/ospf/area
add instance=ospf-instance-1 name=ospf-area-1
/routing/ospf/interface-template
add area=ospf-area-1 interfaces=lo,ether2
add area=ospf-area-1 interfaces=ether3 passive
```

**R3**

```ros
/ip/address
add address=10.0.0.3/32 interface=lo
add address=10.0.2.3/24 interface=ether2
add address=192.168.30.1/24 interface=ether3
/routing/ospf/instance
add name=ospf-instance-1 router-id=10.0.0.3
/routing/ospf/area
add instance=ospf-instance-1 name=ospf-area-1
/routing/ospf/interface-template
add area=ospf-area-1 interfaces=lo,ether2
add area=ospf-area-1 interfaces=ether3 passive
```

创建 PIM 实例，并在所有接口（包括 loopback）上启用 PIM。在 R2 和 R3 上，针对发送方和客户端所在的网络运行 IGMP querier。

**R1 (RP)**

```ros
/routing/pimsm/instance
add name=pimsm-instance-1
/routing/pimsm/interface-template
add instance=pimsm-instance-1 interfaces=lo,ether2,ether3
```

**R2 and R3**

```ros
/routing/pimsm/instance
add name=pimsm-instance-1
/routing/pimsm/interface-template
add instance=pimsm-instance-1 interfaces=lo,ether2,ether3
/routing/pimsm/igmp-interface-template
add instance=pimsm-instance-1 interfaces=ether3
```

检查 PIM 邻居。R1 有两个邻居，R2 和 R3 各有一个。在每条链路上，IP 地址较高的路由器是指定路由器（`R`），因为所有路由器的优先级相同：

**R1**

```ros
[admin@MikroTik] > /routing/pimsm/neighbor/print
Flags: R - DESIGNATED-ROUTER; J - JOIN-TRACKING
Columns: INSTANCE, ADDRESS, PRIORITY
#    INSTANCE          ADDRESS          PRIORITY
0 RJ pimsm-instance-1  10.0.1.2%ether2         1
1 RJ pimsm-instance-1  10.0.2.3%ether3         1
```

**R2**

```ros
[admin@MikroTik] > /routing/pimsm/neighbor/print
Flags: J - JOIN-TRACKING
Columns: INSTANCE, ADDRESS, PRIORITY
#   INSTANCE          ADDRESS          PRIORITY
0 J pimsm-instance-1  10.0.1.1%ether2         1
```

**R3**

```ros
[admin@MikroTik] > /routing/pimsm/neighbor/print
Flags: J - JOIN-TRACKING
Columns: INSTANCE, ADDRESS, PRIORITY
#   INSTANCE          ADDRESS          PRIORITY
0 J pimsm-instance-1  10.0.2.1%ether2         1
```

在三台路由器上，将 R1 的环回地址设置为 RP。未指定 `group` 时，RP 服务于所有组播组。
每台路由器都需要一条通往 RP 地址的路由。

**R1, R2 and R3**

```ros
/routing/pimsm/static-rp
add address=10.0.0.1 instance=pimsm-instance-1
```

按上一个示例配置发送方和客户端，地址分别为 192.168.20.10/24 和 192.168.30.10/24，并配置 Mangle 规则。当客户端加入 239.1.1.1 时，R3 显示该组、RP 以及指向它的反向路径转发（RPF）邻居：

**R3**

```ros
[admin@MikroTik] > /routing/pimsm/uib-g/print detail
0  instance=pimsm-instance-1 group=239.1.1.1 rp=10.0.0.1 rpf=10.0.2.1%ether2
```

在 R1 上，`R` 标志标识该路由器担任 RP 的组：

**R1**

```ros
[admin@MikroTik] > /routing/pimsm/uib-g/print
Flags: R - RP-LOCAL
Columns: INSTANCE, GROUP
#   INSTANCE          GROUP
0 R pimsm-instance-1  239.1.1.1
```

当发送方启动时，发送方网络中的指定路由器 R2 会创建 (S,G) 条目并向 RP 注册源：它通过 PIM Register 消息将首批数据包发送到 10.0.0.1。当数据沿 (S,G) 树到达 RP 后，RP 停止注册，R2 显示 `register=prune`。R1（RP）和 R3 拥有 (S,G) 条目，其反向路径指向源，客户端则对数据包进行计数：

**R2**

```ros
[admin@MikroTik] > /routing/pimsm/uib-sg/print detail
Flags: K - KEEPALIVE; S - SPT-BIT
0  KS instance=pimsm-instance-1 group=239.1.1.1 source=192.168.20.10
      register=prune
```

**R1**

```ros
[admin@MikroTik] > /routing/pimsm/uib-sg/print detail
Flags: K - KEEPALIVE; S - SPT-BIT
0  KS instance=pimsm-instance-1 group=239.1.1.1 source=192.168.20.10
      rpf=10.0.1.2%ether2
```

**R3**

```ros
[admin@MikroTik] > /routing/pimsm/uib-sg/print detail
0  instance=pimsm-instance-1 group=239.1.1.1 source=192.168.20.10
   rpf=10.0.2.1%ether2
```

**Client**

```ros
[admin@MikroTik] > /ip/firewall/mangle/print stats where chain=prerouting
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN       ACTION       BYTES  PACKETS
0 prerouting  passthrough    280        5
```

## 使用引导路由器选举 RP {#elect-the-rp-with-a-bootstrap-router}

通过引导路由器（BSR）机制，路由器从网络获知 RP，而无需使用静态设置。候选 BSR 会选举出一个 BSR。候选 RP 向该 BSR 宣告自身，随后 BSR 将 RP 集合发送给所有 PIM 路由器。

在前面的示例中，将静态 RP 替换为 R1，并让 R1 同时作为候选 BSR 和候选 RP。地址包含接口，此处为 loopback：

**R1**

```ros
/routing/pimsm/static-rp
remove [find address=10.0.0.1]
/routing/pimsm/bsr/candidate
add address=10.0.0.1%lo instance=pimsm-instance-1
/routing/pimsm/bsr/rp-candidate
add address=10.0.0.1%lo instance=pimsm-instance-1
```

**R2 and R3**

```ros
/routing/pimsm/static-rp
remove [find address=10.0.0.1]
```

R1 成为当选的 BSR，其他路由器接受它：

**R1**

```ros
[admin@MikroTik] > /routing/pimsm/bsr/print
Flags: D - DYNAMIC
0  D instance=pimsm-instance-1 scope4=224.0.0.0/4 address=10.0.0.1 priority=64
     hash-mask-length=30 state=elected
```

**R3**

```ros
[admin@MikroTik] > /routing/pimsm/bsr/print
Flags: D - DYNAMIC
0  D instance=pimsm-instance-1 scope4=224.0.0.0/4 address=10.0.0.1 priority=64
     hash-mask-length=30 state=accept-preferred
```

R3 上设置的 RP 保存着所有组播组的候选 RP，该组将使用它：

**R3**

```ros
[admin@MikroTik] > /routing/pimsm/bsr/rp-set/print
0  instance=pimsm-instance-1 group=224.0.0.0/4 rp.address=10.0.0.1
   .priority=192 .timeout=2m6s
[admin@MikroTik] > /routing/pimsm/uib-g/print detail
0  instance=pimsm-instance-1 group=239.1.1.1 rp=10.0.0.1 rpf=10.0.2.1%ether2
```

重置计数器后，来自发送方的接下来五个数据包通过 BSR 分发的 RP 到达客户端：

**Client**

```ros
[admin@MikroTik] > /ip/firewall/mangle/print stats where chain=prerouting
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN       ACTION       BYTES  PACKETS
0 prerouting  passthrough    280        5
```

存在多个候选时：

- Candidate BSR：`priority` 最高的候选成为 BSR。默认优先级为 64。
- Candidate RP：对于同一组范围，使用 `priority` 值最低的候选。默认优先级为 192。

## 技术细节 {#technical-details}

### 指定路由器 {#designated-router}

在每个网络上，PIM 路由器都会选举一台指定路由器（DR）。DR 将其网络中的发送者注册到 RP，并为其网络中的接收者加入相应组。`/routing/pimsm/interface-template` 中 `priority` 最高的路由器胜出（默认值为 1）。优先级相同时，IP 地址最高的路由器胜出。`/routing/pimsm/neighbor` 中的 `R` 标志用于标记作为 DR 的邻居，`/routing/pimsm/interface` 中的 `R` 标志用于标记本路由器作为 DR 的接口。

### 邻居 {#neighbors}

`/routing/pimsm/neighbor` 中邻居的 `timeout` 显示该邻居最后一条 Hello 消息对应保持时间的剩余值。RFC 7761 将 Hello 的默认保持时间设置为 hello 周期的 3.5 倍：当默认 hello 周期为 30 秒时，即为 1 分 45 秒。

### IGMP 和 MLD 查询器 {#igmp-and-mld-queriers}

`/routing/pimsm/igmp-interface-template` 中的接口会在 IPv4 实例中发送 IGMPv3 查询，在 IPv6 实例中发送 MLDv2 查询。默认情况下，每 2 分 5 秒（`query-interval`）发送一次，最大响应时间为 10 秒。`/routing/pimsm/interface` 显示每个接口的查询器状态（`gmp.querier`）。

### Log

PIM-SM 日志记录在 `pim` 主题下。`route,pim,info` 消息显示实例、接口和组何时创建。

有关所有属性，请参阅 CLI 参考中的 [`/routing/pimsm`](/docs/cli-reference/routing/pimsm)。
