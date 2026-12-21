---
sidebar_key: "high-availability-solutions/user-guides/vrrp-configuration-examples"
sidebar_position: 2
title: "VRRP 配置示例"
description: "RouterOS 的基础 VRRP 配置示例：带共享网关的主备对、使用两个虚拟路由器的负载分担，以及不启用抢占的配对。"
tags:
  - 'vrrp'
source: https://manual.mikrotik.com/docs/high-availability-solutions/user-guides/vrrp-configuration-examples
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "VRRP 配置示例"
---

以下示例使用两台 RouterOS 路由器 R1 和 R2 配置冗余网关。示例使用 `ether5` 作为面向 LAN 的接口；请将其替换为连接到 LAN 的接口或网桥。两台路由器共享相同的 VRID、虚拟地址和通告间隔，并且运行同一版本的 RouterOS。

有关协议、虚拟 MAC 地址、主设备选举和抢占的详细信息，请参阅 [VRRP](/docs/high-availability-solutions/vrrp)。

## 基本设置 {#basic-setup}

只要 R1 可用，它就是主设备，并转发虚拟地址的所有流量。R2 是备用设备，保持空闲。如果 R1 发生故障，R2 会成为主设备并继续响应同一地址，因此主机的网关设置无需更改。

```mermaid
graph LR
    hosts["LAN hosts<br />gateway 192.168.1.1"] --> r1["<b>R1</b><br />192.168.1.10/24<br />priority 254<br />master"]
    hosts -.-> r2["<b>R2</b><br />192.168.1.20/24<br />priority 100<br />backup"]
```

### R1 配置 {#r1-configuration}

```ros
/ip/address/add address=192.168.1.10/24 interface=ether5
/interface/vrrp/add name=vrrp1 interface=ether5 vrid=49 priority=254
/ip/address/add address=192.168.1.1/32 interface=vrrp1
```

### R2 配置 {#r2-configuration}

```ros
/ip/address/add address=192.168.1.20/24 interface=ether5
/interface/vrrp/add name=vrrp1 interface=ether5 vrid=49
/ip/address/add address=192.168.1.1/32 interface=vrrp1
```

两台路由器的 VRID 相同，虚拟地址也相同。R1 的优先级更高，因此是 master。请在两台路由器上显式命名 VRRP 接口，使接口名称不依赖于自动分配的编号。

### 检查结果 {#check-the-result}

在 R1 上：

```ros
/interface/vrrp/print detail
Flags: R - RUNNING; M - MASTER
0 RM name="vrrp1" mtu=1500 mac-address=00:00:5E:00:01:31 arp=enabled
     arp-timeout=auto interface=ether5 group-authority="" vrid=49 priority=254
     interval=1s preemption-mode=yes authentication=none on-backup=""
     on-master="" on-fail="" version=3 v3-protocol=ipv4 v3-checksum-as-v2=no
     sync-connection-tracking=no connection-tracking-mode=passive-active
```

在 R2 上：

```ros
/interface/vrrp/print detail
Flags: B - BACKUP
0 B name="vrrp1" mtu=1500 mac-address=00:00:5E:00:01:31 arp=enabled
    arp-timeout=auto interface=ether5 group-authority="" vrid=49 priority=100
    interval=1s preemption-mode=yes authentication=none on-backup=""
    on-master="" on-fail="" version=3 v3-protocol=ipv4 v3-checksum-as-v2=no
    sync-connection-tracking=no connection-tracking-mode=passive-active
```

两台路由器上的虚拟 MAC 地址相同。master 使用该地址发送通告并应答针对 192.168.1.1 的 ARP 请求；backup 只进行监听。

要测试故障切换，请在 R1 上禁用 VRRP 接口（`/interface/vrrp/disable [find name=vrrp1]`），或断开其所在接口。被禁用的 master 会发送优先级为 0 的通告，因此 R2 会立即接管；而在接口断开后，R2 会在 master-down 定时器到期时成为 master：

在 R2 上：

```ros
/interface/vrrp/print
Flags: R - RUNNING; M - MASTER
Columns: NAME, INTERFACE, MAC-ADDRESS, VRID, PRIORITY, INTERVAL, VERSION, 
         V3-PROTOCOL, SYNC-CONNECTION-TRACKING
#    NAME   INTERFACE  MAC-ADDRESS        VRID  PRIORITY  IN  V  V3-P  SY
0 RM vrrp1  ether5     00:00:5E:00:01:31    49       100  1s  3  ipv4  no
```

再次启用 R1（`/interface/vrrp/enable [find name=vrrp1]`）或重新连接其接口。抢占默认启用，因此 R1 恢复为主角色，R2 变为备份。虚拟 MAC 地址不会改变，因此主机在其 ARP 表项中保留相同的网关地址，新的主设备会通告该地址。

## 负载分担 {#load-sharing}

在基本设置中，R2 虽然是备份路由器，但处于空闲状态。使用两个虚拟路由器时，每个路由器都可以成为一个地址的主路由器，同时作为另一个地址的备份，因此两台路由器都能转发流量，且互为备份。本示例替代基本设置；请先在两台路由器上删除其 VRRP 接口和地址。

![Load sharing with two virtual routers: in V1 (VRID 49) R1 is the master and R2 the backup, in V2 (VRID 77) R2 is the master and R1 the backup; clients on the LAN use 192.168.1.253 or 192.168.1.254 as their gateway.](/img/de347a67c254c189.webp)

在 V1 中，R1 是主路由器，R2 是备份路由器。在 V2 中，角色相反。如果一台路由器发生故障，另一台将接管两个虚拟地址。每台主机使用这两个地址之一作为默认网关：部分主机使用 192.168.1.253，其他主机使用 192.168.1.254。

### R1 配置 {#r1-configuration-1}

```ros
/ip/address/add address=192.168.1.1/24 interface=ether5
/interface/vrrp/add name=vrrp1 interface=ether5 vrid=49 priority=254
/interface/vrrp/add name=vrrp2 interface=ether5 vrid=77
/ip/address/add address=192.168.1.253/32 interface=vrrp1
/ip/address/add address=192.168.1.254/32 interface=vrrp2
```

### R2 配置 {#r2-configuration-1}

```ros
/ip/address/add address=192.168.1.2/24 interface=ether5
/interface/vrrp/add name=vrrp1 interface=ether5 vrid=49
/interface/vrrp/add name=vrrp2 interface=ether5 vrid=77 priority=254
/ip/address/add address=192.168.1.253/32 interface=vrrp1
/ip/address/add address=192.168.1.254/32 interface=vrrp2
```

两个虚拟地址都配置在两台路由器上。优先级使 R1 成为 VRID 49 的主路由器，R2 成为 VRID 77 的主路由器。

### 检查结果 {#check-the-result-1}

在 R1 上：

```ros
/interface/vrrp/print
Flags: R - RUNNING; M - MASTER, B - BACKUP
Columns: NAME, INTERFACE, MAC-ADDRESS, VRID, PRIORITY, INTERVAL, VERSION, 
         V3-PROTOCOL, SYNC-CONNECTION-TRACKING
#    NAME   INTERFACE  MAC-ADDRESS        VRID  PRIORITY  IN  V  V3-P  SY
0 RM vrrp1  ether5     00:00:5E:00:01:31    49       254  1s  3  ipv4  no
1  B vrrp2  ether5     00:00:5E:00:01:4D    77       100  1s  3  ipv4  no
```

在 R2 上：

```ros
/interface/vrrp/print
Flags: R - RUNNING; M - MASTER, B - BACKUP
Columns: NAME, INTERFACE, MAC-ADDRESS, VRID, PRIORITY, INTERVAL, VERSION, 
         V3-PROTOCOL, SYNC-CONNECTION-TRACKING
#    NAME   INTERFACE  MAC-ADDRESS        VRID  PRIORITY  IN  V  V3-P  SY
0  B vrrp1  ether5     00:00:5E:00:01:31    49       100  1s  3  ipv4  no
1 RM vrrp2  ether5     00:00:5E:00:01:4D    77       254  1s  3  ipv4  no
```

当两台路由器都可用时，发往 192.168.1.253 的流量使用 R1，发往 192.168.1.254 的流量使用 R2。

## 无抢占的 VRRP {#vrrp-without-preemption}

优先级更高的路由器在变为可用时会接管。这并不总是需要的，例如，当当前 master 应保持该角色直到其发生故障时。请在 VRRP 接口上禁用抢占：

```ros
/interface/vrrp/set [find] preemption-mode=no
```

在两台路由器上运行该命令，使行为不依赖于哪台路由器是 master。该命令会更改路由器上的所有 VRRP 接口。

完成基本设置后，R1 以 master 身份启动，R2 为 backup。禁用 R1 上的 VRRP 接口（`/interface/vrrp/disable [find name=vrrp1]`），R2 将成为 master。再次启用该接口（`/interface/vrrp/enable [find name=vrrp1]`），R1 会回到 backup 身份，而即使 R1 的优先级更高，R2 仍保持 master 角色：

在 R1 上：

```ros
/interface/vrrp/print
Flags: B - BACKUP
Columns: NAME, INTERFACE, MAC-ADDRESS, VRID, PRIORITY, INTERVAL, VERSION, 
         V3-PROTOCOL, SYNC-CONNECTION-TRACKING
#   NAME   INTERFACE  MAC-ADDRESS        VRID  PRIORITY  IN  V  V3-P  SY
0 B vrrp1  ether5     00:00:5E:00:01:31    49       254  1s  3  ipv4  no
```

在 R2 上：

```ros
/interface/vrrp/print
Flags: R - RUNNING; M - MASTER
Columns: NAME, INTERFACE, MAC-ADDRESS, VRID, PRIORITY, INTERVAL, VERSION, 
         V3-PROTOCOL, SYNC-CONNECTION-TRACKING
#    NAME   INTERFACE  MAC-ADDRESS        VRID  PRIORITY  IN  V  V3-P  SY
0 RM vrrp1  ether5     00:00:5E:00:01:31    49       100  1s  3  ipv4  no
```
