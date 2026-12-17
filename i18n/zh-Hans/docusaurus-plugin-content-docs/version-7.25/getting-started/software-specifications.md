---
title: "软件规格"
description: "本页概述 RouterOS 软件规格，涵盖硬件兼容性、安装方法、配置工具、备份/恢复能力、防火墙功能、路由协议，以及对 MikroTik 设备的 MPLS 支持。"
tags:
  - 'firewall'
  - 'vpn'
source: https://manual.mikrotik.com/docs/7.25/getting-started/software-specifications
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T05:43:30.311Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "软件规格"
---

## 硬件支持 {#hardware-support}

**MikroTik 制造的设备：** RouterOS 与其预装的 MikroTik 硬件兼容。即使是已停产的旧款 MikroTik 设备也可以运行最新版 RouterOS，但性能可能有所差异。最古老的部分产品线存在少数例外。RouterOS v7 并非与所有 MIPS-LE 系列设备兼容（例如 RB100 系列、部分 RB700 系列设备；请查阅目标设备的架构）。软件兼容性和升级没有固定限制。即使设备已停产 20 年，只要 RAM 充足且并非基于 MIPS-LE CPU，仍可接收软件更新。

**第三方设备：** RouterOS 还可在满足以下要求的第三方设备上运行：

- x86 或由 AMPERE 驱动的 ARM CPU。
- RAM 至少 64 MB。
- IDE、SATA、USB 和闪存存储介质，可用空间至少 64 MB。
- Linux 内核支持的网卡。

:::info
NVMe 存储仅在 CHR、x86、Tile 和 MMIPS 架构上受支持。具体信息请查阅各产品手册或框图。
:::

:::info
采用默认配置的 RouterOS 7 至少需要 32 MB 内存，但对于更复杂的配置，建议至少 64 MB。
:::

## 安装 {#installation}

- [Netinstall](/docs/getting-started/installation-and-upgrade/netinstall)：通过支持 PXE 或 EtherBoot 的网卡进行完整的网络安装。
- [CHR](/docs/getting-started/installation-and-upgrade/install/chr-installation)：用于以虚拟机方式运行的 RouterOS 版本。
- 基于 CD 的安装。

## 配置 {#configuration}

- 基于 MAC 地址的访问，用于初始配置。
- [WinBox](/docs/management-tools/winbox) – 独立的 Windows 图形界面配置工具。
- [WebFig](/docs/management-tools/webfig) - 基于 Web 的高级配置界面。
- MikroTik - [基于 Android 和 iOS 的配置工具](/docs/management-tools/mikrotik-mobile-app)。
- 功能强大的命令行配置接口，集成脚本功能，可通过本地终端、串口控制台、telnet 和 ssh 访问。
- API - 创建自定义配置和监控应用的方式。

## Backup/Restore

- 二进制配置[备份](/docs/getting-started/configuration-management/backup)的保存与加载。
- 以人类可读的文本格式进行[配置导出和导入](/docs/getting-started/configuration-management#configuration-export-and-import)。

## Firewall

- 有状态过滤。
- 源 NAT 和目标 NAT。
- NAT 辅助模块（h323、pptp、quake3、sip、ftp、irc、tftp）。
- 内部连接标记、路由标记和数据包标记。
- 按 IP 地址和地址范围、端口和端口范围、IP 协议、DSCP 等进行过滤。
- 地址列表。
- 自定义 Layer7 匹配器。
- 支持 IPv6。
- PCC：每连接分类器，用于负载均衡配置。
- RAW 过滤，用于绕过连接跟踪。

## Routing

- 静态路由。
- 虚拟路由转发（VRF）。
- 基于策略的路由。
- 接口路由。
- ECMP 路由。
- IPv4 动态路由协议：RIP v1/v2、OSPFv2、BGP v4。
- IPv6 动态路由协议：RIPng、OSPFv3、BGP。
- 双向转发检测（BFD）。

## MPLS

- IPv4 静态标签绑定。
- IPv4 标签分发协议。
- RSVP 流量工程隧道。
- 基于 MP-BGP 的 VPLS 自动发现和信令。
- 基于 MP-BGP 的 MPLS IP VPN。

## VPN

- [IPSec](/docs/virtual-private-networks/ipsec)：支持隧道模式和传输模式、证书或 PSK，以及 AH 和 ESP 安全协议。
- 支持 IKEv2。
- IPSec 支持 AES-NI 硬件加速。
- 点对点隧道（[OpenVPN](/docs/virtual-private-networks/openvpn)、[PPTP](/docs/virtual-private-networks/pptp)、[PPPoE](/docs/virtual-private-networks/pppoe)、[L2TP](/docs/virtual-private-networks/l2tp)、[SSTP](/docs/virtual-private-networks/sstp)）。
- 高级 PPP 功能（MLPPP、BCP）。
- sstp、ppp、pptp、l2tp 和 pppoe 均支持 BCP。
- 简单隧道（[IPIP](/docs/virtual-private-networks/ipip)、[EoIP](/docs/virtual-private-networks/eoip)）支持 IPv4 和 IPv6。
- [6to4](/docs/virtual-private-networks/6to4) 隧道支持（在 IPv4 网络上承载 IPv6）。
- VLAN：支持 IEEE802.1q 虚拟局域网，并支持 Q-in-Q。
- 基于 MPLS 的 VPN。
- [WireGuard](/docs/virtual-private-networks/wireguard)。
- [ZeroTier](/docs/virtual-private-networks/zerotier)。

## 无线 {#wireless}

- IEEE802.11a/b/g 无线客户端和接入点。
- 全面支持 IEEE802.11n。
- Nstreme 和 Nstreme2 专有协议。
- Nv2 协议。
- 无线分布式系统（WDS）。
- 虚拟 AP。
- WEP、WPA、WPA2。
- 访问控制列表。
- 无线客户端漫游。
- WMM。
- HWMP+ 无线 MESH 协议。
- MME 无线路由协议。

## DHCP

- 按接口配置 DHCP Server。
- DHCP Client 和中继。
- 静态和动态 DHCP 租约。
- 支持 RADIUS。
- 自定义 DHCP 选项。
- DHCPv6 前缀委派（DHCPv6-PD）。
- DHCPv6 Client。

## Hotspot

- 网络即插即用接入。
- 本地网络客户端身份验证。
- 用户计费。
- 支持 RADIUS 身份验证和计费。

## QoS

- 分层令牌桶（HTB）QoS 系统，支持 CIR、MIR、突发和优先级。
- 用于基本 QoS 实现的简单快速解决方案：Simple queues。
- 动态客户端速率均衡（PCQ）。

## Proxy

- HTTP 缓存代理服务器。
- 透明 HTTP 代理。
- 支持 SOCKS 协议。
- DNS 静态条目。
- 支持在独立驱动器上缓存。
- 支持父代理。
- 访问控制列表。
- 缓存列表。

## 工具 {#tools}

- Ping、traceroute
- 带宽测试、ping flood
- 数据包嗅探器、Torch
- Telnet、ssh
- 电子邮件和 SMS 发送工具
- 自动脚本执行工具
- CALEA
- 文件 Fetch 工具
- 高级流量生成器
- WoL（Wake on LAN）发送

## 其他功能 {#other-features}

- 支持 Samba。
- 支持 OpenFlow。
- 网桥 – Spanning Tree Protocol（STP、RSTP）、网桥防火墙和 MAC NAT。
- 动态 DNS 更新工具。
- NTP 客户端/服务器以及与 GPS 系统同步。
- 支持 VRRP v2 和 v3。
- SNMP。
- M3P - 用于无线链路和以太网的 MikroTik Packet Packer Protocol。
- MNDP - MikroTik Neighbor Discovery Protocol，支持 CDP（Cisco Discovery Protocol）。
- RADIUS 认证和计费。
- TFTP 服务器。
- 同步接口支持（仅限 Farsync 卡）（在 v5.x 中已移除）。
- 异步 – 串口 PPP 拨入/拨出、按需拨号。
- ISDN – 拨入/拨出、支持 128K 捆绑、Cisco HDLC、x75i、x75ui、x75bui 线路协议、按需拨号。

## 内核版本 {#kernel-version}

- RouterOS 6.x 版本使用 3.3.5
- RouterOS 7.x 版本使用 5.6.3

## 支持的加密方式 {#supported-encryptions}

RouterOS 7 用于管理网络（电信）设备。

- RouterOS 7 包含加密功能（组件），用于保障通过电信通道和设备控制通道传输的数据（信息）安全。
- 所有加密功能（组件）都是 RouterOS 7 不可分割的组成部分，最终用户无法更改。
- RouterOS 7 面向最终用户自行安装，无需厂商提供大量支持。
- RouterOS 7 使用以下安全协议。

| 支持的安全协议 | 加密算法 | 最大密钥长度 |
| :-- | :-- | :-- |
| <br/> IPSec | DES | 56 bit |
|  | 3DES | 168 bit |
|  | AES | 128, 192, 256 bit |
|  | Blowfish | 448 bit |
|  | Twofish | 256 bit |
|  | Camellia | 128, 192, 256 bit |
| PPTP（配合 MPPE） | RC4 | 128 bit |
| L2TP（配合 MPPE） | RC4 | 128 bit |
| SNMP | DES | 56 bit |
|  | AES | 128 bit |
| SSH | Blowfish | 128 bit |
|  | 3DES | 168 bit |
|  | AES | 128, 192, 256 bit |
| SSTP | AES | 256 bit |
|  | RC4 | 128 bit |
| 用于 WinBox 连接（未命名） | AES | 128 bit |
| WEP | RC4 | 104 bit |
| WPA-TKIP | RC4 | 128 bit |
| WPA2-TKIP | RC4 | 128 bit |
| WPA-AES | AES | 128 bit |
| WPA2-AES | AES | 128, 256 bit |
| WPA3 | AES | 128, 256 bit |
| HTTPS | NULL, RC4, DES, DES40, 3DES, AES | 128, 192, 256 bit |

## 相关主题 {#related-topics}

<DocCardList />
