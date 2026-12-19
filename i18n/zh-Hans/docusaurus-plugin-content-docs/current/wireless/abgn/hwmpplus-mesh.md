---
sidebar_key: "wireless/abgn/hwmpplus-mesh"
sidebar_position: 2
title: "HWMP+ 网状网络"
description: "HWMP+，无线软件包中用于网状网络的 MikroTik 二层路由协议：由通过 WDS 链路连接的接入点组成的网状网络，反应模式与主动模式的工作方式，拓扑变化检测，常见问题解答以及应避免的设置。"
tags:
  - 'mesh'
  - 'hwmpplus'
source: https://manual.mikrotik.com/docs/wireless/abgn/hwmpplus-mesh
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T15:35:10.587Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "HWMP+ 网状网络"
---

**软件包：** `wireless`

**Sub-menu:** `/interface/mesh`

HWMP+ 是 MikroTik 用于无线 mesh 网络的二层路由协议。它基于 IEEE 802.11s 草案标准中的 Hybrid Wireless Mesh Protocol（HWMP），但与该协议不兼容。在 mesh 部署中，请使用它代替（Rapid）Spanning Tree，以实现无环的最优路由。

mesh 无需无线分布系统（WDS）。HWMP+ 同时支持将 WDS 接口和以太网接口作为 mesh 端口，因此分布系统可采用以太网、WDS，或两者兼用。

:::warning
HWMP+ 无法在 [`/interface/wifi`](/docs/wireless/wifi) 接口上运行。它适用于 `wireless` 软件包的接口。
:::

一个 mesh 接口（`/interface/mesh`）拥有端口（`/interface/mesh/port`），这一点与网桥相同。转发数据库（`/interface/mesh/fdb`）显示 mesh 已知的 MAC 地址以及到达这些地址的方式，`/interface/mesh/traceroute` 则显示到达某个 MAC 地址的路径。相关设置与字段请参阅 CLI 参考：[`mesh`](/docs/cli-reference/interface/mesh)、[`port`](/docs/cli-reference/interface/mesh/port)、[`fdb`](/docs/cli-reference/interface/mesh/fdb) 和 [`traceroute`](/docs/cli-reference/interface/mesh/traceroute)。

## 示例 {#example}

![Routers A, B, C and D linked by WDS in a ring, with their MAC addresses and IP addresses 10.4.0.1 to 10.4.0.4, and a client connected to Router A](/img/1760ef1412bdd0ee.webp)

此示例使用静态 WDS 链路，这些链路在变为活动状态时会作为端口添加到 mesh 中。它使用两个频率：一个用于接入点之间的链路，另一个用于客户端。因此，每个接入点都需要两个无线接口。所有连接使用同一频率也可以工作，但干扰可能使其性能变差。

在所有接入点上重复此配置。在所有接入点上使用相同的密钥，并为每个要连接的接入点添加一个 WDS 接口，同时指定其 MAC 地址：

```ros
/interface/wireless/security-profiles
add name=mesh mode=dynamic-keys authentication-types=wpa2-psk \
    wpa2-pre-shared-key=change-this-mesh-key
/interface/mesh
add name=mesh1
/interface/mesh/port
add interface=wlan1 mesh=mesh1
add interface=wlan2 mesh=mesh1
# interface used for AP interconnections
/interface/wireless
set wlan1 disabled=no ssid=mesh frequency=2437 band=2ghz-b/g/n \
    mode=ap-bridge security-profile=mesh wds-mode=static-mesh \
    wds-default-bridge=mesh1
# interface used for client connections
set wlan2 disabled=no ssid=mesh-clients frequency=5180 \
    band=5ghz-a/n/ac mode=ap-bridge security-profile=mesh
# a static WDS interface for each AP you want to connect to
/interface/wireless/wds
add disabled=no master-interface=wlan1 name=router_B \
    wds-address=02:00:00:00:00:BB
```

使用 `wds-mode=static-mesh` 时，WDS 接口需手动添加。使用 `wds-mode=dynamic-mesh` 时，接口会自动创建。`frequency` 和 `band` 值只是为了使示例完整：mesh 协议并不局限于这些值。

:::warning
可能需要增大无线接口的 `disconnect-timeout` 设置，以使协议更稳定。
:::

在每个接入点上检查 mesh 端口和转发数据库。WDS 链路处于启用状态时，会作为动态端口列出。连接到 `wlan2` 的客户端在转发数据库中的状态为 `direct`：

```ros
/interface/mesh/port/print detail
```

```text
Flags: I - INACTIVE
0  I interface=wlan1 mesh=mesh1 path-cost=10 hello-interval=10s port-type=auto

1    interface=wlan2 mesh=mesh1 path-cost=10 hello-interval=10s port-type=auto
     active-port-type=wireless
```

```ros
/interface/mesh/fdb/print
```

```text
Flags: A - ACTIVE
Columns: MESH, TYPE, MAC-ADDRESS, ON-INTERFACE, AGE
  MESH   TYPE    MAC-ADDRESS        ON-INTERFACE  AGE
A mesh1  local   00:00:00:00:00:00                23s
A mesh1  direct  02:00:00:00:30:01  wlan2         24s
A mesh1  local   02:00:00:00:65:F5                24s
```

通过 mesh 接口的 MAC Ping 可到达该客户端：

```ros
/ping 02:00:00:00:30:01 count=3 interface=mesh1
```

```text
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 02:00:00:00:30:01                          70     3ms106us
    1 02:00:00:00:30:01                          70     2ms847us
    2 02:00:00:00:30:01                          70     4ms62us
    sent=3 received=3 packet-loss=0% min-rtt=2ms847us avg-rtt=3ms338us
   max-rtt=4ms62us
```

环中路由器 A 上的结果，其中一个客户端连接到 `wlan2`：

```text
[admin@A] > /interface/mesh/print
Flags: X - disabled, R - running
0 R name="mesh1" mtu=1500 arp=enabled mac-address=00:0C:42:0C:B5:A4 auto-mac=yes
admin-mac=00:00:00:00:00:00 mesh-portal=no hwmp-default-hoplimit=32
hwmp-preq-waiting-time=4s hwmp-preq-retries=2 hwmp-preq-destination-only=yes
hwmp-preq-reply-and-forward=yes hwmp-prep-lifetime=5m hwmp-rann-interval=10s
hwmp-rann-propagation-delay=1s hwmp-rann-lifetime=22s

[admin@A] > /interface/mesh/port/print detail
Flags: X - disabled, I - inactive, D - dynamic
0 interface=wlan1 mesh=mesh1 path-cost=10 hello-interval=10s port-type=auto port-type-used=wireless
1 interface=wlan2 mesh=mesh1 path-cost=10 hello-interval=10s port-type=auto port-type-used=wireless
2 D interface=router_B mesh=mesh1 path-cost=105 hello-interval=10s port-type=auto port-type-used=WDS
3 D interface=router_D mesh=mesh1 path-cost=76 hello-interval=10s port-type=auto port-type-used=WDS
```

此时 FDB（Forwarding Database，转发数据库）仅包含以下信息：本地 MAC 地址、可通过本地接口访问的非 mesh 节点，以及直接 mesh 邻居：

```text
[admin@A] /interface/mesh/fdb/print
Flags: A - active, R - root
MESH TYPE MAC-ADDRESS ON-INTERFACE LIFETIME AGE
A mesh1 local 00:0C:42:00:00:AA 3m17s
A mesh1 neighbor 00:0C:42:00:00:BB router_B 1m2s
A mesh1 neighbor 00:0C:42:00:00:DD router_D 3m16s
A mesh1 direct 00:0C:42:0C:7A:2B wlan2 2m56s
A mesh1 local 00:0C:42:0C:B5:A4 2m56s

[admin@A] /interface/mesh/fdb/print detail
Flags: A - active, R - root
A mac-address=00:0C:42:00:00:AA type=local age=3m21s mesh=mesh1 metric=0 seqnum=4294967196
A mac-address=00:0C:42:00:00:BB type=neighbor on-interface=router_B age=1m6s mesh=mesh1 metric=132 seqnum=4294967196
A mac-address=00:0C:42:00:00:DD type=neighbor on-interface=router_D age=3m20s mesh=mesh1 metric=79 seqnum=4294967196
A mac-address=00:0C:42:0C:7A:2B type=direct on-interface=wlan2 age=3m mesh=mesh1 metric=10 seqnum=0
A mac-address=00:0C:42:0C:B5:A4 type=local age=3m mesh=mesh1 metric=0 seqnum=0
```

对路由器 C 进行 MAC ping：

```text
[admin@A] > /ping 00:0C:42:00:00:CC
00:0C:42:00:00:CC 64 byte ping time=108 ms
00:0C:42:00:00:CC 64 byte ping time=51 ms
00:0C:42:00:00:CC 64 byte ping time=39 ms
00:0C:42:00:00:CC 64 byte ping time=43 ms
4 packets transmitted, 4 packets received, 0% packet loss
round-trip min/avg/max = 39/60.2/108 ms
```

Router A 必须先发现到 Router C 的路径，因此第一次 ping 的耗时略长。现在 FDB 中也包含 00:0C:42:00:00:CC 的条目，类型为“mesh”。

ARP 和 IP Ping 也可正常工作：

```text
[admin@A] > /ping 10.4.0.3
10.4.0.3 64 byte ping: ttl=64 time=163 ms
10.4.0.3 64 byte ping: ttl=64 time=46 ms
10.4.0.3 64 byte ping: ttl=64 time=48 ms
3 packets transmitted, 3 packets received, 0% packet loss
round-trip min/avg/max = 46/85.6/163 ms
```

### Mesh traceroute

mesh traceroute 命令显示 mesh 到某个 MAC 地址所使用的路径。

例如，对于此网络：

```text
[admin@1] /interface/mesh/fdb/print
Flags: A - active, R - root
MESH TYPE MAC-ADDRESS ON-INTERFACE LIFETIME AGE
A mesh1 local 00:0C:42:00:00:01 7m1s
A mesh1 mesh 00:0C:42:00:00:02 wds4 17s 4s
A mesh1 mesh 00:0C:42:00:00:12 wds4 4m58s 1s
A mesh1 mesh 00:0C:42:00:00:13 wds4 19s 2s
A mesh1 neighbor 00:0C:42:00:00:16 wds4 7m1s
A mesh1 mesh 00:0C:42:00:00:24 wds4 18s 3s
```

Traceroute 到 00:0C:42:00:00:12 显示：

```text
[admin@1] /interface/mesh/traceroute mesh1 00:0C:42:00:00:12
ADDRESS TIME STATUS
00:0C:42:00:00:16 1ms ttl-exceeded
00:0C:42:00:00:02 2ms ttl-exceeded
00:0C:42:00:00:24 4ms ttl-exceeded
00:0C:42:00:00:13 6ms ttl-exceeded
00:0C:42:00:00:12 6ms success
```

## 协议说明 {#protocol-description}

### 响应模式 {#reactive-mode}

路由器 A 希望发现通往 C 的路径：

![Router A floods a PREQ message through the mesh to find a path to Router C](/img/47c65b5c48bfc40e.webp)  

Router C 向 A 发送单播响应：

![Router C sends a unicast PREP message back to Router A through Router B](/img/7389a29cd9c239f6.webp)

在响应模式下，HWMP+ 与 AODV（Ad-hoc On-demand Distance Vector，自组织按需距离矢量）非常相似。所有路径均通过按需发现在网络中发现，方式是在网络中泛洪 Path Request（PREQ）消息。目的节点或拥有通往目的节点路径的路由器会回复 Path Response（PREP）。如果目的地址属于某个客户端，则该客户端所连接的 AP 充当其代理：由该 AP 代表客户端回复 PREQ。

该模式最适合移动网络，和/或大部分通信发生在 mesh 内部节点之间的情况。

### 主动模式 {#proactive-mode}

根节点通过泛洪 RANN 宣告自身：

![The portal floods a RANN message to all mesh routers](/img/73dd8c90f0b07352.webp)  

内部节点以 PREGs 响应：

![The internal mesh routers send PREG messages back to the portal](/img/7d78350bb549d5cd.webp)  

在主动模式下，部分路由器配置为门户。门户是具有连接另一个网络的接口的路由器：即网状网络的入口和出口点。

门户通过在网络中泛洪根节点通告（RANN）消息来宣告自身的存在。内部节点将以路径注册（PREG）消息回复。该过程的结果是以门户为根的路由树。

通往门户的路由将充当一种默认路由。如果内部路由器不知道通往特定目的地的路径，就会将所有数据转发到最近的门户。如有需要，门户随后会代表路由器发现该路径。之后，数据将流经该门户。除非数据是发送给门户本身，或是发送到门户具有接口的某个外部网络，否则这可能导致次优路由。

当大部分流量在内部 mesh 节点和少数门户节点之间传输时，主动模式最为适用。

### 拓扑变更检测 {#topology-change-detection}

数据流路径：

![Data flowing along a path of four mesh routers](/img/9ce080b253f40857.webp)

链路消失后，错误会向上游传播：

![A broken link on the data path and a PERR message sent upstream to the data source](/img/b221bdf77838181d.webp)  

HWMP+ 使用 Path Error（PERR）消息通知链路已消失。该消息会传播到所有上游节点，直至数据源。源节点在收到 PERR 后重新启动路径发现过程。

## FAQ

**问：这比 RSTP 好在哪里？**

答：它可以提供最优路由。RSTP 仅用于防止环路。

**Q. 路由选择是如何进行的？**

**A.** 发现过程结束后，始终选择度量值最佳的路由。此外还有一个配置选项，可定期对已知路由重新优化。

路由度量值按各条链路度量值之和计算。

链路度量值的计算方式与 (R)STP 协议相同：

- 对于以太网链路，metric 采用静态配置（例如与 OSPF 相同）。
- 对于 WDS 链路，metric 会根据实际链路带宽动态更新，而实际链路带宽又受无线信号强度和所选数据传输速率的影响。

The protocol does not take into account how much of the link bandwidth is in use.

**Q. 与 OSPF/RIP/三层路由相比，这种方式好在哪里？**

A. WDS 网络通常采用桥接，而不是路由。自配置能力对网状网络很重要，而且路由通常比桥接需要多得多的配置。当然，始终可以在桥接网络上运行任何 L3 路由协议，但在网状网络中这通常意义不大。

:::warning
由于 mesh 协议不包含优化的二层组播转发，最好避免在 mesh 网络上转发任何组播流量（包括 OSPF）。如果需要使用 OSPF，则必须改为配置使用单播模式的 [OSPF NBMA](/docs/user-guides/routing-and-networking-protocols/unicast/ospf/neighbour-relationship#discovery-on-nbma-subnets) 邻居。
:::

**问：性能/CPU 需求如何？**

答：在正确配置的情况下，该协议本身占用的资源将远少于 OSPF（举例来说）。单台路由器上的数据转发性能应接近网桥转发。

**问：它如何与使用 RSTP 的现有 mesh 部署协同工作？**

A. RSTP 网络的内部结构对 mesh 协议是透明的（因为 mesh hello 数据包会在 RSTP 网络内部转发）。mesh 会将 RSTP 网络中两个入口点之间的路径视为单个网段。另一方面，mesh 网络对 RSTP 并不透明，因为 RSTP hello 数据包不会在 mesh 网络内部转发。

:::warning
如果 mesh 网络在两个或更多点连接到 RSTP 网络，则可能出现路由环路！
:::

两个接入点之间的 WDS 链路两端需要相同配置（两端均作为 mesh 中的端口，或两端均作为网桥接口中的端口）。

也可将网桥接口作为 mesh 端口（例如，以便能够使用网桥防火墙）。

**问：能否为网络设置多个入口/出口点？**

A. 如果入口/出口点配置为门户（主动模式），网状网络内的每个路由器都会选择距离最近的门户，并将所有数据转发给它。随后，门户会在需要时代表该路由器发现路径。

**问：如何控制或过滤 mesh 流量？**

A. 使用网桥防火墙。创建网桥接口，将 WDS 接口和/或以太网加入该网桥，然后将该网桥加入 mesh 接口。接着配置网桥防火墙规则。

要匹配用于 mesh 流量封装的 MAC 协议，请使用 MAC 协议号 0x9AAA；要匹配 mesh 路由流量，请使用 MAC 协议号 0x9AAB。示例：

```ros
/interface/bridge/settings/set use-ip-firewall=yes 
/interface/bridge/filter/add chain=input action=log mac-protocol=0x9aaa 
/interface/bridge/filter/add chain=input action=log mac-protocol=0x9aab
```

:::warning
混合 mesh/网桥设置可能失败（例如，在 *问题示例 1* 中用网桥代替交换机）。推荐的故障安全做法始终有效：为每个物理接口创建单独的网桥接口，然后将所有这些网桥接口作为 mesh 端口添加。
:::

## 高级主题 {#advanced-topics}

二层桥接和路由设置容易出错，且比三层路由更难调试。这类设置会导致问题，请避免使用。

### 问题示例 1：Mesh 网络中的 Ethernet 交换机 {#problematic-example-1-ethernet-switch-inside-a-mesh}

*Router A 位于 mesh 之外；其余所有 Router 均在 mesh 之内。对于 Router B、C、D，所有接口都作为 mesh 端口添加*：
![Router A 位于 mesh 之外，通过以太网交换机连接到 Router B 和 D，Router B、C、D 同处于 mesh 之中](/img/92bc53a2f8c65140.webp)

路由器 A 将无法与路由器 C 可靠通信。当 D 是 Ethernet 的指定路由器时，问题就会显现；如果由 B 承担此角色，则一切正常。问题的主要原因是 Ethernet 交换机上的 MAC 地址学习。

设想路由器 A 要向 C 发送数据时的情形。路由器 A 要么已知路径，要么将数据泛洪到所有接口。无论哪种方式，数据都会到达交换机。交换机对目的 MAC 地址一无所知，因此将数据转发给 B 和 D 两者。

现在会发生什么：

1. B 在 mesh 接口上接收数据包。由于该 MAC 地址不属于 B 本地，且 B 知道自身不是该以太网网络的指定路由器，因此忽略该数据包。
2. D 在 mesh 接口上接收数据包。由于该 MAC 地址不属于 D 本地，且 D 是该以太网网络的指定路由器，因此启动到 C 的路径发现过程。

路径发现完成后，D 得知 C 可经由 B 到达。现在 D 封装该数据包，并将其转发回以太网。封装后的数据包由交换机转发，由 B 接收并转发，最后由 C 接收。到目前为止，一切正常。

现在，C 很可能会响应该数据包。由于 B 已经知道 A 的位置，B 将解封装并转发该响应数据包。但现在交换机会学习到，C 的 MAC 地址可经由 B 到达！这意味着，下次有来自 A 且发往 C 的数据到达时，交换机将*仅*把数据转发给 B（当然，B 会静默忽略该数据包）！

相反，如果 B 承担指定路由器的角色，一切都会正常，因为流量不必两次经过以太网交换机。

***故障排除***：要么避免这种设置，要么在交换机上禁用 MAC 地址学习。许多交换机无法做到这一点。

以下任一情况均无问题：

- 路由器 A 支持 HWMP+，并已配置使用 HWMP+。
- 或者将以太网交换机替换为支持 HWMP+ 且已将以太网接口添加为 mesh 端口的路由器。

### 问题示例 2：无线模式 {#problematic-example-2-wireless-modes}

*考虑以下（无效的）设置示例*……*路由器 A 和 B 位于 mesh 内，路由器 C 位于 mesh 外。对于路由器 A 和 B，所有接口都作为 mesh 端口添加：*

![Router A and Router B in the mesh over WDS, and Router B wlan2 in station mode connected to Router C wlan1 in AP mode](/img/1e417ebd5022491a.webp)

现在无法在路由器 B 上桥接 wlan1 和 wlan2。WDS 通信使用四地址帧。这是因为无线多跳转发需要知道中间跳的地址，以及原始发送方和最终接收方的地址。相比之下，非 WDS 的 802.11 通信在一帧中仅包含三个 MAC 地址。因此，无法在 station 模式下进行多跳转发。

***故障排查***取决于要实现的目标：

1. 如果希望路由器 C 作为无线或以太网流量的中继器，请配置路由器 B 与路由器 C 之间的 WDS 链路，并在所有节点上运行 mesh 路由协议。
2. 在其他情况下，将路由器 B 上的 wlan2 配置为 AP 模式，并将路由器 C 上的 WLAN 配置为 station 模式。
