---
title: "故障转移（WAN 备份）"
description: "本页介绍如何在 MikroTik RouterOS 中使用递归路由为 WAN 连接配置故障切换，并详细说明基础监控配置与改进监控配置的设置步骤，以实现可靠的链路切换。"
tags:
  - 'failover'
source: https://manual.mikrotik.com/docs/7.24/high-availability-solutions/load-balancing/failover-wan-backup
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "故障转移（WAN 备份）"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

## 简介 {#introduction}

本文介绍一种使用递归路由和路由作用域（scope）的高级故障转移方法。当某条路由（静态或动态学习到的）的下一跳未与本地路由器直连时，就会发生递归路由。因此，有必要限制可用于查找直接下一跳的路由集合。例如，RIP 或 OSPF 路由的下一跳值应当是可直接到达的，所以只应使用直连路由来查找。这可通过 scope 和 target-scope 属性实现。

## 配置概览 {#setup-overview}

假设网关有两条公网上行链路（“ISP1”、“ISP2”）。第一条上行链路应作为首选，第二条则作为备份。

然后将流量分为两部分进行标记，一部分命名为“ISP1”，另一部分命名为“ISP2”，分别经由 ether1 和 ether2 转发。在此配置中，需要监控两台主机：Host1 和 Host2。将使用 IP 为 8.8.8.8（Host1）和 8.8.4.4（Host2）的 Google DNS 服务器，但并非必须使用这些特定地址。

![failover.png](/img/e885236b5be34b63.webp)

## 配置 {#configuration}

### 基本故障转移 {#basic-failover}

配置故障转移之前，必须对经过两条上行链路的 LAN 流量执行 masquerade。这样，本地网络中的设备即可通过任一连接访问互联网：

```ros
/ip/firewall/nat
add chain=srcnat action=masquerade out-interface=ether1
add chain=srcnat action=masquerade out-interface=ether2
```

接下来，需要在互联网上定义两台可达主机，以监控每条上行链路的状态。这些主机应稳定可靠，并能响应 ICMP 请求。本例使用 Google 的 DNS 服务器（8.8.8.8 和 8.8.4.4）：

```ros
/ip/route 
add dst-address=8.8.8.8 scope=10 gateway=10.111.0.1
add dst-address=8.8.4.4 scope=10 gateway=10.112.0.1
```

最后，添加默认路由，该路由将通过两台测试主机递归解析。ISP1 连接作为主链路（配置较小的 distance 值）：

```ros
/ip/route/
add distance=1 gateway=8.8.8.8 target-scope=11 check-gateway=ping
add distance=2 gateway=8.8.4.4 target-scope=11 check-gateway=ping
```

此配置确保在主上行链路不可用时，流量自动切换到备用连接。

### 提升检测可靠性 {#improve-detection-reliability}

目前，链路可达性监控仅依赖单个主机。尽管 Google 服务极少不可用，但仍可在每条链路上添加第二个监控主机以提升可靠性。

```ros
/ip/route
add dst-address=208.67.222.222 gateway=10.111.0.1 scope=10
add dst-address=208.67.220.220 gateway=10.112.0.1 scope=10

add distance=1 gateway=208.67.222.222 target-scope=11 check-gateway=ping
add distance=2 gateway=208.67.220.220 target-scope=11 check-gateway=ping
```

此配置创建一条 ECMP 默认路由。若只有一个网关不可达，第一条链路上的默认路由仍保持活动。只有当所有网关主机均不可达时，才会完全切换到第二条链路。
