---
title: "HWMPplus mesh"
description: "本页介绍 MikroTik RouterOS 中的 HWMP+ mesh 协议，这是一种面向无线 mesh 网络、使用 Hybrid Wireless Mesh Protocol 的二层路由解决方案。内容涵盖接口属性、端口配置和 FDB 状态，并包含动态 WDS 链路集成的示例。"
tags:
  - 'mesh'
  - 'hwmpplus'
source: https://manual.mikrotik.com/docs/7.24/wireless/abgn/hwmpplus-mesh
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T05:12:13.248Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

**子菜单：** `/interface/mesh`

HWMP+ 是 MikroTik 专有的二层路由协议，适用于无线 mesh 网络。它基于 IEEE 802.11s 草案标准中的 Hybrid Wireless Mesh Protocol（HWMP）。在 mesh 部署中，可以用它替代（Rapid）Spanning Tree 协议，以确保无环路的最优路由。

不过，HWMP+ 协议与 IEEE 802.11s 草案标准中的 HWMP 并不兼容。

请注意，网络中使用的分发系统不必是无线分发系统（WDS）。HWMP+ mesh 路由不仅支持 WDS 接口，还支持 mesh 内部的以太网接口。因此，您既可以使用简单的基于以太网的分发系统，也可以将 WDS 和以太网链路组合使用！

:::warning
HWMPplus 不支持 [Wifi](/docs/wireless/wifi) 接口，但可用于 [Wireless](/docs/wireless) 接口。
:::

## 属性 {#properties}

### Mesh

| 属性 | 说明 |
| :-- | :-- |
| **admin-mac**（*MAC address*；**默认值：00:00:00:00:00:00**） | 管理上分配的 MAC 地址，在 **auto-mac** 设置禁用时使用 |
| **arp**（*disabled \| enabled \| proxy-arp \| reply-only*；默认值：**enabled**） | ARP 设置 |
| **auto-mac**（*boolean*；默认值：**no**） | 如果禁用，则使用 **admin-mac** 的值作为 mesh 接口的 MAC 地址；否则，如果存在端口，则使用某个端口的地址 |
| **hwmp-default-hoplimit**（*integer: 1..255*；默认值：） | 生成的路由协议数据包的最大跳数；HWMP+ 数据包被转发 “hoplimit” 次后将被丢弃 |
| **hwmp-prep-lifetime**（*time*；默认值：**5m**） | 根据收到的 PREP 或 PREQ 消息创建的路由的生存时间 |
| **hwmp-preq-destination-only**（*boolean*；默认值：**yes**） | 是否只有目的节点可以响应 HWMP+ PREQ 消息 |
| **hwmp-preq-reply-and-forward**（*boolean*；默认值：**yes**） | 中间节点在响应 HWMP+ PREQ 消息后是否应转发该消息。仅在 **hwmp-preq-destination-only** 禁用时有用 |
| **hwmp-preq-retries**（*integer*；默认值：**2**） | 在认为某个 MAC 地址不可达之前，重试对该地址进行路由发现的次数 |
| **hwmp-preq-waiting-time**（*time*；默认值：**4s**） | 等待第一个 PREQ 消息响应的时长。注意，后续 PREQ 的等待时间会按指数增加 |
| **hwmp-rann-interval**（*time*；默认值：**10s**） | 发送 HWMP+ RANN 消息的频率 |
| **hwmp-rann-lifetime**（*time*；默认值：**1s**） | 根据收到的 RANN 消息创建的路由的生存时间 |
| **hwmp-rann-propagation-delay**（*time*；默认值：**0.5s**） | 传播 RANN 消息前的等待时长。单位为秒 |
| **mesh-portal**（*boolean*；默认值：**no**） | 此接口是否为 mesh 网络中的门户 |
| **mtu**（*number*；默认值：**1500**） | 最大传输单元大小 |
| **name**（*string*；默认值：） | 接口名称 |
| **reoptimize-paths**（*boolean*；默认值：**no**） | 是否定期发送 PREQ 消息以查询已知 MAC 地址。如果网络拓扑经常变化，启用此设置会很有用。注意，如果重新优化 PREQ 未收到响应，现有路径仍会保留（直到超时） |

### Port

| 属性 | 说明 |
| :-- | :-- |
| **active-port-type**（*read-only: wireless \| WDS \| ethernet-mesh \| ethernet-bridge \| ethernet-mixed*；默认值：） | 实际使用的端口类型和状态 |
| **hello-interval**（*time*；默认值：**10s**） | 发送 HWMP+ Hello 消息之间的最大间隔。仅用于 Ethernet 类型端口 |
| **interface**（*interface name*；默认值：） | 要加入 mesh 的接口名称 |
| **mesh**（*interface name*；默认值：） | 此端口所属的 mesh 接口 |
| **path-cost**（*integer: 0..65535*；默认值：**10**） | 到接口的路径开销，路由协议用于确定“最佳”路径 |
| **port-type**（*WDS \| auto \| ethernet \| wireless*；默认值：） | 要使用的端口类型<ul><li>auto - 端口类型根据底层接口的类型自动确定</li><li>WDS - 无线分发系统接口。远程 MAC 地址从无线连接数据中获知</li><li>ethernet - 远程 MAC 地址从 HWMP+ Hello 消息中获知，或从接收或转发的流量中的源 MAC 地址获知</li><li>wireless - 远程 MAC 地址从无线连接数据中获知</li></ul> |

### FDB 状态 {#fdb-status}

| 属性 | 说明 |
| :-- | :-- |
| **mac-address**（*MAC address*） | 此 FDB 条目对应的 MAC 地址 |
| **seq-number**（*integer*） | 路由协议中用于避免环路的序列号 |
| **type**（*local \| outsider \| direct \| mesh \| neighbor \| larval \| unknown*） | 此 FDB 条目的类型<ul><li>local -- MAC 地址属于本地路由器本身</li><li>outsider -- MAC 地址属于 mesh 网络外部的设备</li><li>direct -- MAC 地址属于 mesh 网络中某接口上的无线客户端</li><li>mesh -- MAC 地址属于可通过 mesh 网络访问的设备；该设备可以是 mesh 网络的内部或外部设备</li><li>neighbor -- MAC 地址属于与此路由器直接相邻的 mesh 路由器</li><li>larval -- MAC 地址属于可通过 mesh 网络访问的未知设备</li><li>unknown -- MAC 地址属于未知设备</li></ul> |
| **mesh**（*interface name*） | 此 FDB 条目所属的 mesh 接口 |
| **on-interface**（*interface name*） | 用于流量转发的 mesh 端口，类似于下一跳值 |
| **lifetime**（*time*） | 此条目未用于流量转发时剩余的生存时间 |
| **age**（*time*） | 此 FDB 条目的存在时间 |
| **metric**（*integer*） | 路由协议用于确定“最佳”路径的度量值 |

## 示例 {#example}

![](/img/1760ef1412bdd0ee.webp)

本示例使用静态 WDS 链路，这些链路在变为活动状态时会被动态添加为 mesh 端口。这里使用两个不同的频率：一个用于 AP 互连，另一个用于客户端连接至 AP，因此 AP 必须至少有两个无线接口。当然，所有连接也可以使用同一频率，但由于潜在的干扰问题，效果可能不佳。

在所有 AP 上重复此配置：

```ros
/interface/mesh/add disabled=no
/interface/mesh/port/add interface=wlan1 mesh=mesh1
/interface/mesh/port/add interface=wlan2 mesh=mesh1

 # interface used for AP interconnections 
/interface/wireless/set wlan1 disabled=no ssid=mesh frequency=2437 band=2ghz-b/g/n mode=ap-bridge \
 wds-mode=static-mesh wds-default-bridge=mesh1 

# interface used for client connections
 /interface/wireless/set wlan2 disabled=no ssid=mesh-clients frequency=5180 band=5ghz-a/n/ac mode=ap-bridge 

# a static WDS interface for each AP you want to connect to
/interface/wireless/wds/add disabled=no master-interface=wlan1 name=<descriptive name of remote end> \
 wds-address=<MAC address of remote end> 
```

由于使用的是静态 WDS 模式，这里手动添加 WDS 接口。如果使用 **wds-mode**=**dynamic-mesh**，所有 WDS 接口都会自动创建。此处指定 **frequency** 和 **band** 参数只是为了生成一个有效的示例配置；mesh 协议操作并不局限于这些特定值，也没有针对它们进行优化。

:::warning
可能需要增大无线接口的 **disconnect-timeout** 选项，以使协议更加稳定。
:::

在实际部署中，还应注意使用 `/interface/wireless/security-profile` 保护无线连接的安全。为简单起见，此处不展示该配置。

路由器 A 上的结果（有一个客户端连接到 wlan2）：

```ros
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

```ros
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

测试 ping 是否正常工作：

```ros
[admin@A] > /ping 00:0C:42:00:00:CC
00:0C:42:00:00:CC 64 byte ping time=108 ms
00:0C:42:00:00:CC 64 byte ping time=51 ms
00:0C:42:00:00:CC 64 byte ping time=39 ms
00:0C:42:00:00:CC 64 byte ping time=43 ms
4 packets transmitted, 4 packets received, 0% packet loss
round-trip min/avg/max = 39/60.2/108 ms
```

Router A 必须先发现到 Router C 的路径，因此第一次 ping 的耗时略长。现在 FDB 中也包含 00:0C:42:00:00:CC 的条目，类型为“mesh”。

另外，测试 ARP 解析是否正常，以及 IP 层 ping 是否也正常：

```ros
[admin@A] > /ping 10.4.0.3
10.4.0.3 64 byte ping: ttl=64 time=163 ms
10.4.0.3 64 byte ping: ttl=64 time=46 ms
10.4.0.3 64 byte ping: ttl=64 time=48 ms
3 packets transmitted, 3 packets received, 0% packet loss
round-trip min/avg/max = 46/85.6/163 ms
```

#### Mesh traceroute

还有一个 mesh traceroute 命令，可帮助你确定路由使用了哪些路径。

例如，对于此网络：

```ros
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

```ros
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

![](/img/47c65b5c48bfc40e.webp)  

路由器 C 向 A 发送单播响应：
![](/img/082c745aa3090e0e.webp)

在反应式模式下，HWMP+ 与 AODV（Ad-hoc On-demand Distance Vector）非常相似。所有路径均按需发现，即通过在网络中泛洪 Path Request（PREQ）消息。目的节点或某个拥有通往目的节点路径的路由器将回复 Path Response（PREP）。注意，如果目的地址属于某个客户端，则该客户端所连接的 AP 将作为其代理（即代表该客户端回复 PREQ）。

该模式最适合移动网络，和/或大部分通信发生在 mesh 内部节点之间的情况。

### 主动模式 {#proactive-mode}

根节点通过泛洪 RANN 宣告自身：

![](/img/73dd8c90f0b07352.webp)  

内部节点以 PREG 响应：
![](/img/7d78350bb549d5cd.webp)  

在主动模式下，部分路由器被配置为门户。一般而言，作为门户意味着该路由器具有连接到其他网络的接口，即它是通往网状网络的入口/出口点。

门户通过在网络中泛洪根节点通告（RANN）消息来宣告自身的存在。内部节点将以路径注册（PREG）消息回复。该过程的结果是以门户为根的路由树。

通往门户的路由将充当一种默认路由。如果内部路由器不知道通往特定目的地的路径，就会将所有数据转发到最近的门户。如有需要，门户随后会代表路由器发现该路径。之后，数据将流经该门户。除非数据是发送给门户本身，或是发送到门户具有接口的某个外部网络，否则这可能导致次优路由。

当大部分流量在内部 mesh 节点和少数门户节点之间传输时，主动模式最为适用。

### 拓扑变更检测 {#topology-change-detection}

数据流路径：
![](/img/9ce080b253f40857.webp)

链路消失后，错误会向上游传播：
![](/img/b221bdf77838181d.webp)  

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

目前，该协议不考虑链路上正在使用的带宽量，但将来也可能会将其纳入考虑。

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

请注意，如果两个接入点之间存在 WDS 链路，则两端必须具有相同的配置（两端均作为 mesh 中的端口，或两端均作为网桥接口中的端口）。

也可将网桥接口作为 mesh 端口（例如，以便能够使用网桥防火墙）。

**问：能否为网络设置多个入口/出口点？**

答：如果入口/出口点配置为 portal（即使用 proactive mode），mesh 网络中的每台路由器都会选择距离最近的 portal，并将所有数据转发给它。如有需要，portal 随后会代表该路由器发现路径。

**问：如何控制或过滤 mesh 流量？**

答：目前唯一的方法是使用网桥防火墙。创建网桥接口，将 WDS 接口和/或以太网接口加入该网桥，再将该网桥加入 mesh 接口。然后配置网桥防火墙规则。

要匹配用于 mesh 流量封装的 MAC 协议，请使用 MAC 协议号 0x9AAA；要匹配 mesh 路由流量，请使用 MAC 协议号 0x9AAB。示例：

```ros
/interface/bridge/settings/set use-ip-firewall=yes 
/interface/bridge/filter/add chain=input action=log mac-protocol=0x9aaa 
/interface/bridge/filter/add chain=input action=log mac-protocol=0x9aab
```

:::warning
完全有可能创建出无法工作的 mesh/网桥混合设置（例如，用网桥代替交换机的*有问题的示例 1*）。推荐的故障安全且始终有效的做法是，为每个物理接口创建单独的网桥接口；然后将所有这些网桥接口添加为 mesh 端口。
:::

## 高级主题 {#advanced-topics}

众所周知，二层桥接或路由设置很容易出现问题，调试起来也可能很困难。（相比之下，三层路由设置更易调试。）因此，下面列出几个可能给您带来问题的错误配置示例。请避免使用它们！

### 问题示例 1：Mesh 网络中的 Ethernet 交换机 {#problematic-example-1-ethernet-switch-inside-a-mesh}

*路由器 A 位于 Mesh 网络之外；其余路由器均位于 Mesh 网络之内。对于路由器 B、C、D，所有接口都作为 Mesh 端口添加*：
![](/img/92bc53a2f8c65140.webp)

路由器 A 将无法与路由器 C 可靠通信。当 D 是 Ethernet 的指定路由器时，问题就会显现；如果由 B 承担此角色，则一切正常。问题的主要原因是 Ethernet 交换机上的 MAC 地址学习。

设想路由器 A 想向 C 发送数据时会发生什么。假设路由器 A 要么已掌握目标信息，要么将数据泛洪到所有接口。无论哪种方式，数据都会到达交换机。交换机对目的 MAC 地址一无所知，因此将数据转发给 B 和 D。

现在会发生什么：

1. B 通过 mesh 接口收到该数据包。由于该 MAC 地址并非 B 的本地地址，且 B 知道自己不是该以太网的指定路由器，因此直接忽略该数据包。
2. D 通过 mesh 接口收到该数据包。由于该 MAC 地址并非 D 的本地地址，且 D 是该以太网的指定路由器，因此 D 启动到 C 的路径发现过程。

路径发现完成后，D 得知 C 可经由 B 到达。现在 D 封装该数据包，并将其转发回以太网。封装后的数据包由交换机转发，由 B 接收并转发，最后由 C 接收。到目前为止，一切正常。

现在，C 很可能会响应该数据包。由于 B 已经知道 A 的位置，B 将解封装并转发该响应数据包。但现在交换机会学习到，C 的 MAC 地址可经由 B 到达！这意味着，下次有来自 A 且发往 C 的数据到达时，交换机将*仅*把数据转发给 B（当然，B 会静默忽略该数据包）！

相反，如果 B 承担指定路由器的角色，一切都会正常，因为流量不必两次经过以太网交换机。

***故障排查***：要么避免这种组网方式，要么在交换机上禁用 MAC 地址学习。请注意，在许多交换机上无法做到这一点。

另请注意，只要满足以下任一条件，就不会有问题：

- 路由器 A 支持 HWMP+，并已配置使用 HWMP+。
- 或者将以太网交换机替换为支持 HWMP+ 且已将以太网接口添加为 mesh 端口的路由器。

### 问题示例 2：无线模式 {#problematic-example-2-wireless-modes}

*考虑以下（无效的）设置示例*……*路由器 A 和 B 位于 mesh 内，路由器 C 位于 mesh 外。对于路由器 A 和 B，所有接口都作为 mesh 端口添加：*

![](/img/1e417ebd5022491a.webp)

现在无法在路由器 B 上桥接 wlan1 和 wlan2。如果了解 WDS 的工作原理，原因就相当明显。WDS 通信使用四地址帧。这是因为无线多跳转发需要知道中间跳的地址，以及原始发送方和最终接收方的地址。相比之下，非 WDS 的 802.11 通信在一个帧中只包含三个 MAC 地址。这就是在 station 模式下无法进行多跳转发的原因。

***故障排查***取决于要实现的目标：

1. 如果希望路由器 C 作为无线或以太网流量的中继器，请配置路由器 B 与路由器 C 之间的 WDS 链路，并在所有节点上运行 mesh 路由协议。
2. 在其他情况下，将路由器 B 上的 wlan2 配置为 AP 模式，并将路由器 C 上的 WLAN 配置为 station 模式。
