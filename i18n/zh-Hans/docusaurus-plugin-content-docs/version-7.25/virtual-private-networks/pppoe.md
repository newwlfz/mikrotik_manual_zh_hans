---
title: "PPPoE"
description: "PPPoE 可在以太网链路上通过 PPP 和 MLPPP 实现 IPv6 前缀委派，支持客户端到服务器和服务器到客户端两种配置。它运行于发现阶段和会话阶段，采用 LCP/CHAP 认证，并通过 IPCP 分配 IP 地址。考虑 MTU 可确保封装正确，而认证方法、按需拨号等客户端属性可提升灵活性。"
tags:
  - 'pppoe'
  - 'discovery-phase'
  - 'mtu'
source: https://manual.mikrotik.com/docs/7.25/virtual-private-networks/pppoe
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T10:10:18.654Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

本节介绍 PPPoE 示例。可使用这些示例在 PPP 上配置 IPv6 前缀委派，并在一条或多条链路上配置 MLPPP。

以太网上的点对点协议（PPPoE）是一种将 PPP 数据包封装到以太网帧中的方法。PPPoE 是标准点对点协议（PPP）的扩展，也是 PPPoA 的后继者。PPPoE 标准定义于 [RFC 2516](https://tools.ietf.org/html/rfc2516)。PPPoE 客户端和服务器可在路由器上任意二层以太网级别的接口上工作，例如无线、以太网、EoIP 等。PPPoE 用于通过用户名（以及必要时的工作站）认证向客户端分配 IP 地址，而非仅使用工作站认证并配合静态 IP 地址或 DHCP。出于安全考虑，请勿在 PPPoE 使用的同一接口上使用静态 IP 地址或 DHCP。

## 简介 {#introduction}

PPPoE 能够通过简单的桥接接入设备，将主机网络连接到远程接入集中器。

支持的连接：

- MikroTik RouterOS PPPoE 客户端连接任意 PPPoE 服务器。
- MikroTik RouterOS 服务器（接入集中器）连接多个 PPPoE 客户端（客户端几乎适用于所有操作系统和大多数路由器）。

## PPPoE 工作过程 {#pppoe-operation}

PPPoE 有两个不同的阶段（phase）：

1. 发现阶段。
2. 会话阶段。

### 发现阶段 {#discovery-phase}

发现阶段包含四个步骤。该阶段完成后，双方都会获知 PPPoE *SESSION\_ID* 和对端的以太网地址，二者共同唯一确定 PPPoE 会话：

1. **PPPoE Active Discovery Initialization (PADI) —** PPPoE 客户端向广播地址发送 *PADI* 数据包。如果在 PPPoE 客户端的拨号网络属性中输入了服务名称，则该数据包还可以填充“service-name”字段。如果未输入服务名称，则不填充该字段。
2. **PPPoE Active Discovery Offer (PADO) —** 如果接入集中器能够支持 *PADI* 数据包中列出的“service-name”字段，则 PPPoE 服务器或接入集中器应使用 *PADO* 响应 *PADI*。如果未列出“service-name”字段，则接入集中器会响应一个 *PADO* 数据包，并将“service-name”字段填充为该接入集中器可提供的服务名称。*PADO* 数据包发送到 PPPoE 客户端的单播地址。
3. **PPPoE Active Discovery Request (PADR) —** 收到 *PADO* 数据包后，PPPoE 客户端使用 *PADR* 数据包响应。该数据包发送到接入集中器的单播地址。客户端可能收到多个 *PADO* 数据包，但客户端会响应其收到的第一个有效 *PADO*。如果初始 *PADI* 数据包的“service-name”字段为空，则客户端会用 *PADO* 数据包中返回的第一个服务名称填充 *PADR* 数据包的“service-name”字段。
4. **PPPoE Active Discovery Session Confirmation (PADS) —** 收到 *PADR* 后，接入集中器为 Point-to-Point Protocol (PPP) 会话生成唯一的会话标识（ID），并在 *PADS* 数据包中将该 ID 返回给 PPPoE 客户端。该数据包发送到客户端的单播地址。

### PPPoE 会话终止 {#pppoe-session-termination}

**PPPoE Active Discovery Terminate (PADT) —** 可在会话建立后的任意时刻发送，用于表示 PPPoE 会话已终止。服务器和客户端均可发送该报文。

### 会话阶段 {#session-phase}

发现阶段完成后，双方都会获知 *PPPoE Session ID* 和对方的 *Ethernet (MAC) address*，这两者共同确定一个 PPPoE 会话。PPP 帧被封装在 PPPoE 会话帧中，其以太网帧类型为 **0x8864**。
当服务器发送确认且客户端收到确认后，PPP 会话按以下阶段启动：

1. **LCP 协商**阶段。
2. **认证（CHAP/PAP）**阶段。
3. **IPCP 协商**阶段——在此阶段为客户端分配 IP 地址。

:::warning
如果任一进程失败，将重新开始 LCP 协商建立阶段。
:::

PPPoE 服务器向客户端发送 *Echo-Request* 数据包，以确定会话状态。否则，如果客户端在未发送 *Terminate-Request* 数据包的情况下终止会话，服务器将无法判断该会话已终止。

## MTU

通常，在不分片的情况下可传输的最大以太网帧为 1500 字节。PPPoE 会增加 6 字节开销，PPP 字段再增加 2 字节，因此留给 IP 数据报的为 1492 字节。因此，PPPoE 的最大 MRU 和 MTU 值不得大于 1492。

TCP 协议栈会尽量避免分片，因此使用 MSS（最大报文段长度）。默认情况下，MSS 取为出站接口的 MTU 减去 TCP 和 IP 首部的通常长度（40 字节），对于以太网接口即为 1460 字节。MTU 较低的中间链路可能导致分片。在这种情况下，TCP 协议栈会执行路径 MTU 发现。无法在不分片的情况下转发数据报的路由器，应丢弃该数据包并向源主机发送 *ICMP-Fragmentation-Required*。主机收到此类 ICMP 数据包后，会尝试降低 MTU。这在理想环境中应当可行；但在现实环境中，许多路由器不会生成需要分片的 ICMP 数据报，许多防火墙还会丢弃所有 ICMP 数据报。

此问题的解决方法是，在 MSS 过大时[调整 MSS](/docs/firewall-and-quality-of-service/firewall/mangle#change-mss)。

## MRRU

指定 MRRU 意味着在单条链路上启用 MP（Multilink PPP）。该协议用于将大的数据包拆分为较小的数据包。MRRU 硬编码为 1614。此设置有助于克服 PathMTU 发现失败的问题。应在两端对等体上都启用 MP 设置。
在 Windows 上，可在 Networking 选项卡中点击 Settings 按钮，启用“Negotiate multi-link for single link connections”。

## 接入集中器 {#access-concentrator}

PPPoE 服务器（接入集中器）支持为每个接口配置多个服务器，并使用不同的服务名称。客户端使用接入集中器名称和 PPPoE 服务名称来识别要注册的接入集中器。接入集中器名称与命令提示符前显示的路由器标识相同。标识在 *`/system/identity`* 子菜单中设置。

接入集中器在 [`/interface/pppoe-server/server`](/docs/cli-reference/interface/pppoe-server/server) 菜单中配置。

:::tip
不要为接收 PPPoE 请求的接口分配 IP 地址。
:::

:::warning
`keepalive-timeout` 的默认值 10s 在大多数情况下没有问题。若将其设为 0，则在客户端主动注销或路由器重启之前，路由器不会断开客户端连接。要解决此问题，可使用 `one-session-per-host` 属性。
:::

## 快速示例 {#quick-example}

### PPPoE 客户端 {#pppoe-client}

要将 MikroTik RouterOS 配置为 PPPoE 客户端，请添加一个 PPPoE-client，并设置以下参数：

```ros
[admin@MikroTik] > interface pppoe-client add interface=ether2 password=StrongPass service-name=pppoeservice name=PPPoE-Out disabled=no user=MT-User
[admin@MikroTik] > interface pppoe-client print
Flags: X - disabled, I - invalid, R - running 
 0  R name="PPPoE-Out" max-mtu=auto max-mru=auto mrru=disabled interface=ether2 user="MT-User" 
      password="StrongPass" profile=default keepalive-timeout=10 service-name="pppoeservice" ac-name="" 
      add-default-route=no dial-on-demand=no use-peer-dns=no allow=pap,chap,mschap1,mschap2
```

### PPPoE 服务器 {#pppoe-server}

要将 MikroTik RouterOS 配置为接入集中器（PPPoE 服务器）：

- 为客户端添加 IP 地址池，范围为 10.0.0.2-10.0.0.5。
- 添加 PPP 配置文件。
- 添加 PPP 密钥（用户名/密码）。
- 添加 PPPoE 服务器本身。

:::warning
在 Windows 上，某些连接说明可能采用在“电话号码”中指定 “MikroTik\_AC\mt1” 这类形式的方式，用以表示 “MikroTik\_AC” 是接入集中器名称，“mt1” 是服务名称。
:::

```ros
[admin@MikroTik] > /ip/pool
add name=pppoe-pool ranges=10.0.0.2-10.0.0.5
[admin@MikroTik] > /ppp/profile
add local-address=10.0.0.1 name=for-pppoe remote-address=pppoe-pool
[admin@MikroTik] > /ppp/secret
add name=MT-User password=StrongPass profile=for-pppoe service=pppoe
[admin@MikroTik] > /interface/pppoe-server/server
add default-profile=for-pppoe disabled=no interface=ether3 service-name=pppoeservice
```

## 跨 VLAN 范围的 PPPoE {#pppoe-over-vlan-range}

避免在接口上使用 `pppoe-over-vlan-range` 配置服务器，同时又使用落在该范围内的 VLAN ID 创建 VLAN 接口。  
例如：

```
/interface/vlan
add interface=ether2 name=vlan15 vlan-id=15
/interface/pppoe-server/server
add disabled=no interface=ether2 pppoe-over-vlan-range=10-20
```

如果需要此类配置，请从 `pppoe-over-vlan-range` 中移除重叠的 VLAN ID，并直接在 VLAN 接口上创建单独的 PPPoE 服务器实例，如下所示：

```
/interface/vlan
add interface=ether2 name=vlan15 vlan-id=15
/interface/pppoe-server/server
add disabled=no interface=ether2 pppoe-over-vlan-range=10-14,16-20
add disabled=no interface=vlan15
```

## 备注 {#notes}

不要在一台设备上使用大量 PPPoE 客户端。
