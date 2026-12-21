---
sidebar_key: "virtual-private-networks/zerotier"
sidebar_position: 13
title: "ZeroTier"
description: "ZeroTier 是面向 MikroTik RouterOS 的网络虚拟化引擎，通过以太网虚拟化和加密点对点网络实现安全的跨网络设备连接。它支持游戏、LAN 访问、NAT 穿透和远程 Pi-Hole 管理，同时需要正确配置 UDP 端口、选择 NAT 类型并尽量减少 NAT 层级，以确保连接可靠。"
tags:
  - 'zerotier'
  - 'ipv6'
source: https://manual.mikrotik.com/docs/virtual-private-networks/zerotier
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

[ZeroTier](https://docs.zerotier.com/) 网络虚拟机管理程序是一个自包含的网络虚拟化引擎，它在加密安全的全球点对点网络之上实现了类似 VXLAN 的以太网虚拟化层。它提供与企业级 SDN 交换机相当的高级网络虚拟化和管理能力，并且可跨越局域网和广域网，连接几乎任何类型的应用或设备。

MikroTik 已将 ZeroTier 作为面向 **ARM/ARM64** 架构的独立软件包，添加到 RouterOS v7.1rc2 中。

## 使用场景 {#use-cases}

- 在家中托管游戏服务器（适合仅限局域网的游戏），或与朋友组织局域网聚会。
- 直接访问 NAT 后的局域网设备。
- 无需向互联网开放端口，即可通过 SSH 访问局域网设备。
- 通过互联网从任意位置使用本地 Pi-Hole 部署。

:::info
`device-mode` 可能会阻止 ZeroTier 功能。配置 ZeroTier 之前，请确保已在 `system/device-mode` 中启用该功能。（[更多信息](/docs/system-information-and-utilities/device-mode)）
:::

## 视频教程 {#video-tutorial}

- [ZeroTier](https://youtu.be/60uIlyF8Z5s)

## 所需网络配置 {#required-network-configuration}

### ZeroTier 使用哪些端口？ {#what-ports-does-zerotier-use}

它在 3 个 UDP 端口上监听：

- 9993 - 默认端口
- 一个随机高位端口，根据你的 ZeroTier 地址生成
- 一个随机高位端口，用于 UPnP/NAT-PMP 映射

这意味着你的 *对等节点* 可能在任意端口上监听。要与它们直接通信，你必须能够向它们的任意端口发送数据。

### 推荐的本地网络和互联网网关配置 {#recommended-local-network-and-internet-gateway-configuration}

以下 ZeroTier 推荐准则与使用通用网关和接入点的绝大多数典型部署情况一致：

- 不要限制出站 UDP 流量。
- 在网络中支持 UPnP 或 NAT-PMP，可让 ZeroTier 端点映射外部端口并完全避免 NAT 穿透，从而大幅提升性能。
- 推荐使用 IPv6；如果直连链路两端均支持 IPv6，则可大幅提高直连可靠性。若已启用 IPv6，请在不使用 NAT 的情况下部署（IPv6 不需要 NAT，且 NAT 会增加复杂性），并配置允许双向 UDP 通信的有状态防火墙。
- 不要使用“对称型”NAT。请使用“全锥形”或“端口受限锥形”NAT。对称型 NAT 对点对点流量极其不利，会降低 VoIP、视频聊天、游戏、WebRTC 以及 ZeroTier 等众多协议的体验。
- ZeroTier 端点与互联网之间最多只能有一层 NAT。多层 NAT 会因不同层级的状态和行为之间相互干扰而导致连接不稳定。不要使用双重 NAT。
- NAT 设备的端口映射或连接超时时间不应短于 60 秒。
- 每个由 NAT 管理的外部 IP 地址后最多放置 16,000 台设备，以确保每台设备都能映射足够数量的端口。
- 交换机和无线接入点应允许本地设备之间直接通信。关闭所有“本地隔离”功能。如果交换机支持更精细的控制，请允许本地 UDP 流量进出端口 9993。

## 配置示例 {#configuration-example}

![A RouterOS router and a mobile phone connect over the internet with UDP hole punching; both reach the ZeroTier planet servers](/img/973091414929cb14.webp)

ZeroTier 的设计目标是零配置：无需编写配置文件或提供其他节点的 IP 地址，即可启动新节点。世界上任意两台设备都能互相定位并几乎即时通信。以下示例在 RouterOS 设备上启用 ZeroTier，并将一部手机与 ZeroTier 应用连接起来。

1. 在 [my.zerotier.com](https://my.zerotier.com/) 上注册并**创建网络**（Create A Network），获取 *Network ID*，本示例中为：*1d71939404912b40*。  
   ![ZeroTier Central 网络列表，其中显示 Create A Network 按钮和网络 ID 1d71939404912b40](/img/8a1dad2da1ff845b.webp)
2. [下载](https://mikrotik.com/download)并安装 ZeroTier NPK 软件包。可在“Extra packages”中找到。将软件包上传到设备并重启。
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

6. 可能需要允许从 ZeroTier 接口到路由器的连接，以及按需允许到其他 LAN 接口的连接：

   ```ros
   /ip/firewall/filter/add action=accept chain=forward in-interface=zerotier1 place-before=0
   /ip/firewall/filter/add action=accept chain=input in-interface=zerotier1 place-before=0
   ```

7. 在智能手机或计算机上安装 ZeroTier 客户端。按照 ZeroTier 手册连接到同一网络。
8. 如果 **“Access Control”** 设置为 **“Private”**，则必须先授权节点，节点才能成为成员：  
   ![ZeroTier Central 成员列表，其中两个成员的 Auth? 复选框已勾选](/img/b58464df52d7e227.webp)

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
建议在 [ZeroTier cloud console](https://my.zerotier.com/) 中为特定内部子网指定路由，以确保从其他设备连接时能够访问这些网络。
:::

## 自托管控制器 {#self-hosted-controller}

RouterOS 路由器本身可以承载 ZeroTier 网络：`zerotier` 软件包的控制器负责接纳成员，并为其分配地址和路由，无需 ZeroTier Central。成员仍需通过 ZeroTier 的根服务器访问控制器，因此需要具备互联网访问能力。配置示例请参阅 [在 hAP ax³ 上自托管 ZeroTier 控制器](/docs/virtual-private-networks/zerotier-controller)。
