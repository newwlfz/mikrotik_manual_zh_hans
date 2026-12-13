---
title: "VRRP"
description: 'This page describes the Virtual Router Redundancy Protocol (VRRP) in MikroTik RouterOS, explaining how it provides router redundancy through IPv4/IPv6 multicast communication and prioritized election among routers. It covers VRRP configuration, virtual MAC address assignment, owner/master/backup roles, and emphasizes version compatibility and warning about deprecated authentication in VRRPv'
tags:
  - 'vrrp'
  - 'routing-redundancy'
source: https://manual.mikrotik.com/docs/7.24/high-availability-solutions/vrrp
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T15:59:39.321Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

## 摘要 {#summary}

本章介绍 RouterOS 中对虚拟路由器冗余协议（VRRP）的支持。

在较大的 LAN 中，通常使用动态路由协议（OSPF 或 RIP）；但是，有多种因素可能使动态路由协议变得不适用。一种替代方案是使用静态路由，但如果静态配置的第一跳发生故障，主机将无法与其他主机通信。

在 IPv6 网络中，主机通过接收邻居发现（ND）协议所使用的路由器通告来获知路由器。ND 已具备用于确定不可达路由器的内置机制。但是，检测不可达路由器最多可能需要 38 秒。可以更改参数以加快检测速度，但这会增加 ND 流量的开销，尤其是在主机数量众多时。VRRP 可在 3 秒内检测到不可达路由器，且不会带来额外的流量开销。

虚拟路由器冗余协议（VRRP）通过将多个路由器组合成一个称为*虚拟路由器*（VR）的逻辑组来提供解决方案。RouterOS 中的 VRRP 实现基于 VRRPv2 RFC 3768 和 VRRPv3 RFC 5798。

建议所有使用同一 VRID 实现 VRRP 的设备均使用相同版本的 RouterOS。

:::warning
根据 RFC，VRRP v3 的认证已弃用。
:::

## 协议概述 {#protocol-overview}

![](/img/0340e63898c1565e.webp)

VRRP 的用途是与所有关联到虚拟路由器 ID 的 VRRP 路由器通信，并通过它们之间按优先级进行的选举过程来支持路由器冗余。

所有消息收发均通过使用协议 112（VRRP）的 IPv4 或 IPv6 组播数据包完成。IPv4 数据包的目的地址为 *224.0.0.18*，IPv6 数据包的目的地址为 *FF02:0:0:0:0:0:0:12*。数据包的源地址始终是发送该数据包的接口的主 IP 地址。在 IPv6 网络中，源地址是接口的链路本地地址。

这些数据包始终以 TTL=255 发送，且不会被路由器转发。如果路由器因任何原因收到 TTL 更低的数据包，则该数据包将被丢弃。

每个 VR 节点均分配有一个 MAC 地址。该 MAC 地址用作 Master 发送的所有周期性消息的源地址。

虚拟路由器由 VRID 以及一组映射的 IPv4 或 IPv6 地址定义。主路由器称为所映射 IPv4/IPv6 地址的 **所有者**。对 IPv4 和 IPv6 使用相同 VRID 没有限制；不过，这将是两个不同的虚拟路由器。

只有 Master 路由器会发送周期性 Advertisement 报文，以尽量减少流量。只有当 Backup 具有更高优先级且未禁止抢占时，它才会尝试抢占 Master。

:::tip
属于同一 VR 的所有 VRRP 路由器必须配置相同的通告间隔。如果间隔不匹配，路由器将丢弃收到的通告报文。
:::

## 虚拟路由器（VR） {#virtual-router-vr}

虚拟路由器（VR）由一台 Owner 路由器以及一台或多台属于同一网络的 Backup 路由器组成。

VR 包括：

- 每台 VRRP 路由器上都配置 VRID。
- 每台路由器上都配置相同的虚拟 IP。
- 每台路由器上都配置 Owner 和 Backup。对于给定的 VR，只能有一个 Owner。

### 虚拟 MAC 地址 {#virtual-mac-address}

VRRP 会根据 VRRP 数据包的标准 MAC 前缀和 VRID 编号，自动为 VRRP 接口分配 MAC 地址。前五个八位组为 00:00:5E:00:01，最后一个八位组为所配置的 VRID。例如，如果虚拟路由器的 VRID 为 49，则虚拟 MAC 地址为 *00:00:5E:00:01:31*。

:::warning
虚拟 MAC 地址无法手动设置或编辑。
:::

### Owner

对于 VR，Owner 路由器是默认的 Master 路由器，并充当该 VR 中所有子网的 Owner。Owner 路由器上的优先级必须为最高值（255），且虚拟 IP 与真实 IP 相同（拥有该虚拟 IP 地址）。

:::warning
RouterOS 不能配置为 Owner。除非将非 RouterOS 设备设置为 Owner，否则纯虚拟 IP 配置是唯一有效的配置。
:::

### Master

VR 中的 Master 路由器充当其所配置网络的物理网关。Master 的选举由优先级值决定。Master 状态描述 Master 路由器的行为。在示例网络中，**R1** 是 Master 路由器。当 R1 不再可用时，R2 成为 Master。

### 备份 {#backup}

VR 必须至少包含一台 Backup 路由器。Backup 路由器必须配置为与该 VR 的 Master 相同的虚拟 IP。Backup 路由器的默认优先级为 100。当前 Master 路由器不可用时，优先级最高的 Backup 路由器将成为当前 Master。每当有更高优先级的路由器变为可用时，它就会切换为 Master。有时不需要这种行为。要覆盖此行为，应禁用抢占模式。

### 虚拟地址 {#virtual-address}

![](/img/8599472e34cd8357.webp)

与 VR 关联的虚拟 IP 必须一致，并在所有 VR 节点上设置。所有虚拟地址和真实地址都应属于同一网络。

:::warning
RouterOS 不能配置为 Owner。VRRP 地址与真实 IP 地址不应相同。
:::

如果 VR 的 Master 关联了多个 IP 地址，那么属于同一 VR 的 Backup 路由器也必须关联同一组虚拟 IP 地址。如果 Master 上的虚拟地址没有同时配置在 Backup 上，则说明存在配置错误，VRRP 通告数据包将被丢弃。

所有 Virtual Router 成员都可以配置为虚拟 IP 与物理 IP 不同。这种虚拟地址可称为浮动（floating）或纯虚拟 IP 地址。此设置的优点是为管理员提供了灵活性。由于虚拟 IP 地址不是任何一台参与路由器的真实地址，管理员无需重新配置虚拟路由器本身，即可更换这些物理路由器或其地址。

在 IPv6 网络中，第一个地址始终是与 VR 关联的链路本地地址。如果配置了多个 IPv6 地址，则它们会在链路本地地址之后添加到通告数据包中。

### IPv4 ARP

给定的 VR 的 Master 使用分配给该 VR 的 MAC 地址响应 ARP 请求。Master 发送的通告报文也使用该虚拟 MAC 地址作为源 MAC 地址。对于非虚拟 IP 地址的 ARP 请求，路由器使用系统 MAC 地址响应。Backup 路由器不响应针对虚拟 IP 的 ARP 请求。

### IPv6 ND

如你所知，在 IPv6 网络中，使用 Neighbor Discovery 协议代替 ARP。当路由器成为 Master 时，会针对与该虚拟路由器关联的每个 IPv6 地址发送带有 Router Flag 的未经请求的 ND Neighbor Advertisement。

## VRRP 状态机 {#vrrp-state-machine}

![](/img/2ab58b3889e511d8.webp)

从图中可以看出，每个 VRRP 节点可以处于以下三种状态之一：

- Init 状态
- Backup 状态
- Master 状态

### Init 状态 {#init-state}

该状态用于等待 Startup 事件。收到该事件后，执行以下操作：

- 如果 priority 为 255：
- \* 对于 IPv4，发送通告数据包并广播 ARP 请求。
- \* 对于 IPv6，为虚拟路由器关联的每个 IPv6 地址发送未经请求的 ND 邻居通告，并将目标地址设置为与 VR 关联的链路本地地址。
- \* 转换到 MASTER 状态。
- 否则转换到 BACKUP 状态。

### Backup 状态 {#backup-state}

处于 Backup 状态时：

- 在 IPv4 网络中，节点不响应 ARP 请求，也不为与 VR 关联的 IP 转发流量。
- 在 IPv6 网络中，节点不响应 ND Neighbor Solicitation 消息，也不为与 VR 关联的 IPv6 地址发送 ND Router Advertisement 消息。

路由器的主要任务是接收通告数据包，并检查 Master 节点是否可用。

备用路由器会在以下两种情况下自行切换到 Master 状态：

- 如果通告数据包中的优先级为 0。
- 当 Preemption\_Mode 设置为 yes，且 ADVERTISEMENT 中的 Priority 低于本地 Priority 时。

切换到 Master 状态后，该节点：

- 在 IPv4 中广播免费 ARP 请求。
- 在 IPv6 中，针对每个关联的 IPv6 地址发送未经请求的 ND 邻居通告。

在其他情况下，通告数据包将被丢弃。收到 shutdown 事件后，转换到 Init 状态。

:::warning
如果 Owner 路由器变为可用，将忽略抢占模式。
:::

### Master 状态 {#master-state}

设置 MASTER 状态后，节点将充当与 VR 关联的 IPv4/IPv6 地址的转发路由器。

在 IPv4 网络中，Master 节点会响应针对与 VR 关联的 IPv4 地址的 ARP 请求。在 IPv6 网络中，Master 节点会：

- 响应针对关联 IPv6 地址的 ND Neighbor Solicitation 消息。
- 为关联的 IPv6 地址发送 ND Router Advertisement。

如果 Master 节点收到通告数据包：

- 如果 priority 为 0，立即发送通告。
- 如果通告数据包中的 priority 大于节点的 priority，则切换到 backup 状态。
- 如果通告数据包中的 priority 等于节点的 priority，且发送方的主 IP 地址大于本地主 IP 地址，则切换到 backup 状态。
- 其他情况下忽略该通告。

收到 shutdown 事件后，发送 priority=0 的通告数据包，并转换到 Init 状态。

### 连接跟踪同步 {#connection-tracking-synchronization}

与其他高可用性功能类似，RouterOS v7 支持 VRRP 连接跟踪同步。

VRRP 连接跟踪同步要求 RouterOS [连接跟踪](/docs/firewall-and-quality-of-service/connection-tracking) 处于运行状态。默认情况下，连接跟踪以 `auto` 模式运行。如果 VRRP 设备不包含任何防火墙规则，则需要手动启用连接跟踪：

```ros
/ip/firewall/connection/tracking/set enabled=yes
```

要同步连接跟踪条目，请按如下方式配置设备：

```ros
/interface/vrrp/set vrrp1 sync-connection-tracking=yes
```

在日志部分验证配置：

```ros
16:14:06 vrrp,info vrrp1 now MASTER, master down timer
16:14:06 vrrp,info vrrp1 stop CONNTRACK
16:14:06 vrrp,info vrrp1 starting CONNTRACK MASTER
```

连接跟踪条目仅从 Master 设备同步到 Backup 设备。

当 `sync-connection-tracking` 和 `preemption-mode` 均启用，且具有更高 VRRP 优先级的路由器上线时，连接会先同步，之后该更高优先级的路由器才成为 VRRP master。

:::tip
如果在两台设备之间配置了多个 VRRP 接口，并且需要 `sync-connection-tracking=yes`，则该参数只能在一个 VRRP 接口上启用，最好是在指定为 `group-authority` 的那个接口上启用。
:::

## 配置 VRRP {#configuring-vrrp}

### IPv4

设置虚拟路由器非常简单，只需执行两个操作：创建 VRRP 接口并设置虚拟路由器的 IP 地址。

例如，在 ether1 上添加 VRRP，并将 VR 的地址设置为 192.168.1.1

```ros
/interface/vrrp/add name=vrrp1 interface=ether1
/ip/address/add address=192.168.1.2/24 interface=ether1
/ip/address/add address=192.168.1.1/32 interface=vrrp1
```

请注意，添加 VRRP 时仅指定了 'interface' 参数。它是唯一需要手动设置的参数。其他参数若未指定，将使用默认值：`vrid=1, priority=100` 和 `authentication=none`。

:::warning
如果 VRRP 上配置的地址与路由器任何其他接口上的地址位于同一子网，则 VRRP 接口上的地址必须使用 /32 子网掩码。
:::

要使 VRRP 正常运行，ether1 上需要配置正确的 IP 地址。在本例中，该地址为 192.168.1.2/24。

### IPv6

要使 VRRP 在 IPv6 网络中正常工作，必须启用若干附加选项：需要支持 v3，并且协议类型应设置为 IPv6：

```ros
/interface/vrrp/add name=vrrp1 interface=ether1 version=3 v3-protocol=ipv6
```

VRRP 接口设置完成后，现在即可添加全局地址并启用 ND 通告：

```ros
/ipv6/address/add address=FEC0:0:0:FFFF::1/64 advertise=yes interface=vrrp1
```

与 IPv4 的情况一样，无需额外的地址配置。IPv6 使用链路本地地址在节点之间通信。

## Parameters

VRRP 接口参数。

**子菜单：** `/interface/vrrp`

##### Writable settings

| Property | Description |
| :-- | :-- |
| **arp** (*disabled \| enabled \| proxy-arp \| reply-only*; Default: **enabled**) | ARP resolution protocol mode. |
| **arp-timeout**(*integer;* Default: **auto**) | How long the ARP record is kept in the ARP table after no packets are received from IP. Value `auto` equals the value of `arp-timeout` in IP/Settings, default is 3. |
| **authentication** (*ah \| none \| simple*; Default: **none**) | Authentication method to use for VRRP advertisement packets.<br/>- <code>none</code> - Use only in low-security networks, for example, two VRRP nodes on a LAN.<br/>- <code>ah</code> - IP Authentication Header. This algorithm provides strong protection against configuration errors, replay attacks, and packet corruption or modification. You should use it when you have limited control over the administration of nodes on a LAN. HMAC-MD5 is used.<br/>- <code>simple</code> - Uses a clear-text password. Protects against accidental misconfiguration of routers on a local network. |
| **comment** (*string*; Default: ) | Short description of the interface. |
| **connection-tracking-mode** (*active-active \| passive-active*; Default: **passive-active**) | Specifies the mode for connection tracking synchronization. This setting is relevant only when <code>sync-connection-tracking=yes</code> is enabled.<br/>- <code>passive-active</code> - Use this mode for traditional VRRP setups, where one master and one or more backup routers are used. In this mode, only the master device performs connection tracking synchronization by sending updates to the backup devices. Backup devices do not send connection tracking data.<br/>- <code>active-active</code> - Use this mode for setups with multiple VRRP groups to achieve load balancing. Each VRRP group has its own master, and these masters can reside on different physical devices. With <code>active-active</code> mode, all active masters can synchronize connection tracking data with each other. Each VRRP group in active-active mode must use a <strong>unique</strong><code>connection-tracking-port</code> value. Reusing the same port across multiple groups can cause a non-synchronized connection tracking table.<br/><br/><strong>Important:</strong> Using multiple VRRP groups with <code>passive-active</code> mode can lead to unsynchronized connection tracking tables because only one master handles synchronization, and the others do not exchange tracking data.<br/><br/>Example configuration:<br/><pre><code>R1<br/><code>/interface/vrrp</code><br/>add connection-tracking-mode=active-active connection-tracking-port=8275 interface=ether1 name=vrrp30 priority=100 sync-connection-tracking=yes vrid=1<br/>add connection-tracking-mode=active-active connection-tracking-port=8276 interface=ether1 name=vrrp40 priority=100 sync-connection-tracking=yes vrid=2<br/><br/>R2<br/><code>/interface/vrrp</code><br/>add connection-tracking-mode=active-active connection-tracking-port=8275 interface=ether1 name=vrrp30 priority=55 sync-connection-tracking=yes vrid=1<br/>add connection-tracking-mode=active-active connection-tracking-port=8276 interface=ether1 name=vrrp40 priority=155 sync-connection-tracking=yes vrid=2</code></pre> |
| **connection-tracking-port** (*integer;* Default: **8275**) | Specifies UDP port for connection tracking synchronization. This setting is only relevant when `sync-connection-tracking=yes` is enabled. |
| **group-authority** (*none \| self \| vrrp-interface;* Default: **none**) | Allows multiple VRRP interfaces to be grouped so they share the same VRRP state. Within a group, a single group authority interface is selected. It controls the state of the other group members and is the only interface that sends VRRP advertisements. When the group-authority VRRP interface transitions to the backup state, all group members also transition to the backup state. If a failure is detected on any group member, for example due to a link-down on its parent interface, all group members transition to the failure state.<br/>- <code>none</code> - The VRRP interface is not grouped and operates independently, with its own VRRP state machine.<br/>- <code>self</code> - The VRRP interface acts as the group authority. It controls the state machines of other grouped VRRP interfaces and is responsible for sending and receiving VRRP advertisements.<br/>- <code>vrrp-interface</code> - The VRRP interface is a group member. Its state machine follows the state of the specified VRRP interface.<br/><br/>For example, VRRP instances run on LAN and WAN networks with NAT between them. If one VRRP instance is Master and the other is Backup on the same device, the entire network malfunctions due to NAT failure. Grouping LAN and WAN VRRP interfaces ensures that both are either VRRP Master or Backup. In a VRRP group, VRRP advertisements are sent only by the group authority. In a typical WAN+LAN setup, you should use the LAN network as the group authority to keep VRRP control traffic in the internal network.<br/><pre><code><code>/interface/vrrp</code><br/>add name=vrrp-wan interface=sfp-sfpplus1 vrid=1 priority=100<br/>add name=vrrp-lan interface=bridge1 vrid=2 priority=100<br/>set [find] group-authority=vrrp-lan</code></pre> |
| **interface** (*string*; Default: ) | Interface name on which VRRP instance will be running. |
| **interval** (*time [10ms..4m15s]*; Default: **1s**) | The VRRP interval defines how often the VRRP master router sends Advertisement packets to backup routers. This interval directly determines the frequency at which backups receive keepalive information confirming that the master is operational.<br/>A shorter interval increases the rate of Advertisement packets, allowing faster detection of master failure, but also increases sensitivity to packet loss, processing delays, and timer inaccuracies. Longer intervals reduce control traffic and improve stability, at the cost of slower failover detection. The Master Down interval is derived from the configured VRRP interval and the router's priority, and is calculated to allow multiple missed Advertisements before triggering failover.<br/><br/><strong>Warning:</strong> Configuring VRRP intervals below 1 second can lead to unpredictable behavior and unintended master role changes. |
| **mtu** (*read-only*; Default: ) | Layer3 MTU size. Since RouterOS v7.7, the VRRP interface always uses slave interface MTU. |
| **name** (*string*; Default: ) | VRRP interface name. |
| **on-backup** (*string*; Default: ) | Script to execute when the node is switched to the backup state. |
| **on-master** (*string*; Default: ) | Script to execute when the node is switched to the master state. |
| **on-fail** (*string*; Default: ) | Script to execute when the node fails. |
| **password** (*string*; Default: ) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | Password required for authentication. Can be ignored if authentication is not used. |
| **preemption-mode** (*yes \| no*; Default: **yes**) | Whether the master node always has the priority. When set to 'no' the backup node will not be elected to be a master until the current master fails, even if the backup node has higher priority than the current master. This setting is ignored if the owner router becomes available. |
| **priority** (*integer: 1..254*; Default: **100**) | Priority of VRRP node used in Master election algorithm. A higher number means higher priority. '255' is reserved for the router that owns the VR IP and '0' is reserved for the Master router to indicate that it is releasing responsibility. |
| **remote-address** (*IPv4;* Default: ) | Specifies the remote address of the other VRRP router for connection tracking synchronization. If not set, the system autodetects the remote address through VRRP. The remote address is used only if <code>sync-connection-tracking=yes</code>. Explicitly setting a remote address has the following benefits:<br/>- Connection tracking synchronization starts faster because there is no need to wait for VRRP's initial message exchange to detect the remote address.<br/>- VRRP Master election is faster.<br/>- Connection tracking data can be sent through a different network interface, for example, a dedicated secure line between two routers.<br/>Sync connection tracking uses UDP port 8275. |
| **v3-checksum-as-v2** (*yes \| no*; Default: **no**) | Controls whether the VRRPv3 IPv4 checksum is calculated with or without the IPv4 pseudoheader.<br/>Different vendors interpret RFC 5798 section 5.2.8 differently regarding the pseudoheader in IPv4 checksum calculation. Linux-based implementations (including FRR) include the pseudoheader for both IPv4 and IPv6, while Cisco includes it only for IPv6.<br/>- <code>no</code> (default) - Include the IPv4 pseudoheader in the checksum calculation. Compatible with other Linux-based VRRPv3 implementations.<br/>- <code>yes</code> - Exclude the IPv4 pseudoheader from the checksum calculation. Use this setting for compatibility with Cisco and other vendors that do not include the pseudoheader for IPv4.<br/><br/>This setting applies only to VRRPv3 with IPv4. It has no effect on VRRPv3 IPv6 or VRRPv2.<br/><br/><strong>Important:</strong> All VRRP routers in the same Virtual Router must use the same value for this setting. Mismatched values will cause "bad checksum" errors and VRRP advertisement packets will be discarded. |
| **v3-protocol** (*ipv4 \| ipv6*; Default: **ipv4**) | A protocol that will be used by VRRPv3. Valid only if the **version** is 3. |
| **version** (*integer [2, 3]*; Default: **3**) | Which VRRP version to use. |
| **vrid** (*integer: 1..255*; Default: **1**) | Virtual Router identifier. Each Virtual router must have a unique id number. |
| **sync-connection-tracking**(*string*; Default: **no**) | Synchronize connection tracking entries from Master to Backup device. The VRRP connection tracking synchronization requires that RouterOS [connection tracking](/docs/firewall-and-quality-of-service/connection-tracking) is running. |

##### Read-only flags

| Property | Description |
| :-- | :-- |
| **backup** | The VRRP interface is in the backup state. |
| **disabled** | The VRRP interface is disabled by the user. |
| **failure** | The VRRP interface is in the failure state, for example due to a link-down on its parent interface. |
| **grp-authority** | The VRRP interface is `group-authority`. It controls the state of the other group members and is the only interface that sends VRRP advertisements. |
| **grp-member** | The VRRP interface is a group member. Its state machine follows the state of the specified `group-authority` interface. |
| **invalid** | The VRRP interface is in the invalid state, for example due to a configuration error. |
| **master** | The VRRP interface is in the master state. |
