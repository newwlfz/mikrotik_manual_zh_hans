---
sidebar_key: "virtual-private-networks"
title: "虚拟专用网络"
description: "RouterOS 的 VPN 和隧道类型以及各自的使用场景：WireGuard、IPsec、L2TP、SSTP、OpenVPN、PPPoE、GRE、IPIP、EoIP、6to4、ZeroTier 和 PPTP。"
tags:
  - 'vpn'
  - 'ipsec'
  - 'openvpn'
source: https://manual.mikrotik.com/docs/virtual-private-networks
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
sidebar_label: "虚拟专用网络"
---

RouterOS 提供多种方式，可通过另一个网络连接网络和远程用户。有些方式会加密流量，有些只负责承载流量，因此请根据需求选择：

| 需求 | 使用 |
| :-- | :-- |
| 以强加密和最少的配置连接两个站点或远程用户 | [WireGuard](./virtual-private-networks/wireguard.md) |
| 使用标准的加密 VPN 连接其他厂商的设备和服务 | [IPsec](./virtual-private-networks/ipsec.md) |
| 使用内置在 Windows 和其他系统中的客户端，让远程用户凭用户名和密码访问 | [L2TP](./virtual-private-networks/l2tp.md) 配合 IPsec，或 [SSTP](./virtual-private-networks/sstp.md) |
| 在只有 Web 流量能通过防火墙的环境中为远程用户提供访问 | [SSTP](./virtual-private-networks/sstp.md)，或基于 TCP 的 [OpenVPN](./virtual-private-networks/openvpn.md) |
| 为 OpenVPN 客户端提供服务或连接 OpenVPN 客户端 | [OpenVPN](./virtual-private-networks/openvpn.md) |
| 连接以太网上的用户，或连接到互联网服务提供商 | [PPPoE](./virtual-private-networks/pppoe.md) |
| 在两个路由器之间承载 IP 数据包，可不加密或叠加 IPsec | [GRE](./virtual-private-networks/gre.md)、[IPIP](./virtual-private-networks/ipip.md) |
| 在两个站点之间承载以太网帧 | [EoIP](./virtual-private-networks/eoip.md)，或 [L2TP](./virtual-private-networks/l2tp.md) 页面上的 L2TP Ether |
| 在 IPv4 网络上承载 IPv6 | [6to4](./virtual-private-networks/6to4.md) |
| 加入 ZeroTier 网络 | [ZeroTier](./virtual-private-networks/zerotier.md) |
| 在路由器上托管自己的 ZeroTier 网络 | [在 hAP ax³ 上自托管 ZeroTier 控制器](./virtual-private-networks/zerotier-controller.md) |

[PPTP](./virtual-private-networks/pptp.md) 是加密强度较弱的旧协议。仅在设备没有其他选择时使用。

L2TP、SSTP、OpenVPN、PPPoE 和 PPTP 服务器的用户位于同一个数据库中：请参阅 [PPP AAA](./authentication-authorization-accounting/ppp-aaa.md)。

<DocCardList />
