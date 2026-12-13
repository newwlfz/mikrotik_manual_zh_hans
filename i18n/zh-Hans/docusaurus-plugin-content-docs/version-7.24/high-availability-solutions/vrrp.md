---
title: "VRRP"
description: "本页介绍 MikroTik RouterOS 中的虚拟路由冗余协议（VRRP），说明其如何通过 IPv4/IPv6 组播通信在路由器之间进行优先级选举，从而实现路由器冗余。内容涵盖 VRRP 配置、虚拟 MAC 地址分配以及 owner/master/backup 角色，并着重强调了版本兼容性，同时提醒 VRRPv 中的认证方式已被弃用。"
tags:
  - 'vrrp'
  - 'routing-redundancy'
source: https://manual.mikrotik.com/docs/7.24/high-availability-solutions/vrrp
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T16:30:16.705Z"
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

##### 可写设置 {#writable-settings}

| 属性 | 说明 |
| :-- | :-- |
| **arp**（*disabled \| enabled \| proxy-arp \| reply-only*；默认值：**enabled**） | ARP 解析协议模式。 |
| **arp-timeout**（*integer；*默认值：**auto**） | 当不再从 IP 收到数据包后，ARP 记录在 ARP 表中保留的时长。值 `auto` 等于 IP/Settings 中 `arp-timeout` 的值，默认为 3。 |
| **authentication**（*ah \| none \| simple*；默认值：**none**） | 用于 VRRP 通告数据包的身份验证方式。<br/>- <code>none</code> - 仅用于低安全性网络，例如同一局域网中的两个 VRRP 节点。<br/>- <code>ah</code> - IP 认证头。此算法可有效防止配置错误、重放攻击以及数据包损坏或被篡改。当你对局域网中各节点的管理权限有限时，应使用它。使用 HMAC-MD5。<br/>- <code>simple</code> - 使用明文密码。可防止本地网络中路由器因误配置而出错。 |
| **comment**（*string*；默认值：） | 接口的简短说明。 |
| **connection-tracking-mode**（*active-active \| passive-active*；默认值：**passive-active**） | 指定连接跟踪同步的模式。仅在启用 <code>sync-connection-tracking=yes</code> 时该设置才有意义。<br/>- <code>passive-active</code> - 此模式适用于传统的 VRRP 部署，即一台 master 和一台或多台 backup 路由器。在此模式下，仅 master 设备执行连接跟踪同步，向 backup 设备发送更新。backup 设备不发送连接跟踪数据。<br/>- <code>active-active</code> - 此模式适用于包含多个 VRRP 组以实现负载均衡的部署。每个 VRRP 组都有自己的 master，这些 master 可以位于不同的物理设备上。在 <code>active-active</code> 模式下，所有活动 master 可以相互同步连接跟踪数据。active-active 模式下的每个 VRRP 组必须使用<strong>唯一的</strong> <code>connection-tracking-port</code> 值。在多个组中重复使用同一端口可能导致连接跟踪表不同步。<br/><br/><strong>重要：</strong>在 <code>passive-active</code> 模式下使用多个 VRRP 组可能导致连接跟踪表不同步，因为只有一台 master 负责同步，其他 master 不交换跟踪数据。<br/><br/>配置示例：<br/><pre><code>R1<br/><code>/interface/vrrp</code><br/>add connection-tracking-mode=active-active connection-tracking-port=8275 interface=ether1 name=vrrp30 priority=100 sync-connection-tracking=yes vrid=1<br/>add connection-tracking-mode=active-active connection-tracking-port=8276 interface=ether1 name=vrrp40 priority=100 sync-connection-tracking=yes vrid=2<br/><br/>R2<br/><code>/interface/vrrp</code><br/>add connection-tracking-mode=active-active connection-tracking-port=8275 interface=ether1 name=vrrp30 priority=55 sync-connection-tracking=yes vrid=1<br/>add connection-tracking-mode=active-active connection-tracking-port=8276 interface=ether1 name=vrrp40 priority=155 sync-connection-tracking=yes vrid=2</code></pre> |
| **connection-tracking-port**（*integer；*默认值：**8275**） | 指定用于连接跟踪同步的 UDP 端口。仅在启用 `sync-connection-tracking=yes` 时该设置才有意义。 |
| **group-authority**（*none \| self \| vrrp-interface；*默认值：**none**） | 允许将多个 VRRP 接口组成一组，使它们共享相同的 VRRP 状态。组内会选出一个 group authority 接口，由它控制其他组成员的状态，并且是唯一发送 VRRP 通告的接口。当 group-authority VRRP 接口转为 backup 状态时，所有组成员也会转为 backup 状态。如果检测到任何组成员发生故障，例如其父接口链路断开，则所有组成员都会转为 failure 状态。<br/>- <code>none</code> - 该 VRRP 接口不加入组，独立运行，拥有自己的 VRRP 状态机。<br/>- <code>self</code> - 该 VRRP 接口充当 group authority。它控制其他已分组 VRRP 接口的状态机，并负责发送和接收 VRRP 通告。<br/>- <code>vrrp-interface</code> - 该 VRRP 接口是组成员。其状态机跟随指定的 VRRP 接口状态。<br/><br/>例如，VRRP 实例分别运行在 LAN 和 WAN 网络上，两者之间配有 NAT。如果同一设备上一个 VRRP 实例为 Master，另一个为 Backup，则 NAT 故障会导致整个网络异常。将 LAN 和 WAN 的 VRRP 接口分组可确保两者同为 VRRP Master 或 Backup。在 VRRP 组中，只有 group authority 发送 VRRP 通告。在典型的 WAN+LAN 部署中，应将 LAN 网络设为 group authority，以便 VRRP 控制流量保留在内部网络中。<br/><pre><code><code>/interface/vrrp</code><br/>add name=vrrp-wan interface=sfp-sfpplus1 vrid=1 priority=100<br/>add name=vrrp-lan interface=bridge1 vrid=2 priority=100<br/>set [find] group-authority=vrrp-lan</code></pre> |
| **interface**（*string*；默认值：） | VRRP 实例运行所在的接口名称。 |
| **interval**（*time [10ms..4m15s]*；默认值：**1s**） | VRRP 间隔定义 VRRP master 路由器向 backup 路由器发送通告数据包的频率。该间隔直接决定 backup 接收保活信息的频率，这些信息用于确认 master 仍在正常工作。<br/>间隔越短，通告数据包的发送频率越高，可更快检测到 master 故障，但对丢包、处理延迟和定时器误差也更敏感。间隔越长，控制流量越少、稳定性越好，但故障切换检测更慢。Master Down 间隔由配置的 VRRP 间隔和路由器优先级推导得出，其计算方式允许在触发故障切换前错过多个通告。<br/><br/><strong>警告：</strong>将 VRRP 间隔配置为小于 1 秒可能导致不可预期的行为以及非预期的 master 角色切换。 |
| **mtu**（*read-only*；默认值：） | 三层 MTU 大小。自 RouterOS v7.7 起，VRRP 接口始终使用从接口的 MTU。 |
| **name**（*string*；默认值：） | VRRP 接口名称。 |
| **on-backup**（*string*；默认值：） | 节点切换为 backup 状态时执行的脚本。 |
| **on-master**（*string*；默认值：） | 节点切换为 master 状态时执行的脚本。 |
| **on-fail**（*string*；默认值：） | 节点发生故障时执行的脚本。 |
| **password**（*string*；默认值：）*[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 身份验证所需的密码。如果不使用身份验证，可以忽略。 |
| **preemption-mode**（*yes \| no*；默认值：**yes**） | 决定 master 节点是否始终拥有优先级。设为“no”时，即使 backup 节点的优先级高于当前 master，也不会被选为 master，直到当前 master 发生故障。如果 owner 路由器重新可用，该设置将被忽略。 |
| **priority**（*integer: 1..254*；默认值：**100**） | VRRP 节点在 Master 选举算法中使用的优先级。数值越大优先级越高。“255”保留给拥有 VR IP 的路由器，“0”保留给 Master 路由器，表示其正在放弃职责。 |
| **remote-address**（*IPv4；*默认值：） | 指定用于连接跟踪同步的另一台 VRRP 路由器的远端地址。如果未设置，系统会通过 VRRP 自动探测远端地址。仅在 <code>sync-connection-tracking=yes</code> 时使用远端地址。显式设置远端地址有以下好处：<br/>- 连接跟踪同步启动更快，因为无需等待 VRRP 的初始消息交换来探测远端地址。<br/>- VRRP Master 选举更快。<br/>- 连接跟踪数据可以通过不同的网络接口发送，例如两台路由器之间的专用安全线路。<br/>同步连接跟踪使用 UDP 端口 8275。 |
| **v3-checksum-as-v2**（*yes \| no*；默认值：**no**） | 控制 VRRPv3 IPv4 校验和的计算是否包含 IPv4 伪首部。<br/>不同厂商对 RFC 5798 第 5.2.8 节中 IPv4 校验和计算是否包含伪首部的理解不同。基于 Linux 的实现（包括 FRR）对 IPv4 和 IPv6 都包含伪首部，而 Cisco 仅对 IPv6 包含。<br/>- <code>no</code>（默认）- 校验和计算中包含 IPv4 伪首部。与其他基于 Linux 的 VRRPv3 实现兼容。<br/>- <code>yes</code> - 校验和计算中排除 IPv4 伪首部。若需与 Cisco 及其他对 IPv4 不包含伪首部的厂商兼容，请使用此设置。<br/><br/>该设置仅适用于使用 IPv4 的 VRRPv3，对 VRRPv3 IPv6 或 VRRPv2 无影响。<br/><br/><strong>重要：</strong>同一虚拟路由器中的所有 VRRP 路由器必须对该设置使用相同的值。值不一致会导致“bad checksum”错误，VRRP 通告数据包将被丢弃。 |
| **v3-protocol**（*ipv4 \| ipv6*；默认值：**ipv4**） | VRRPv3 将使用的协议。仅在 **version** 为 3 时有效。 |
| **version**（*integer [2, 3]*；默认值：**3**） | 要使用的 VRRP 版本。 |
| **vrid**（*integer: 1..255*；默认值：**1**） | 虚拟路由器标识符。每个虚拟路由器都必须有唯一的 ID 号。 |
| **sync-connection-tracking**（*string*；默认值：**no**） | 将连接跟踪条目从 Master 同步到 Backup 设备。VRRP 连接跟踪同步要求 RouterOS 的[连接跟踪](/docs/firewall-and-quality-of-service/connection-tracking)正在运行。 |

##### 只读标志 {#read-only-flags}

| 属性 | 说明 |
| :-- | :-- |
| **backup** | VRRP 接口处于 backup 状态。 |
| **disabled** | VRRP 接口已被用户禁用。 |
| **failure** | VRRP 接口处于 failure 状态，例如其父接口链路断开。 |
| **grp-authority** | VRRP 接口为 `group-authority`。它控制其他组成员的状态，并且是唯一发送 VRRP 通告的接口。 |
| **grp-member** | VRRP 接口为组成员。其状态机跟随指定的 `group-authority` 接口状态。 |
| **invalid** | VRRP 接口处于 invalid 状态，例如由于配置错误。 |
| **master** | VRRP 接口处于 master 状态。 |
