---
title: "ZeroTier"
description: 'ZeroTier is a network virtualization engine for MikroTik RouterOS that enables secure, cross-network device connectivity via Ethernet virtualization and cryptographic peer-to-peer networks. It supports gaming, LAN access, NAT traversal, and remote Pi-Hole management while requiring proper UDP port configuration, NAT type selection, and minimal NAT layers for reliable connections.'
tags:
  - 'zerotier'
  - 'ipv6'
source: https://manual.mikrotik.com/docs/7.24/virtual-private-networks/zerotier
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T03:30:40.001Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

[ZeroTier](https://docs.zerotier.com/) 网络虚拟机管理程序是一个自包含的网络虚拟化引擎，它在加密安全的全球点对点网络之上实现了类似 VXLAN 的以太网虚拟化层。它提供与企业级 SDN 交换机相当的高级网络虚拟化和管理能力，并且可跨越局域网和广域网，连接几乎任何类型的应用或设备。

MikroTik 已将 ZeroTier 作为面向 **ARM/ARM64** 架构的独立软件包，添加到 RouterOS v7.1rc2 中。

### 那么，我可以用它做什么？ {#wait-so-what-can-i-use-it-for}

- 在家中托管游戏服务器（适用于仅限 LAN 的游戏），或直接与朋友组织一场 LAN 聚会。
- 直接访问位于 NAT 后的 LAN 设备。
- 无需向互联网开放端口，即可通过 SSH 访问 LAN 设备。
- 通过互联网随时随地使用本地 Pi-Hole 环境。

:::info
Important

device-mode 可能会阻止 ZeroTier 功能。配置 ZeroTier 之前，请确保已在 system/device-mode 中启用该功能。([更多信息](/docs/system-information-and-utilities/device-mode)
:::

### 视频教程 {#video-tutorial}

- [ZeroTier](https://youtu.be/60uIlyF8Z5s)

## 所需网络配置 {#required-network-configuration}

### ZeroTier 使用哪些端口？ {#what-ports-does-zerotier-use}

它在 3 个 UDP 端口上监听：

- 9993 - 默认端口
- 一个随机高位端口，根据你的 ZeroTier 地址生成
- 一个随机高位端口，用于 UPnP/NAT-PMP 映射

这意味着你的 *对等节点* 可能在任意端口上监听。要与它们直接通信，你必须能够向它们的任意端口发送数据。

### 推荐的本地网络和互联网网关配置 {#recommended-local-network-and-internet-gateway-configuration}

以下 ZeroTier 推荐准则与绝大多数使用普通网关和接入点的典型部署情况相符：

- 不要限制出站 UDP 流量。
- 在网络中支持 UPnP 或 NAT-PMP，可让 ZeroTier 端点映射外部端口并完全免去 NAT 穿透，从而大幅提升性能。
- 推荐使用 IPv6；若直连链路两端均支持，可大幅提升直连可靠性。若已启用 IPv6，应在不使用 NAT 的情况下部署（IPv6 完全不需要 NAT，NAT 只会增加复杂性），并配置允许双向 UDP 会话的有状态防火墙。
- 不要使用“对称型”NAT。请使用“全锥型”或“端口受限锥型”NAT。对称型 NAT 对点对点流量极不友好，会降低 VoIP、视频通话、游戏、WebRTC 以及 ZeroTier 等众多其他协议的性能。
- ZeroTier 端点与互联网之间最多只应存在一层 NAT。多层 NAT 会因不同层级的状态与行为相互干扰而导致连接不稳定。**不要使用双重 NAT。**
- NAT 的端口映射或连接超时时间不应短于 60 秒。
- 每个由 NAT 管理的外部 IP 地址后放置的设备不应超过约 16,000 台，以确保每台设备都能映射足够数量的端口。
- 交换机和无线接入点应允许本地设备之间直接通信。请关闭所有“本地隔离”功能。部分交换机可能支持更细粒度的控制，在这类设备上，只需允许发往/来自 9993 的本地 UDP 流量（或一般性的 UDP 流量）即可。

## 配置示例 {#configuration-example}

![](/img/973091414929cb14.webp)

默认情况下，ZeroTier 采用零配置设计。用户无需编写配置文件或提供其他节点的 IP 地址，即可启动新的 ZeroTier 节点。它同样以快速为目标。世界上任意两台设备都应能够几乎即时地相互定位并通信，因此以下示例将在 RouterOS 设备上启用 ZeroTier，并使用 ZeroTier 应用连接一部手机。

1. 在 [my.zerotier.com](https://my.zerotier.com/) 上注册并 **Create A Network**，获取 *Network ID*，本示例中为：*1d71939404912b40*。  
   ![](/img/8a1dad2da1ff845b.webp)
2. [下载](https://mikrotik.com/download)并在 RouterOS 中安装 ZeroTier NPK 软件包，您可以在 “Extra packages” 下找到它；将软件包上传到设备并重启设备。
3. 启用默认（官方）ZeroTier 实例：

   ```ros
   [admin@MikroTik] > /zerotier/enable zt1
   ```

4. 添加新网络，并指定您在 ZeroTier 云控制台中创建的网络 ID：

   ```ros
   [admin@mikrotik] /zerotier/interface/add network=1d71939404912b40 instance=zt1
   ```

5. 验证 ZeroTier 配置：

   ```ros
   [admin@MikroTik] > /zerotier/interface/print
   Flags: R - RUNNING
   Columns: NAME, MAC-ADDRESS, NETWORK, NETWORK-NAME, STATUS
   #   NAME       MAC-ADDRESS        NETWORK           NETWORK-NAME     STATUS
   0 R zerotier1  42:AC:0D:0F:C6:F6  1d71939404912b40  modest_metcalfe  OK   
   ```

6. Now you might need to allow connections from the ZeroTier interface to your router, and **optionally**, to your other LAN interfaces:

   ```ros
   /ip/firewall/filter/add action=accept chain=forward in-interface=zerotier1 place-before=0
   /ip/firewall/filter/add action=accept chain=input in-interface=zerotier1 place-before=0
   ```

7. Install a ZeroTier client on your smartphone or computer, follow the ZeroTier manual on how to connect to the same network from there.
8. If **"****Access Control"** is set to **"Private"**, you must authorize nodes before they become members:  
   ![](/img/b58464df52d7e227.webp)

9. ```ros
   [admin@MikroTik] > `/ip/address/print` where interface~"zero"
   Flags: D - DYNAMIC
   Columns: ADDRESS, NETWORK, INTERFACE
   #   ADDRESS             NETWORK        INTERFACE
   3 D 192.168.192.105/24  192.168.192.0  zerotier1

   [admin@MikroTik] > ping 192.168.192.252 count=3
   SEQ HOST                                     SIZE TTL TIME       STATUS                                                                                                                                           
   0 192.168.192.252                            56  64 407us     
   1 192.168.192.252                            56  64 452us     
   2 192.168.192.252                            56  64 451us     
   sent=3 received=3 packet-loss=0% min-rtt=407us avg-rtt=436us max-rtt=452us 
   ```

:::tip
You should specify routes to specific internal subnets in the [ZeroTier cloud console](https://my.zerotier.com/), to make sure you can access those networks when connecting from other devices.
:::

### Peer

**Sub-menu:** `/zerotier/peer`

ZeroTier's peer is an informative section with a list of nodes that your node knows about. Nodes can not talk to each other unless they are joined and authorized on the same network.

```ros
[admin@Home] > `/zerotier/peer/print` 
Columns: INSTANCE, ZT-ADDRESS, LATENCY, ROLE, PATH
# INSTANCE  ZT-ADDRESS  LATENCY  ROLE    PATH
0 zt1       61d294b9cb  186ms    PLANET  active,preferred,50.7.73.34/9993,recvd:4s526ms                  
1 zt1       62f865ae71  270ms    PLANET  active,preferred,50.7.252.138/9993,recvd:4s440ms,sent:9s766ms   
2 zt1       778cde7190  132ms    PLANET  active,preferred,103.195.103.66/9993,recvd:4s579ms,sent:9s766ms 
3 zt1       992fcf1db7  34ms     PLANET  active,preferred,195.181.173.159/9993,recvd:4s675ms,sent:4s712ms
4 zt1       159924d630  130ms    LEAF    active,preferred,34.121.192.xx/21002,recvd:3s990ms,sent:3s990ms
```

# Parameters

**Sub-menu:** `/zerotier`

| Property                                                                                                                                          | Description                                                                                                 |
|:--|:--|
| **name**(*string*; default: **zt1**)                                                                                                              | Instance name.                                                                                              |
| **port** (*number;*default: **9993**)                                                                                                             | Port number the instance listens to.                                                                         |
| **identity** (*string*; default) *[sensitive](https://help.MikroTik.com/docs/spaces/ROS/pages/380076066/List+of+menus+with+sensitive+parameters)* | Instance 40-bit unique address.                                                                             |
| **interface** (string; default: **all)**                                                                                                          | List of interfaces that are used in order to discover ZeroTier peers, by using ARP and IP type connections. |
| **route-distance** (number; default: **1** )                                                                                                      | Route distance for routes obtained from planet/moon servers.                                                |

```ros
[admin@MikroTik] > zerotier/interface/
```

| Property | Description |
| :-- | :-- |
| <strong>allow-default</strong> (*string; yes | no)* |
| <strong>allow-global</strong>(*string; yes | no)* |
| <strong>allow-managed</strong>(*string; yes | no)* |
| <strong>arp-timeout</strong> ( <em>number</em>; default: <strong>auto</strong>) | ARP timeout value. |
| <strong>comment</strong> (<em>string</em>; Default: ) | Descriptive comment for the interface. |
| <strong>copy-from</strong> | Allows copying existing interface configuration. |
| <strong>disable-running-check</strong>(*string; yes | no)* |
| <strong>instance</strong>(<em>string</em>; Default:<strong>zt1</strong>) | ZeroTier instance name. |
| <strong>name</strong>(<em>string</em>; default: <strong>zerotier1</strong>) | A short name. |
| <strong>network</strong>(<em>string</em>; Default) | 16-digit network ID. |

# Controller

RouterOS implements ZeroTier functionality in the role of a node where most of the network configuration must be done on the ZeroTier webpage dashboard. However, in situations where you would prefer to do all the configuration on your own device, RouterOS offers to host your own controller.

A common misunderstanding is to conflate network controllers with root servers (planet and moons). Root servers are connection facilitators that operate at the **[VL1 level](https://docs.zerotier.com/zerotier/manual/#2networkhypervisoroverviewaname2a)**. Network controllers are configuration managers and certificate authorities that belong to the **[VL2 level](https://docs.zerotier.com/zerotier/manual/#22vl2theethernetvirtualizationlayeraname2_2a).** Generally, root servers don’t join or control virtual networks and network controllers are not root servers, though it is possible to have a node do both.

**Sub-menu:** `/zerotier/controller`

Every ZeroTier instance has a self-hosting network controller that can be used to host virtual networks. A controller is responsible for admitting members to the network, and issuing default configuration information including certificates. Controllers can in theory host up to 2^24 networks and serve many millions of devices (or more), but we recommend spreading large numbers of networks across many controllers for load balancing and fault tolerance reasons.

## Parameters

| Property | Description |
| :-- | :-- |
| <strong>broadcast</strong> *( yes | no; Default: <strong>yes</strong>)* |
| <strong>comment</strong> (<em>string</em>; Default: ) | Descriptive comment for the controller. |
| <strong>copy-from</strong> (<em>string</em>; Default: ) <br/> | Copies an existing item. It takes default values of a new item's properties from another item. If you do not want to make an exact copy, you can specify new values for some properties. When copying items that have names, you will usually have to give a new name to a copy. |
| <strong>instance</strong> (<em>string</em>; Default: <strong>zt1</strong>) | ZeroTier instance name. |
| <strong>ip-range</strong> (<em>IP</em>; Default: ) | IP range, <em>for example, 172.16.16.1-172.16.16.254.</em> |
| <strong>ip6-6plane</strong> *( yes | no; Default: <strong>no</strong>)* |
| <strong>ip6-rfc4193</strong> *( yes | no; Default: <strong>no</strong>)* |
| <strong>ip6-range</strong> (<em>IPv6</em>; Default: ) | IPv6 range, <em>for example fd00:feed:feed:beef::-fd00:feed:feed:beef:ffff:ffff:ffff:ffff.</em> |
| <strong>mtu</strong><em>(integer;</em> Default: <strong>2800</strong>) | Network MTU. |
| <strong>multicast-limit</strong> (<em>integer</em>: Default: <strong>32</strong>) | Maximum recipients for a multicast packet. |
| <strong>name</strong> (<em>string</em>; Default: ) | A short name for this controller. |
| <strong>network</strong> (<em>string</em>; Default) | 16-digit network ID. |
| <strong>private</strong> *( yes | no; Default: <strong>yes</strong>)* |
| <strong>routes</strong> (<em>IP@GW</em>; Default: ) | Push routes in the following format: <em>Routes ::= Route[,Routes]</em><em>Route ::= Dst[@Gw]</em> |

## Configuration example {#configuration-example-1}

In the following example, we will use the RouterOS built-in ZeroTier controller to send our new network hosts appropriate certificates, credentials, and configuration information. The controller will operate from the "RouterOS Home" device and we will join 3 units to our network: mobile phone, laptop, RouterOS Office device, but theoretically, you can join up to 100 devices in one network.

![](/img/a615ed03be4e8fb8.webp)

### RouterOS Home

First, we enable the default instance which operates at the **VL1** level :

```ros
[admin@Home] /zerotier> print
Columns: NAME, PORT, IDENTITY.PUBLIC
# NAME  PORT  IDENTITY.PUBLIC
;;; ZeroTier Central controller - https://my.zerotier.com/
0 zt1   9993  879c0b5265:0:d5fd2d17805e011d9b93ce8779385e427c8f405e520eea9284809d8444de0335a817xxb21aa4ba153bfbc229ca34d94e08de96d925a4aaa19b252da546693a28
```

Now we create a new network via the controller section which will operate at the **VL2** level. Each network has its own controller and each network ID is generated from the controller address and controller ID combination.

Note that we use the ***private=yes*** option for a more secure network:

```ros
[admin@Home] /zerotier> controller/add name=ZT-private instance=zt1 ip-range=172.27.27.10-172.27.27.20 private=yes routes=172.27.27.0/24
[admin@Home] /zerotier> controller/print
Columns: INSTANCE, NAME, NETWORK, PRIVATE
# INSTANCE  NAME        NETWORK           PRIVATE
0 zt1       ZT-private  879c0b5265a99e4b  yes
```

Add our new network under the interface section:

```ros
[admin@Home] /zerotier> interface/add network=879c0b5265a99e4b name=myZeroTier instance=zt1 
[admin@Home] /zerotier> interface/print interval=1
Columns: NAME, MAC-ADDRESS, NETWORK, STATUS
# NAME        MAC-ADDRESS        NETWORK           STATUS
0 myZeroTier  4A:19:35:6E:00:6E  879c0b5265a99e4b  ACCESS_DENIED
```

Each new peer asks for a controller to join the network, in this situation, we have *ACCESS\_DENIED* status and we have to authorize a new peer, that is because we used the **private=yes** option.

After authorization, each member in the network receives information from the controller about new peers and approval they can exchange packets with them:

```ros
[admin@Home] /zerotier> controller/member/print
Columns: NETWORK, ZT-ADDRESS
# NETWORK     ZT-ADDRESS
0  ZT-private  879a0b5265
[admin@Home] /zerotier> controller/member/set 0 authorized=yes
```

## Verify newly configured IP address and route

```ros
[admin@Home] /zerotier> `/ip/address/print` where interface~"Zero"
Flags: D - DYNAMIC
Columns: ADDRESS, NETWORK, INTERFACE
# ADDRESS          NETWORK      INTERFACE
4 D 172.27.27.15/24  172.27.27.0  myZeroTier

[admin@Home] /zerotier> `/ip/route/pr` where gateway~"Zero"
Flags: D - DYNAMIC; A - ACTIVE; c, y - COPY
Columns: DST-ADDRESS, GATEWAY, DISTANCE
    DST-ADDRESS     GATEWAY     DISTANCE
DAc 172.27.27.0/24  myZeroTier         0
```

### RouterOS Office

Configuration on the Office device. We will enable the default instance and ask a controller to join the *879c0b5265a99e4b* network:

```ros
[admin@office] /zerotier> interface/add network=879c0b5265a99e4b instance=zt1 name=ZT-interface 
[admin@office] /zerotier> interface/print interval=1
Columns: NAME, MAC-ADDRESS, NETWORK, STATUS
# NAME          MAC-ADDRESS        NETWORK           STATUS
0 ZT-interface  4A:40:1C:38:97:BA  879c0b5265a99e4b  ACCESS_DENIED
```

As previously, because our network is private, we have to authorize a new peer via "RouterOS home device". After that verify from controller received IP address and route:

```ros
[admin@Home] /zerotier> controller/member/print
Flags: A - AUTHORIZED
Columns: NETWORK, ZT-ADDRESS, IP-ADDRESS, LAST-SEEN
# NETWORK     ZT-ADDRESS  IP-ADDRESS    LAST-SEEN
0 A  ZT-private  879a0b5265  172.27.27.15           
1 A  ZT-private  554a914c7f  172.27.27.17           
2 A  ZT-private  a83ac6032a  172.27.27.10           
3    ZT-private  deba5dc5b1  172.27.27.13  3s348ms  
[admin@Home] /zerotier> controller/member/set 3 authorized=yes
[admin@Home] /zerotier> controller/member/print               
Flags: A - AUTHORIZED
Columns: NETWORK, ZT-ADDRESS, IP-ADDRESS, LAST-SEEN
# NETWORK     ZT-ADDRESS  IP-ADDRESS    LAST-SEEN
0 A  ZT-private  879a0b5265  172.27.27.15           
1 A  ZT-private  554a914c7f  172.27.27.17           
2 A  ZT-private  a83ac6032a  172.27.27.10           
3 A  ZT-private  deba5dc5b1  172.27.27.13  4s55ms 
```

Verify via ZeroTier obtained IP address and route:

```ros
[admin@office] /zerotier> `/ip/address/print` where interface~"ZT"
Flags: D - DYNAMIC
Columns: ADDRESS, NETWORK, INTERFACE
# ADDRESS          NETWORK      INTERFACE
0 D 172.27.27.13/24  172.27.27.0  ZT-interface

[admin@office] /zerotier> `/ip/route/print` where gateway~"ZT"
Flags: D - DYNAMIC; A - ACTIVE; c, y - COPY
Columns: DST-ADDRESS, GATEWAY, DISTANCE
    DST-ADDRESS     GATEWAY       DISTANCE
DAc 172.27.27.0/24  ZT-interface         0
```

### Other devices

[Download the ZeroTier app](https://www.zerotier.com/download/) for your mobile phone or computer and join your newly created network:

1) Via our Laptop ZeroTier application we join the *879c0b5265a99e4b* network;

2) User Zerotier mobile app to join the *879c0b5265a99e4b*network;

:::warning
Also all other new hosts you have to authorize under the */zerotier/controller/member/* section.
:::

![](/img/3028aaa4ec6e1981.webp)

![](/img/9c8d77f1a4790aaf.png)
