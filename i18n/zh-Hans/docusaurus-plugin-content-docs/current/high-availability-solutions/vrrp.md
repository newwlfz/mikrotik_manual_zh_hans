---
sidebar_key: "high-availability-solutions/vrrp"
sidebar_position: 5
title: "VRRP"
description: 'VRRP provides a redundant default gateway by combining RouterOS routers into a virtual router. The page covers the protocol, virtual MAC addresses, master election and preemption, IPv4 and IPv6 configuration, connection tracking synchronization, group authority, and troubleshooting.'
tags:
  - 'vrrp'
  - 'routing-redundancy'
source: https://manual.mikrotik.com/docs/high-availability-solutions/vrrp
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T07:16:23.503Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

VRRP（Virtual Router Redundancy Protocol）为 LAN 提供冗余的默认网关。两台或更多路由器组成一个虚拟路由器，共享同一个虚拟 IP 地址和虚拟 MAC 地址。其中一台路由器为主路由器，负责转发发往该地址的流量；其余路由器为备份路由器，在主路由器故障时接管。主机始终使用同一个网关地址，因此其配置无需更改。RouterOS 实现 VRRPv2（RFC 3768）和 VRRPv3（RFC 5798）；VRRPv3 支持 IPv4 和 IPv6。

静态配置的第一跳是单点故障：如果该路由器停止运行，主机将失去连接，直到重新配置其网关。OSPF 或 RIP 等动态路由协议可提供另一条路径，但会增加小型网络可能并不需要的复杂性。在 IPv6 中，邻居发现（Neighbor Discovery）只有在多次未收到通告后才能检测到不可达路由器，这可能耗时数十秒。VRRP 可在几秒内检测到主路由器故障，且不会为每台主机增加流量。

:::note
共享同一 VRID 的所有路由器应使用相同的 RouterOS 版本。
:::

配置示例请参阅 [VRRP 配置示例](/docs/high-availability-solutions/user-guides/vrrp-configuration-examples)。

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

The current master's `preemption-mode` setting decides whether it gives up the role to a router with
a higher priority that appears later:

- `yes` (default) - The master yields, and the higher-priority router becomes master.
- `no` - The master keeps the role until it fails, even when a higher-priority router is available.

The setting on a backup does not change this decision. Set the same value on all members so the
result does not depend on which router is master.

## Configuration

### IPv4

Create the VRRP interface on the LAN-facing interface, add the router's real address to that
interface, and add the shared virtual address to the VRRP interface:

```ros
/interface/vrrp/add name=vrrp1 interface=ether5
/ip/address/add address=192.168.1.2/24 interface=ether5
/ip/address/add address=192.168.1.1/32 interface=vrrp1
```

Only the `interface` argument is required. The other settings take their defaults: `vrid=1`,
`priority=100`, `interval=1s` and `authentication=none`. Name the interface explicitly, because
RouterOS does not reuse automatically assigned names after an interface is deleted.

The real address on the parent interface is required; without it, the VRRP interface stays invalid
with the status comment `No IPv4 address!`. The virtual address needs a `/32` netmask when it belongs
to the same subnet as an address on another interface of the router.

:::note
With strict reverse path filtering (`rp-filter=strict`), traffic sent to the virtual address can be
dropped: packets arrive on the parent interface, but the route to the virtual address points at the
VRRP interface. Set `rp-filter=loose` on routers that must reach the virtual address.
:::

Configure the second router the same way with its own real address, the same VRID and the same
virtual address. The [configuration examples](/docs/high-availability-solutions/user-guides/vrrp-configuration-examples) show both
routers and the failover test. Set the virtual address as the default gateway on the LAN hosts, for
example with the `gateway` setting of the DHCP server, not the real address of either router.

Check the state:

```ros
/interface/vrrp/print
Flags: R - RUNNING; M - MASTER
Columns: NAME, INTERFACE, MAC-ADDRESS, VRID, PRIORITY, INTERVAL, VERSION, 
         V3-PROTOCOL, SYNC-CONNECTION-TRACKING
#    NAME   INTERFACE  MAC-ADDRESS        VRID  PRIORITY  IN  V  V3-P  SY
0 RM vrrp1  ether5     00:00:5E:00:01:01     1       100  1s  3  ipv4  no
```

The `M` flag marks the master, `B` the backup and `F` the failure state. An instance that cannot
start shows `I` (invalid) and the reason as a status comment, for example `No IPv4 address!`.

### IPv6

VRRPv3 is required for IPv6. Create the interface with `v3-protocol=ipv6` and add a global address
with `advertise=yes`:

```ros
/interface/vrrp/add name=vrrp6 interface=ether5 vrid=6 v3-protocol=ipv6
/ipv6/address/add address=fd00:1::1/64 advertise=yes interface=vrrp6
```

The VRRP interface receives a link-local address automatically and uses it for advertisements. With
`advertise=yes`, the master advertises the prefix in Router Advertisements. The IPv6 virtual router is
independent of an IPv4 one on the same interface and needs its own VRID.

## Connection tracking synchronization

Connection tracking synchronization copies connection tracking entries from the master to the
backup, so established connections can continue after a failover. The log and the status refer to it
as CTSYNC. It requires connection tracking on both routers. Connection tracking is in `auto` mode by
default, which disables it until a firewall rule needs it; enable it explicitly when the routers have
no such rule:

```ros
/ip/firewall/connection/tracking/set enabled=yes
```

Enable synchronization on both routers of the pair:

```ros
/interface/vrrp/set [find name=vrrp1] sync-connection-tracking=yes
```

The routers exchange synchronization data over UDP port 8275. If the firewall filters traffic between
the routers, allow this port in the input chain on both of them.

The log shows the synchronization state, for example on the master:

```text
2026-11-13 14:52:10 vrrp,info vrrp1 now MASTER, master down timer
2026-11-13 14:52:10 vrrp,info vrrp1 stop CTSYNC
2026-11-13 14:52:10 vrrp,info vrrp1 starting CTSYNC MASTER
2026-11-13 14:52:10 vrrp,info Obtaining CTSYNC Backup IP address...
2026-11-13 14:52:11 vrrp,info Waiting for CTSYNC Backup...
2026-11-13 14:52:11 vrrp,info CTSYNC Backup ready
2026-11-13 14:52:11 vrrp,info Initial CTSYNC complete
```

In the default `passive-active` mode, only the master sends connection tracking data. Use
`active-active` mode when several VRRP groups spread the master role across routers; every group then
needs its own `connection-tracking-port`. See the [`/interface/vrrp`](/docs/high-availability-solutions/vrrp)
CLI reference for the synchronization arguments.

## Group authority

Several VRRP interfaces on the same router can be grouped so that they share one state. This matters
when the router performs NAT between two interfaces: if the LAN instance is master and the WAN
instance is backup, the router forwards traffic for one interface but not the other, and NAT fails.
In a group, all members share one state, so they are master or backup together.

One interface is the group authority. It controls the state of the other members and is the only
interface that sends advertisements. A group member follows the authority. A failure on any member,
for example a link-down on its parent interface, moves the whole group to the failure state.

Create the group from the interfaces and their addresses:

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

Use the LAN interface as the authority so that VRRP control traffic stays in the internal network.
Every member needs a real address on its parent interface and a virtual address; otherwise it stays
invalid with the status comment `No IPv4 address!`, and a member whose authority is not ready shows
`VRRP Group is not ready!`.

## Hardware offloading

A master VRRP instance is hardware-offloaded when L3 hardware offloading is enabled. The switch then
routes frames addressed to the virtual MAC address. The source MAC address of the routed traffic
stays the parent interface MAC address, not the virtual MAC address. The instance reports the
read-only `hw-offloaded` property as the `H` flag in `/interface/vrrp/print`.

Offloading is removed when the instance is not master or when L3 hardware offloading is disabled.
VRRP hardware offloading is not available on every switch that supports L3 hardware offloading. See
[L3 Hardware Offloading](/docs/bridging-and-switching/l3-hardware-offloading) for the configuration and
the list of supported devices.

## Troubleshooting

### All routers are master

Members that cannot hear each other all become master. Check that both routers use the same VRID,
version, `v3-protocol`, virtual addresses and advertisement interval. The log shows why an
advertisement was rejected:

- `misconfigured interval (1 != 2)` - The advertisement intervals differ.
- `misconfigured authentication type` or `simple authentication failed` - VRRPv2 authentication does
  not match.
- `bad checksum` - The `v3-checksum-as-v2` setting differs between the routers.
- `misconfigured IP addresses [192.168.1.253](/docs/high-availability-solutions/my) != [192.168.1.1](/docs/high-availability-solutions/received)` - The virtual address
  sets differ.

A firewall that drops IP protocol 112 also prevents the routers from hearing each other. Allow VRRP
in the input chain on both routers.

### The VRRP interface is invalid

An `I` flag means that the instance cannot run. The status comment gives the reason:

- `No IPv4 address!` - The parent interface has no address, or the VRRP interface has no virtual
  address.
- `VRRP Group is not ready!` - The group authority is not ready.

### A backup does not take over

Check that the backup has the same virtual address and VRID and that its parent interface is up.
When the master is still reachable, a backup with a lower priority stays backup; if the priorities
are equal, the router with the lower primary IP address stays backup. Only a higher priority, or an
equal priority with a higher primary IP address, triggers preemption. If the master's
`preemption-mode` is `no`, it also keeps the role after a higher-priority router returns.

### Connection tracking synchronization does not start

Check that `sync-connection-tracking` is enabled on both routers and that connection tracking is
enabled; otherwise the VRRP interface shows the status comment `Connection tracking inactive!` and
nothing is synchronized. Allow UDP port 8275 between the routers. If the synchronization data must
use a different path than the VRRP advertisements, set `remote-address` to the other router's
address.

### No traffic after a failover

Confirm that the backup became master and has the virtual address configured. Check the ARP or
Neighbor Discovery entry for the virtual address on a host: it must resolve to the virtual MAC
address, not to the MAC address of a physical interface.

## Technical details

### Router states

```mermaid
stateDiagram-v2
    direction LR
    Init --> Backup: instance starts
    Backup --> Master: master down, priority 0 or preemption
    Master --> Backup: higher priority advertisement
    Backup --> Init: shutdown
    Master --> Init: shutdown
```

The protocol defines three states:

- **Init** - The instance is waiting to start. RouterOS instances do not use the owner startup path,
  because priority 255 is rejected.
- **Backup** - The instance listens for advertisements and does not forward traffic for the virtual
  addresses. It becomes master when the master-down timer expires, when it receives an advertisement
  with priority 0, or when preemption applies and its own priority is higher.
- **Master** - The instance forwards traffic for the virtual addresses, answers ARP and Neighbor
  Discovery requests, and sends advertisements. If it receives an advertisement with a higher
  priority, or with an equal priority from a router with a higher primary IP address, it returns to
  the backup state. When its VRRP interface is disabled, it sends an advertisement with priority 0,
  so the backups take over without waiting for the master-down timer.

RouterOS reports an additional failure state with the `F` flag when the parent interface is down or a
group member has failed; the instance cannot forward traffic for the virtual addresses until the
failure clears.

The master-down timer is three advertisement intervals plus a priority-dependent skew. A backup that
receives an advertisement with a differing interval, authentication or virtual address set discards
it and logs the reason.

### Owner

RFC 3768 and RFC 5798 define an owner as the router whose interface address is the virtual address;
it has priority 255 and becomes master immediately. RouterOS cannot be configured as an owner:
`priority=255` is rejected with `value of priority out of range (1..254)`, and the virtual address
must be a separate address (a floating or pure virtual address). Use the same floating virtual
address on every member, and configure it on the VRRP interface on each router.

### Authentication

VRRPv2 supports `none`, `simple` (a cleartext password) and `ah` (IP Authentication Header with
HMAC-MD5). RFC 5798 deprecates authentication for VRRPv3. All members of a VRRPv2 virtual router
must use the same authentication method and password.

The menu and its arguments are described in the
[`/interface/vrrp`](/docs/high-availability-solutions/vrrp) CLI reference.
