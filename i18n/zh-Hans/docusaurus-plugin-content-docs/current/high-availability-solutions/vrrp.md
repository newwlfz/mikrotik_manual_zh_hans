---
sidebar_key: "high-availability-solutions/vrrp"
sidebar_position: 5
title: "VRRP"
description: "VRRP 通过将 RouterOS 路由器组合为虚拟路由器来提供冗余默认网关。本页涵盖协议、虚拟 MAC 地址、主路由器选举和抢占、IPv4 和 IPv6 配置、连接跟踪同步、组权限以及故障排查。"
tags:
  - 'vrrp'
  - 'routing-redundancy'
source: https://manual.mikrotik.com/docs/high-availability-solutions/vrrp
captured_at: '2026-12-29T08:34:11.736Z'
translated_at: "2026-12-29T09:01:57.171Z"
translation_provider: "opencode-go"
translation_model: "beam-contributor"
translation_source: "llm"
---

VRRP（Virtual Router Redundancy Protocol）为 LAN 提供冗余的默认网关。两台或更多路由器组成一个虚拟路由器，共享同一个虚拟 IP 地址和虚拟 MAC 地址。其中一台路由器为主路由器，负责转发发往该地址的流量；其余路由器为备份路由器，在主路由器故障时接管。主机始终使用同一个网关地址，因此其配置无需更改。RouterOS 实现 VRRPv2（RFC 3768）和 VRRPv3（RFC 5798）；VRRPv3 支持 IPv4 和 IPv6。

静态配置的第一跳是单点故障：如果该路由器停止运行，主机将失去连接，直到重新配置其网关。OSPF 或 RIP 等动态路由协议可提供另一条路径，但会增加小型网络可能并不需要的复杂性。在 IPv6 中，邻居发现（Neighbor Discovery）只有在多次未收到通告后才能检测到不可达路由器，这可能耗时数十秒。VRRP 可在几秒内检测到主路由器故障，且不会为每台主机增加流量。

:::note
共享同一 VRID 的所有路由器应使用相同的 RouterOS 版本。
:::

配置示例请参阅 [VRRP 配置示例](./user-guides/vrrp-configuration-examples.md)。

## VRRP 工作原理 {#how-vrrp-works}

虚拟路由器由 Virtual Router ID（VRID）和一组虚拟 IP 地址标识。组内每台路由器都配置相同的 VRID 和相同的虚拟地址。所有成员都会接收 VRRP 通告，但只有 master 会周期性发送通告；backup 负责监听并等待 master 停止发送。

VRRP 通告是 IP 协议号为 112 的 IPv4 或 IPv6 组播数据包：

- IPv4 目的地址 `224.0.0.18`，组播 MAC `01:00:5E:00:00:12`。
- IPv6 目的地址 `FF02::12`，组播 MAC `33:33:00:00:00:12`。

对于 IPv4，源地址是父接口的主 IPv4 地址；对于 IPv6，源地址是 VRRP 接口的链路本地地址。通告以 TTL 255 发送，且不会被路由器转发。

所有成员必须使用相同的通告间隔。如果路由器的通告间隔与自身不同，则会丢弃该通告，并在日志中记录 `misconfigured interval`。

### 虚拟 MAC 地址 {#virtual-mac-address}

VRRP 会根据 VRID 为每个虚拟路由器分配一个 MAC 地址。该地址无法设置或编辑。

- IPv4 使用 `00:00:5E:00:01:VRID`。
- IPv6 使用 `00:00:5E:00:02:VRID`。

最后一个八位组是以十六进制表示的 VRID。VRID 49 对应的 IPv4 地址为 `00:00:5E:00:01:31`。Master 将该虚拟 MAC 地址用作其通告的源地址，并使用该地址应答针对虚拟 IP 地址的 ARP 请求或 Neighbor Discovery 请求。VRRP 接口还会根据该 MAC 地址派生一个 IPv6 链路本地地址。

当路由器成为 Master 时，它会从虚拟 MAC 地址发送针对虚拟 IPv4 地址的 ARP 通告，以便在 Master 变更时主机立即更新其 ARP 表。

VRID 在父接口上必须唯一。同一接口上的 IPv4 虚拟路由器和 IPv6 虚拟路由器需要使用不同的 VRID。

### 主节点选举与抢占 {#master-election-and-preemption}

优先级最高的成员成为主节点。优先级范围为 1 到 254，默认值为 100。如果两个成员的优先级相同，则主 IP 地址较高的成员成为主节点。

优先级 255 保留给 owner，即真实地址就是虚拟地址的路由器；优先级 0 保留给放弃该角色的主节点。RouterOS 不接受这两个值，也无法配置为 owner，因此每个 RouterOS 成员上的虚拟地址必须与其真实地址不同。

当前 master 的 `preemption-mode` 设置决定其是否将角色让给之后出现且优先级更高的路由器：

- `yes`（默认）- master 让出角色，优先级更高的路由器成为 master。
- `no` - 即使有优先级更高的路由器可用，master 也会保留该角色直至自身发生故障。

backup 上的该设置不会改变这一决定。请为所有成员设置相同的值，使结果不取决于哪台路由器是 master。

## 配置 {#configuration}

### IPv4

在面向 LAN 的接口上创建 VRRP 接口，将路由器的真实地址添加到该接口，并将共享虚拟地址添加到 VRRP 接口：

```ros
/interface/vrrp/add name=vrrp1 interface=ether5
/ip/address/add address=192.168.1.2/24 interface=ether5
/ip/address/add address=192.168.1.1/32 interface=vrrp1
```

只有 `interface` 参数是必需的。其他设置采用默认值：`vrid=1`、`priority=100`、`interval=1s` 和 `authentication=none`。请显式指定接口名称，因为接口被删除后 RouterOS 不会复用自动分配的名称。

父接口上的真实地址是必需的。没有它，VRRP 接口将保持无效，状态注释为 `No IPv4 address!`。

当虚拟地址与路由器另一接口上的地址属于同一子网时，虚拟地址需要使用 `/32` 子网掩码。RouterOS 为 `/ip/address` 中的每个活动地址添加直连路由，包括 VRRP 接口上的地址。在主节点上，使用子网掩码的虚拟地址（例如 `/24`）会在父接口上真实地址创建的路由旁，为同一子网添加第二条直连路由：

```ros
[admin@R1] > /ip/route/print where dst-address=192.168.1.0/24
Flags: D - DYNAMIC; A - ACTIVE; c - CONNECT; + - ECMP
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
#      DST-ADDRESS    GATEWAY  ROUTING-TABLE  DISTANCE
0 DAc+ 192.168.1.0/24 ether5   main                  0
1 DAc+ 192.168.1.0/24 vrrp1    main                  0
```

两条路由的距离均为 0，因此 RouterOS 将它们标记为等价（`+`），并在两个接口之间分发本地生成的流量，例如 Ping 或 DNS 查询。随后，源地址会在虚拟地址和真实地址之间交替。使用 `/32` 子网掩码时，虚拟地址仅添加指向该单个地址的路由，子网通过父接口保持单条直连路由。虚拟地址在主节点上仍作为本地地址可达。

:::note
启用严格反向路径过滤（`rp-filter=strict`）时，发往虚拟地址的流量可能被丢弃：数据包从父接口进入，但指向虚拟地址的路由指向 VRRP 接口。在必须能够访问该虚拟地址的路由器上设置 `rp-filter=loose`。
:::

按同样方式配置第二台路由器，使用其自身的真实地址、相同的 VRID 和相同的虚拟地址。[配置示例](./user-guides/vrrp-configuration-examples.md) 展示了这两台路由器以及故障切换测试。将虚拟地址设置为 LAN 主机的默认网关，例如通过 DHCP Server 的 `gateway` 设置，而不是任一路由器的真实地址。

检查状态：

```ros
/interface/vrrp/print
Flags: R - RUNNING; M - MASTER
Columns: NAME, INTERFACE, MAC-ADDRESS, VRID, PRIORITY, INTERVAL, VERSION, 
         V3-PROTOCOL, SYNC-CONNECTION-TRACKING
#    NAME   INTERFACE  MAC-ADDRESS        VRID  PRIORITY  IN  V  V3-P  SY
0 RM vrrp1  ether5     00:00:5E:00:01:01     1       100  1s  3  ipv4  no
```

`M` 标志表示主用，`B` 表示备用，`F` 表示故障状态。无法启动的实例显示 `I`（无效），并在状态注释中给出原因，例如 `No IPv4 address!`。

### IPv6

IPv6 需要 VRRPv3。使用 `v3-protocol=ipv6` 创建接口，并通过 `advertise=yes` 添加全局地址：

```ros
/interface/vrrp/add name=vrrp6 interface=ether5 vrid=6 v3-protocol=ipv6
/ipv6/address/add address=fd00:1::1/64 advertise=yes interface=vrrp6
```

VRRP 接口会自动接收链路本地地址，并将其用于通告。使用 `advertise=yes` 时，主用路由器会在 Router Advertisements 中通告该前缀。IPv6 虚拟路由器与同一接口上的 IPv4 虚拟路由器相互独立，并且需要单独的 VRID。

## 连接跟踪同步 {#connection-tracking-synchronization}

连接跟踪同步会将连接跟踪条目从主用路由器复制到备用路由器，以便已建立的连接在故障切换后继续使用。日志和状态中将其称为 CTSYNC。该功能要求两台路由器均启用连接跟踪。连接跟踪默认处于 `auto` 模式，该模式会禁用连接跟踪，直到防火墙规则需要它；当路由器没有此类规则时，请显式启用连接跟踪：

```ros
/ip/firewall/connection/tracking/set enabled=yes
```

在成对的两台路由器上启用同步：

```ros
/interface/vrrp/set [find name=vrrp1] sync-connection-tracking=yes
```

路由器通过 UDP 端口 8275 交换同步数据。如果防火墙过滤路由器之间的流量，请在两台路由器的 input 链中允许该端口。

日志显示同步状态，例如在主路由器上：

```ros
2026-11-13 14:52:10 vrrp,info vrrp1 now MASTER, master down timer
2026-11-13 14:52:10 vrrp,info vrrp1 stop CTSYNC
2026-11-13 14:52:10 vrrp,info vrrp1 starting CTSYNC MASTER
2026-11-13 14:52:10 vrrp,info Obtaining CTSYNC Backup IP address...
2026-11-13 14:52:11 vrrp,info Waiting for CTSYNC Backup...
2026-11-13 14:52:11 vrrp,info CTSYNC Backup ready
2026-11-13 14:52:11 vrrp,info Initial CTSYNC complete
```

在默认的 `passive-active` 模式下，只有主路由器发送连接跟踪数据。当多个 VRRP 组将主路由器角色分散到各路由器时，请使用 `active-active` 模式；此时每个组都需要自己的 `connection-tracking-port`。同步参数请参阅 [`/interface/vrrp`](./vrrp.md) CLI 参考。

## 组权限 {#group-authority}

同一台路由器上的多个 VRRP 接口可以进行分组，以共享同一状态。当路由器在两个接口之间执行 NAT 时，这一点很重要：如果 LAN 实例为 master 而 WAN 实例为 backup，路由器会为一个接口转发流量，但不会为另一个接口转发，导致 NAT 失败。在一个组中，所有成员共享同一状态，因此它们会一起处于 master 或 backup 状态。

一个接口充当组权威。它控制其他成员的状态，并且是唯一发送通告的接口。组成员跟随该权威接口。任一成员发生故障（例如其父接口发生 link-down）都会使整个组进入故障状态。

使用接口及其地址创建组：

```ros
/interface/vrrp/add name=vrrp-lan interface=bridge vrid=2
/interface/vrrp/add name=vrrp-wan interface=ether1 vrid=1
/ip/address/add address=192.168.10.2/24 interface=bridge
/ip/address/add address=192.168.10.1/32 interface=vrrp-lan
/ip/address/add address=192.0.2.2/24 interface=ether1
/ip/address/add address=192.0.2.1/32 interface=vrrp-wan
/interface/vrrp/set [find name=vrrp-lan] group-authority=self
/interface/vrrp/set [find name=vrrp-wan] group-authority=vrrp-lan
```

使用 LAN 接口作为权威接口，使 VRRP 控制流量留在内部网络中。每个成员都需要在其父接口上有一个实际地址和一个虚拟地址；否则该成员会保持 invalid 状态，并带有状态注释 `No IPv4 address!`；而权威接口尚未就绪的成员会显示 `VRRP Group is not ready!`。

## 硬件卸载 {#hardware-offloading}

启用 L3 硬件卸载后，主 VRRP 实例会进行硬件卸载。此时，交换机会路由发往虚拟 MAC 地址的帧。被路由流量的源 MAC 地址仍是父接口的 MAC 地址，而不是虚拟 MAC 地址。该实例在 `/interface/vrrp/print` 中将只读属性 `hw-offloaded` 报告为 `H` 标志。

当实例不是主实例，或 L3 硬件卸载被禁用时，硬件卸载会被移除。并非所有支持 L3 硬件卸载的交换机都提供 VRRP 硬件卸载。有关配置和支持的设备列表，请参阅 [L3 硬件卸载](../bridging-and-switching/l3-hardware-offloading.md)。

## 故障排除 {#troubleshooting}

### 所有路由器均成为 Master {#all-routers-are-master}

无法相互侦听的成员都会成为 Master。检查两台路由器是否使用相同的 VRID、版本、`v3-protocol`、虚拟地址和通告间隔。日志会显示通告被拒绝的原因：

- `misconfigured interval (1 != 2)` - 通告间隔不同。
- `misconfigured authentication type` 或 `simple authentication failed` - VRRPv2 认证不匹配。
- `bad checksum` - 两台路由器的 `v3-checksum-as-v2` 设置不同。
- `misconfigured IP addresses [192.168.1.253](/docs/high-availability-solutions/my) != [192.168.1.1](/docs/high-availability-solutions/received)` - 虚拟地址集合不同。

丢弃 IP 协议 112 的防火墙也会阻止路由器相互侦听。请在两台路由器的 input 链中允许 VRRP。

### VRRP 接口无效 {#the-vrrp-interface-is-invalid}

`I` 标志表示实例无法运行。状态注释会给出原因：

- `No IPv4 address!` - 父接口没有地址，或 VRRP 接口没有虚拟地址。
- `VRRP Group is not ready!` - 组权威尚未就绪。

### 备份节点未接管 {#a-backup-does-not-take-over}

检查备用路由器是否具有相同的虚拟地址和 VRID，并检查其父接口是否处于 up 状态。当主路由器仍可达时，优先级较低的备用路由器会保持备用状态；如果优先级相同，则主 IP 地址较低的路由器会保持备用状态。仅当优先级更高，或优先级相同但主 IP 地址更高时，才会触发抢占。如果主路由器的 `preemption-mode` 为 `no`，则更高优先级的路由器恢复后，它也会保持该角色。

### 连接跟踪同步未启动 {#connection-tracking-synchronization-does-not-start}

检查两台路由器上是否均启用了 `sync-connection-tracking`，以及连接跟踪是否已启用；否则，VRRP 接口会显示状态备注 `Connection tracking inactive!`，并且不会同步任何数据。在路由器之间允许 UDP 端口 8275。如果同步数据必须使用与 VRRP 通告不同的路径，请将 `remote-address` 设置为另一台路由器的地址。

### 故障切换后无流量 {#no-traffic-after-a-failover}

确认 backup 已成为 master 且已配置虚拟地址。在主机上检查该虚拟地址的 ARP 或 Neighbor Discovery 条目：该地址必须解析为虚拟 MAC 地址，而不是物理接口的 MAC 地址。

## 技术细节 {#technical-details}

### 路由器状态 {#router-states}

```mermaid
stateDiagram-v2
    direction LR
    Init --> Backup: instance starts
    Backup --> Master: master down, priority 0 or preemption
    Master --> Backup: higher priority advertisement
    Backup --> Init: shutdown
    Master --> Init: shutdown
```

协议定义了三种状态：

- **Init** - 实例正在等待启动。RouterOS 实例不使用 owner 启动路径，因为优先级 255 会被拒绝。
- **Backup** - 实例监听通告，不为虚拟地址转发流量。当 master-down 定时器超时、收到优先级为 0 的通告，或抢占适用且自身优先级更高时，它会成为 master。
- **Master** - 实例为虚拟地址转发流量，应答 ARP 和 Neighbor Discovery 请求，并发送通告。如果收到优先级更高的通告，或收到来自主 IP 地址更高且优先级相等的路由器的通告，它会返回 backup 状态。当其 VRRP 接口被禁用时，它会发送优先级为 0 的通告，以便 backup 无需等待 master-down 定时器即可接管。

当父接口处于 down 状态或某个组成员发生故障时，RouterOS 会通过 `F` 标志报告额外的故障状态；在故障清除之前，该实例无法为虚拟地址转发流量。

主节点失效定时器为三个通告间隔加上一个取决于优先级的偏移时间。若备份节点收到通告间隔、认证方式或虚拟地址集不同的通告，则会丢弃该通告并记录原因。

### Owner

RFC 3768 和 RFC 5798 将所有者定义为接口地址即虚拟地址的路由器；其优先级为 255，并立即成为主节点。RouterOS 无法配置为所有者：`priority=255` 会被拒绝，并提示 `value of priority out of range (1..254)`，且虚拟地址必须是单独的地址（浮动虚拟地址或纯虚拟地址）。在每个成员上使用相同的浮动虚拟地址，并在每台路由器的 VRRP 接口上进行配置。

### Authentication

VRRPv2 支持 `none`、`simple`（明文密码）和 `ah`（带 HMAC-MD5 的 IP 认证头）。RFC 5798 已弃用 VRRPv3 的认证。VRRPv2 虚拟路由器的所有成员必须使用相同的认证方式和密码。

菜单及其参数的说明请参阅 [`/interface/vrrp`](./vrrp.md) CLI 参考。
