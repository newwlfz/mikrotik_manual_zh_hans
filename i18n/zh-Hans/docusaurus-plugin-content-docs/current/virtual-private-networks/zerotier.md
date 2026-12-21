---
sidebar_key: "virtual-private-networks/zerotier"
sidebar_position: 13
title: "ZeroTier"
description: "ZeroTier 是面向 MikroTik RouterOS 的网络虚拟化引擎，通过以太网虚拟化和加密点对点网络实现安全的跨网络设备连接。它支持游戏、LAN 访问、NAT 穿透和远程 Pi-Hole 管理，同时需要正确配置 UDP 端口、选择 NAT 类型并尽量减少 NAT 层级，以确保连接可靠。"
tags:
  - 'zerotier'
  - 'ipv6'
source: https://manual.mikrotik.com/docs/virtual-private-networks/zerotier
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

**软件包：** `zerotier`

[ZeroTier](https://docs.zerotier.com/) 是一种网络虚拟化引擎。它在加密的点对点网络之上创建虚拟以太网网络（类似于 VXLAN），并连接局域网和广域网中的设备，即使这些设备位于 NAT 之后也是如此。每个网络都有一个控制器，用于决定哪些设备可以加入，并为它们分配地址和路由。

在 RouterOS 上，ZeroTier 是 `zerotier` 额外软件包。它适用于 ARM 和 ARM64 架构：`/system/resource/print` 显示 `architecture-name: arm` 或 `arm64`。

## 使用场景 {#use-cases}

- 在家中托管游戏服务器（适合仅限局域网的游戏），或与朋友举办局域网聚会。
- 直接访问位于 NAT 之后的局域网中的设备。
- 无需向互联网开放端口，即可通过 SSH 访问局域网设备。
- 在互联网上的任何位置使用本地 Pi-hole。

:::info
Device-mode 可以关闭 ZeroTier。配置 ZeroTier 之前，请检查 `/system/device-mode` 中是否允许 `zerotier`，详情请参阅[设备模式](../system-information-and-utilities/device-mode.md)。
:::

## 视频教程 {#video-tutorial}

- [ZeroTier](https://youtu.be/60uIlyF8Z5s)

## 加入 ZeroTier 网络 {#join-a-zerotier-network}

![A RouterOS router and a mobile phone connect over the internet with UDP hole punching; both reach the ZeroTier planet servers](/img/973091414929cb14.webp)

ZeroTier 无需配置文件，也无需其他节点的地址：设备通过互联网上的 ZeroTier 根服务器相互发现。本示例将一台 RouterOS 路由器加入网络，并使用 ZeroTier 应用将一台手机连接到同一网络。

### 创建网络 {#create-the-network}

在 [ZeroTier Central](https://my.zerotier.com/) 中创建网络：注册，选择 **Create A Network**，并记下网络 ID。

![ZeroTier Central network list with the Create A Network button and the network ID 1d71939404912b40](/img/8a1dad2da1ff845b.webp)

RouterOS 路由器也可以自行托管网络，无需 ZeroTier Central：请参阅[在 hAP ax³ 上自托管 ZeroTier 控制器](./zerotier-controller.md)。本页中的命令对这两种网络均适用。示例使用网络 ID `e47058aa3e17bf41`：请将其替换为你自己的网络 ID。

### 安装软件包 {#install-the-package}

[下载](https://mikrotik.com/download)适用于你路由器架构的 `zerotier` 软件包。该软件包位于 **Extra packages** 归档中。将软件包上传到路由器并重启。如需改为从软件包列表安装，请参阅[软件包](../getting-started/installation-and-upgrade/packages.md)。

### 将路由器加入网络 {#join-the-router}

开启默认 ZeroTier 实例 `zt1`：

```ros
/zerotier/enable zt1
/zerotier/print
```

```text
Flags: R - ONLINE
Columns: NAME, PORT
#   NAME  PORT
;;; ZeroTier Central controller - https://my.zerotier.com/
0 R zt1   9993
```

`R`（在线）标志表示路由器可以连接到 ZeroTier 的根服务器。

添加一个带有网络 ID 的 ZeroTier 接口：

```ros
/zerotier/interface/add network=e47058aa3e17bf41 instance=zt1
```

该接口命名为 `zerotier1`。当路由器查找网络控制器时，其状态为 `REQUESTING_CONFIGURATION`；在控制器授权路由器之前，状态为 `ACCESS_DENIED`。

### 授权成员 {#authorize-the-members}

如果 ZeroTier Central 中的 **Access Control** 设置为 **Private**，则在每个节点成为成员之前先对其进行授权：

![ZeroTier Central member list with the Auth? check boxes of two members marked](/img/b58464df52d7e227.webp)

在由 RouterOS 路由器托管的网络中，在 `/zerotier/controller/member` 中授权成员，具体操作请参阅[在 hAP ax³ 上自托管 ZeroTier 控制器](./zerotier-controller.md)。

在智能手机或计算机上安装 ZeroTier 应用并加入同一网络，具体操作请参阅 ZeroTier 文档。以相同方式对其进行授权。

### 检查连接 {#check-the-connection}

当路由器通过授权后，接口会带有 `R`（running）标志，状态为 `OK`，并显示网络名称：

```ros
[admin@MikroTik] > /zerotier/interface/print
Flags: R - RUNNING
Columns: NAME, MAC-ADDRESS, NETWORK, NETWORK-NAME, STATUS
#   NAME       MAC-ADDRESS        NETWORK           NETWORK-NAME  STATUS
0 R zerotier1  42:5B:F3:0A:00:CA  e47058aa3e17bf41  my-network    OK
```

路由器从控制器获取其在该网络中的地址：

```ros
[admin@MikroTik] > /ip/address/print where interface~"zero"
Flags: D - DYNAMIC
Columns: ADDRESS, NETWORK, INTERFACE, VRF
#   ADDRESS             NETWORK        INTERFACE  VRF
0 D 192.168.192.186/24  192.168.192.0  zerotier1  main
```

Ping 网络中的另一成员，例如手机：

```ros
[admin@MikroTik] > /ping 192.168.192.252 count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 192.168.192.252                            56  64 19ms62us
    1 192.168.192.252                            56  64 5ms815us
    2 192.168.192.252                            56  64 6ms217us
    sent=3 received=3 packet-loss=0% min-rtt=5ms815us avg-rtt=10ms364us
   max-rtt=19ms62us
```

:::tip
若要经由该网络访问其他子网（例如路由器后面的 LAN），请在 [ZeroTier Central](https://my.zerotier.com/) 的网络设置中为这些子网添加路由。
:::

### 允许成员访问路由器 {#let-the-members-reach-the-router}

默认防火墙会丢弃来自不在 `LAN` 接口列表中的接口、发往路由器的流量，而 ZeroTier 接口不在该列表中。Ping 可以正常工作，因为默认防火墙接受 ICMP，但其他流量（例如 WebFig）则无法通过。允许从 ZeroTier 接口连接到路由器（`input` 链），并可选地连接到其他 LAN 接口（`forward` 链）。下面的规则位于其注释所指的默认防火墙规则之前。在带有其他防火墙规则的路由器上，请将这些规则放在丢弃输入和转发流量的规则之前：

```ros
/ip/firewall/filter/add chain=input action=accept \
    in-interface=zerotier1 comment="ZeroTier" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
/ip/firewall/filter/add chain=forward action=accept \
    in-interface=zerotier1 comment="ZeroTier" \
    place-before=[find comment="defconf: drop all from WAN not DSTNATed"]
```

这些规则接受来自该网络所有已授权成员的全部流量。如果没有第一条规则，从另一成员发往路由器 ZeroTier 地址的 HTTP 请求会以 `failure: timeout connecting` 结束。加上该规则后，请求成功，并且该规则的计数器会增加：

```ros
[admin@MikroTik] > /ip/firewall/filter/print stats where comment="ZeroTier"
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN    ACTION  BYTES  PACKETS
;;; ZeroTier
6 input    accept     60        1
;;; ZeroTier
7 forward  accept      0        0
```

## 接口状态 {#interface-status}

`/zerotier/interface/print` 在 `STATUS` 列中显示每个网络的状态：

- `REQUESTING_CONFIGURATION` - 路由器正在查找该网络的控制器。无法访问互联网或无法连接 ZeroTier 根服务器的路由器会一直处于此状态。
- `ACCESS_DENIED` - 控制器已收到路由器的请求，但尚未授权该路由器，或已撤销其授权。
- `NOT_FOUND` - 控制器中没有此 ID 的网络。请检查网络 ID。
- `OK` - 路由器已是该网络的成员。

接口所用的网络 ID 在控制器中不存在时：

```ros
[admin@MikroTik] > /zerotier/interface/print
Flags: R - RUNNING
Columns: NAME, MAC-ADDRESS, NETWORK, NETWORK-NAME, STATUS
#   NAME       MAC-ADDRESS        NETWORK           NETWORK-NAME  STATUS
0 R zerotier1  42:5B:F3:0A:00:CA  e47058aa3e17bf41  my-network    OK
1   zerotier2  02:E4:E4:0A:00:CA  e47058aa3e000001                NOT_FOUND
```

`/zerotier/peer/print` 列出路由器已知的 ZeroTier 节点。ZeroTier 的根服务器角色为 `PLANET`，其他节点（例如路由器所加入网络的控制器）角色为 `LEAF`。以下输出来自一台网络托管在另一台 RouterOS 路由器上的路由器：地址和列表中的节点数量可能不同：

```ros
[admin@MikroTik] > /zerotier/peer/print
Columns: INSTANCE, ZT-ADDRESS, LATENCY, ROLE
# INSTANCE  ZT-ADDRESS  LATENCY  ROLE
0 zt1       778cde7190  138ms    PLANET
1 zt1       cafe04eba9  29ms     PLANET
2 zt1       cafe80ed74  161ms    PLANET
3 zt1       cafefd6717  250ms    PLANET
4 zt1       e47058aa3e  15ms     LEAF
```

在更宽的终端中，列表还会显示 `PATH` 列：通往每个节点的路径，包含其标志（例如 `active,preferred`）、节点的 IP 地址和 UDP 端口（例如 `50.7.73.34/9993`），以及自上次从该节点接收数据包和向其发送数据包以来经过的时间（例如 `recvd:4s526ms,sent:9s766ms`）。

## 网络要求 {#network-requirements}

路由器通过 UDP 发送 ZeroTier 流量：使用实例的 `port`（默认为 9993）以及其他高位 UDP 端口。根据 [ZeroTier 文档](https://docs.zerotier.com/)，ZeroTier 节点监听三个 UDP 端口：

- 9993，默认值。
- 根据节点 ZeroTier 地址生成的一个随机高端口。
- 用于 UPnP 或 NAT-PMP 映射的一个随机高端口。

因此，对等节点可以监听任意端口。要与其直接通信，路由器必须能够向任意端口发送数据。

ZeroTier 对本地网络和互联网网关给出以下建议。这些建议适用于大多数使用普通网关和接入点的典型网络：

- 不要限制出站 UDP 流量。
- 在网络中支持 UPnP 或 NAT-PMP。它们可以大幅提升性能，因为 ZeroTier 节点能够映射外部端口并避免 NAT 穿透。
- 在直连链路两端都支持的情况下使用 IPv6：它可以大幅提升直接连接的可靠性。使用时不要启用 NAT（IPv6 不需要 NAT，而 NAT 会增加复杂性），并配合允许双向 UDP 会话的状态防火墙。
- 不要使用“对称”NAT。使用“full cone”或“port restricted cone”NAT。对称 NAT 对点对点流量极不友好，会降低 VoIP、视频聊天、游戏、WebRTC 以及 ZeroTier 等许多其他协议的表现。
- ZeroTier 节点与互联网之间的 NAT 层数不超过一层。层数越多，连接越不稳定，因为不同层级的状态和行为会相互影响。不要使用双重 NAT。
- 将 NAT 设备的端口映射或连接超时设置为 60 秒或更长。
- 每个 NAT 设备外部 IP 地址后的设备不超过 16,000 台，以便每台设备都能映射足够的端口。
- 让交换机和无线接入点在本地设备之间转发直接的本地流量。关闭“本地隔离”功能。如果交换机允许更精细的控制，允许与端口 9993 之间的本地 UDP 流量。

## 自托管控制器 {#self-hosted-controller}

RouterOS 路由器本身可以承载 ZeroTier 网络：`zerotier` 软件包的控制器负责接纳成员，并为其分配地址和路由，无需 ZeroTier Central。成员仍需通过 ZeroTier 的根服务器访问控制器，因此需要具备互联网访问能力。配置示例请参阅 [在 hAP ax³ 上自托管 ZeroTier 控制器](./zerotier-controller.md)。

## 相关页面 {#related-pages}

- CLI reference: [`/zerotier`](./zerotier.md), [`/zerotier/interface`](../cli-reference/zerotier/interface.md), [`/zerotier/peer`](../cli-reference/zerotier/peer.md).
