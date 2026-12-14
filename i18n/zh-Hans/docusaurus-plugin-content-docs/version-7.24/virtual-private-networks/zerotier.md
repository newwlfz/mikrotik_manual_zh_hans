---
title: "ZeroTier"
description: "ZeroTier 是面向 MikroTik RouterOS 的网络虚拟化引擎，通过以太网虚拟化和加密点对点网络实现安全的跨网络设备连接。它支持游戏、LAN 访问、NAT 穿透和远程 Pi-Hole 管理，同时需要正确配置 UDP 端口、选择 NAT 类型并尽量减少 NAT 层级，以确保连接可靠。"
tags:
  - 'zerotier'
  - 'ipv6'
source: https://manual.mikrotik.com/docs/7.24/virtual-private-networks/zerotier
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T04:00:57.402Z"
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

6. 现在，你可能需要允许从 ZeroTier 接口访问路由器，并且**有选择地**允许访问其他 LAN 接口：

   ```ros
   /ip/firewall/filter/add action=accept chain=forward in-interface=zerotier1 place-before=0
   /ip/firewall/filter/add action=accept chain=input in-interface=zerotier1 place-before=0
   ```

7. 在智能手机或计算机上安装 ZeroTier 客户端，然后按照 ZeroTier 手册的说明，从该设备连接到同一网络。
8. 如果 **“Access Control”（访问控制）** 设置为 **“Private”（私有）**，则必须先授权节点，节点才能成为成员：  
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
建议在 [ZeroTier 云端控制台](https://my.zerotier.com/) 中为特定的内部子网指定路由，以确保从其他设备连接时能够访问这些网络。
:::

### Peer

**子菜单：** `/zerotier/peer`

ZeroTier 的 peer 是一个信息性部分，包含你的节点已知的节点列表。除非节点加入同一网络并在该网络中获得授权，否则节点之间无法相互通信。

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

**子菜单：** `/zerotier`

| 属性 | 说明 |
|:--|:--|
| **name**(*string*; 默认：**zt1**) | 实例名称。 |
| **port** (*number;*默认：**9993**) | 实例监听的端口号。 |
| **identity** (*string*; 默认) *[敏感](https://help.MikroTik.com/docs/spaces/ROS/pages/380076066/List+of+menus+with+sensitive+parameters)* | 实例的 40 位唯一地址。 |
| **interface** (string; 默认：**all)** | 用于发现 ZeroTier 对等节点的接口列表，发现过程使用 ARP 和 IP 类型连接。 |
| **route-distance** (number; 默认：**1** ) | 从 planet/moon 服务器获取的路由的距离值。 |

```ros
[admin@MikroTik] > zerotier/interface/
```

| 属性 | 说明 |
| :-- | :-- |
| <strong>allow-default</strong> (*string; yes | no)* |
| <strong>allow-global</strong>(*string; yes | no)* |
| <strong>allow-managed</strong>(*string; yes | no)* |
| <strong>arp-timeout</strong> ( <em>number</em>; 默认：<strong>auto</strong>) | ARP 超时值。 |
| <strong>comment</strong> (<em>string</em>; 默认：) | 接口的描述性注释。 |
| <strong>copy-from</strong> | 允许复制现有接口配置。 |
| <strong>disable-running-check</strong>(*string; yes | no)* |
| <strong>instance</strong>(<em>string</em>; 默认：<strong>zt1</strong>) | ZeroTier 实例名称。 |
| <strong>name</strong>(<em>string</em>; 默认：<strong>zerotier1</strong>) | 简短名称。 |
| <strong>network</strong>(<em>string</em>; 默认) | 16 位网络 ID。 |

# Controller

RouterOS 以节点身份实现 ZeroTier 功能，此时大部分网络配置必须在 ZeroTier 网页仪表板上完成。不过，如果希望在自己的设备上完成全部配置，RouterOS 也支持托管你自己的控制器。

一个常见的误解是将网络控制器与根服务器（planet 和 moons）混为一谈。根服务器是 **[VL1 层](https://docs.zerotier.com/zerotier/manual/#2networkhypervisoroverviewaname2a)** 的连接协调器。网络控制器是配置管理器和证书颁发机构，属于 **[VL2 层](https://docs.zerotier.com/zerotier/manual/#22vl2theethernetvirtualizationlayeraname2_2a)。** 通常，根服务器不加入也不控制虚拟网络，网络控制器也不是根服务器，不过同一个节点可以同时承担这两种角色。

**子菜单：** `/zerotier/controller`

每个 ZeroTier 实例都有一个自托管网络控制器，可用于托管虚拟网络。控制器负责接纳网络成员，并签发包括证书在内的默认配置信息。理论上，控制器最多可托管 2^24 个网络，并为数百万台（甚至更多）设备提供服务，但出于负载均衡和容错考虑，建议将大量网络分散到多个控制器上。

## Parameters

| 属性 | 说明 |
| :-- | :-- |
| <strong>broadcast</strong> *( yes | no; Default: <strong>yes</strong>)* |
| <strong>comment</strong> (<em>string</em>; Default: ) | 控制器的描述性注释。 |
| <strong>copy-from</strong> (<em>string</em>; Default: ) <br/> | 复制现有条目。新条目的属性默认值取自另一条目。如果不需要进行完全复制，可以为部分属性指定新值。复制带名称的条目时，通常需要为副本指定新名称。 |
| <strong>instance</strong> (<em>string</em>; Default: <strong>zt1</strong>) | ZeroTier 实例名称。 |
| <strong>ip-range</strong> (<em>IP</em>; Default: ) | IP 范围，<em>例如，172.16.16.1-172.16.16.254。</em> |
| <strong>ip6-6plane</strong> *( yes | no; Default: <strong>no</strong>)* |
| <strong>ip6-rfc4193</strong> *( yes | no; Default: <strong>no</strong>)* |
| <strong>ip6-range</strong> (<em>IPv6</em>; Default: ) | IPv6 范围，<em>例如，fd00:feed:feed:beef::-fd00:feed:feed:beef:ffff:ffff:ffff:ffff。</em> |
| <strong>mtu</strong><em>(integer;</em> Default: <strong>2800</strong>) | 网络 MTU。 |
| <strong>multicast-limit</strong> (<em>integer</em>: Default: <strong>32</strong>) | 多播数据包的最大接收者数。 |
| <strong>name</strong> (<em>string</em>; Default: ) | 此控制器的短名称。 |
| <strong>network</strong> (<em>string</em>; Default) | 16 位网络 ID。 |
| <strong>private</strong> *( yes | no; Default: <strong>yes</strong>)* |
| <strong>routes</strong> (<em>IP@GW</em>; Default: ) | 按以下格式推送路由：<em>Routes ::= Route[,Routes]</em><em>Route ::= Dst[@Gw]</em> |

## 配置示例 {#configuration-example-1}

在以下示例中，我们将使用 RouterOS 内置的 ZeroTier 控制器，为新加入网络的主机发送相应的证书、凭据和配置信息。控制器将在“RouterOS Home”设备上运行，我们会将 3 台设备加入网络：手机、笔记本电脑和 RouterOS Office 设备；不过理论上，一个网络最多可加入 100 台设备。

![](/img/a615ed03be4e8fb8.webp)

### RouterOS 主页 {#routeros-home}

首先，启用默认实例，该实例在 **VL1** 层级运行：

```ros
[admin@Home] /zerotier> print
Columns: NAME, PORT, IDENTITY.PUBLIC
# NAME  PORT  IDENTITY.PUBLIC
;;; ZeroTier Central controller - https://my.zerotier.com/
0 zt1   9993  879c0b5265:0:d5fd2d17805e011d9b93ce8779385e427c8f405e520eea9284809d8444de0335a817xxb21aa4ba153bfbc229ca34d94e08de96d925a4aaa19b252da546693a28
```

接下来，通过 controller 部分创建一个新网络，该网络将在 **VL2** 层级运行。每个网络都有自己的 controller，并且每个网络 ID 都由 controller 地址和 controller ID 的组合生成。

注意，为获得更安全的网络，这里使用了 ***private=yes*** 选项：

```ros
[admin@Home] /zerotier> controller/add name=ZT-private instance=zt1 ip-range=172.27.27.10-172.27.27.20 private=yes routes=172.27.27.0/24
[admin@Home] /zerotier> controller/print
Columns: INSTANCE, NAME, NETWORK, PRIVATE
# INSTANCE  NAME        NETWORK           PRIVATE
0 zt1       ZT-private  879c0b5265a99e4b  yes
```

在接口部分下添加新网络：

```ros
[admin@Home] /zerotier> interface/add network=879c0b5265a99e4b name=myZeroTier instance=zt1 
[admin@Home] /zerotier> interface/print interval=1
Columns: NAME, MAC-ADDRESS, NETWORK, STATUS
# NAME        MAC-ADDRESS        NETWORK           STATUS
0 myZeroTier  4A:19:35:6E:00:6E  879c0b5265a99e4b  ACCESS_DENIED
```

每个新对等节点都会向控制器请求加入网络。在这种情况下，会出现 *ACCESS\_DENIED* 状态，并且必须授权新的对等节点，这是因为使用了 **private=yes** 选项。

授权后，网络中的每个成员都会从控制器收到有关新对等节点及批准的信息，之后便可与其交换数据包：

```ros
[admin@Home] /zerotier> controller/member/print
Columns: NETWORK, ZT-ADDRESS
# NETWORK     ZT-ADDRESS
0  ZT-private  879a0b5265
[admin@Home] /zerotier> controller/member/set 0 authorized=yes
```

## 验证新配置的 IP 地址和路由 {#verify-newly-configured-ip-address-and-route}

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

在 Office 设备上进行配置。我们将启用默认实例，并请求控制器加入 *879c0b5265a99e4b* 网络：

```ros
[admin@office] /zerotier> interface/add network=879c0b5265a99e4b instance=zt1 name=ZT-interface 
[admin@office] /zerotier> interface/print interval=1
Columns: NAME, MAC-ADDRESS, NETWORK, STATUS
# NAME          MAC-ADDRESS        NETWORK           STATUS
0 ZT-interface  4A:40:1C:38:97:BA  879c0b5265a99e4b  ACCESS_DENIED
```

如前所述，由于网络为私有网络，必须通过“RouterOS 家庭设备”授权新的对等节点。之后在控制器上确认收到的 IP 地址和路由：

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

验证通过 ZeroTier 获取的 IP 地址和路由：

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

### 其他设备 {#other-devices}

为手机或电脑[下载 ZeroTier 应用](https://www.zerotier.com/download/)，并加入新建的网络：

1) 通过笔记本电脑上的 ZeroTier 应用加入 *879c0b5265a99e4b* 网络；

2) 使用 ZeroTier 移动应用加入 *879c0b5265a99e4b* 网络；

:::warning
此外，所有其他新主机都需要在 */zerotier/controller/member/* 下授权。
:::

![](/img/3028aaa4ec6e1981.webp)

![](/img/9c8d77f1a4790aaf.png)
