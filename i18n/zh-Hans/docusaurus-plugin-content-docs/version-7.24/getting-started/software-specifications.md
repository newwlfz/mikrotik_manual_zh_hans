---
title: "Software Specifications"
description: 'This page outlines RouterOS software specifications covering hardware compatibility, installation methods, configuration tools, backup/restore capabilities, firewall features, routing protocols, and MPLS support for MikroTik devices.'
tags:
  - 'firewall'
  - 'vpn'
source: https://manual.mikrotik.com/docs/7.24/getting-started/software-specifications
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T12:09:50.128Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

#### 硬件支持 {#hardware-support}

**MikroTik 自有设备：** RouterOS 与预装它的 MikroTik 硬件兼容。即使是较旧、已停产的 MikroTik 设备也能运行最新的 RouterOS，但需注意性能可能有所不同。最老的产品线存在少数例外。最新的 RouterOS v7 并非兼容所有 MIPS-LE 系列设备（例如 RB100 系列、部分 RB700 系列设备等，请查看相关设备的架构）。简而言之，软件兼容性或升级没有固定限制。即使是停产已 20 年的设备，只要 RAM 充足且不是基于 MIPS-LE CPU，仍可能收到软件更新。

**第三方设备：** 如果满足以下要求，RouterOS 也可在第三方设备上运行：

- x86 或由 AMPERE 驱动的 ARM CPU。
- 最低 64MB 的 RAM。
- IDE、SATA、USB 和闪存存储介质，至少 64MB 空间。
- Linux 内核支持的网卡。

:::info
**注意：** 仅 CHR、x86、Tile 和 MMIPS 架构支持 NVMe 存储。具体信息请参阅各产品手册或框图。
:::

:::info
**注意：** RouterOS 7 使用默认配置时至少需要 32MB 内存，但对于更高级的配置，建议至少 64MB。
:::

#### 安装 {#installation}

- [Netinstall](/docs/getting-started/installation-and-upgrade/netinstall)：通过支持 PXE 或 EtherBoot 的网卡进行完整的网络安装。
- [CHR](/docs/getting-started/installation-and-upgrade/install/chr-installation)：用于在虚拟机中运行的 RouterOS 版本。
- 基于 CD 的安装。

#### 配置 {#configuration}

- 用于初始配置的基于 MAC 的访问。
- [WinBox](/docs/management-tools/winbox)：独立的 Windows GUI 配置工具。
- [WebFig](/docs/management-tools/webfig)：基于 Web 的高级配置接口。
- MikroTik：[基于 Android 和 iOS 的配置工具](/docs/management-tools/mikrotik-mobile-app)。
- 功能强大的命令行配置接口，内置脚本功能，可通过本地终端、串行控制台、telnet 和 ssh 访问。
- API：创建自己的配置和监控应用程序的方式。

#### Backup/Restore

- 二进制配置[备份](/docs/getting-started/configuration-management/backup)的保存和加载。
- 以人类可读的文本格式进行[配置导出和导入](/docs/getting-started/configuration-management#configuration-export-and-import)。

#### Firewall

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

#### Routing

- 静态路由。
- 虚拟路由转发（VRF）。
- 基于策略的路由。
- 接口路由。
- ECMP 路由。
- IPv4 动态路由协议：RIP v1/v2、OSPFv2、BGP v4。
- IPv6 动态路由协议：RIPng、OSPFv3、BGP。
- 双向转发检测（BFD）。

#### MPLS

- IPv4 静态标签绑定。
- IPv4 标签分发协议。
- RSVP 流量工程隧道。
- 基于 MP-BGP 的 VPLS 自动发现和信令。
- 基于 MP-BGP 的 MPLS IP VPN。

#### VPN

- IPsec：隧道模式和传输模式，证书或 PSK，AH 和 ESP 安全协议。
- 支持 IKEv2。
- IPsec 支持 AES-NI 硬件加速。
- 点对点隧道（OpenVPN、PPTP、PPPoE、L2TP、SSTP）。
- 高级 PPP 功能（MLPPP、BCP）。
- BCP 支持 sstp、ppp、pptp、l2tp 和 pppoe。
- 简单隧道（IPIP、EoIP）支持 IPv4 和 IPv6。
- 支持 6to4 隧道（在 IPv4 网络上传输 IPv6）。
- VLAN：支持 IEEE802.1q 虚拟局域网，支持 Q-in-Q。
- 基于 MPLS 的 VPN。
- WireGuard。
- ZeroTier。

#### 无线 {#wireless}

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

#### DHCP

- 按接口配置 DHCP Server。
- DHCP Client 和中继。
- 静态和动态 DHCP 租约。
- 支持 RADIUS。
- 自定义 DHCP 选项。
- DHCPv6 前缀委派（DHCPv6-PD）。
- DHCPv6 Client。

#### Hotspot

- 网络即插即用接入。
- 本地网络客户端身份验证。
- 用户计费。
- 支持 RADIUS 身份验证和计费。

#### QoS

- 分层令牌桶（HTB）QoS 系统，支持 CIR、MIR、突发和优先级。
- 用于基本 QoS 实现的简单快速解决方案：Simple queues。
- 动态客户端速率均衡（PCQ）。

#### Proxy

- HTTP 缓存代理服务器。
- 透明 HTTP 代理。
- 支持 SOCKS 协议。
- DNS 静态条目。
- 支持在独立驱动器上缓存。
- 支持父代理。
- 访问控制列表。
- 缓存列表。

#### Tools

- Ping, traceroute
- Bandwidth test, ping flood
- Packet sniffer, torch
- Telnet, ssh
- E-mail and SMS sending tools
- Automated script execution tools
- CALEA
- File Fetch tool
- Advanced traffic generator
- WoL (Wake on LAN) sending

#### Other features

- Samba support.
- OpenFlow support.
- Bridging – spanning tree protocol (STP, RSTP), bridge firewall and MAC natting.
- Dynamic DNS update tool.
- NTP client/server and synchronization with GPS system.
- VRRP v2 and v3 support.
- SNMP.
- M3P - MikroTik Packet Packer Protocol for wireless links and Ethernet.
- MNDP - MikroTik Neighbor Discovery Protocol, supports CDP (Cisco Discovery Protocol).
- RADIUS authentication and accounting.
- TFTP server.
- Synchronous interface support (Farsync cards only) (Removed in v5.x).
- Asynchronous – serial PPP dial-in/dial-out, dial on demand.
- ISDN – dial-in/dial-out, 128K bundle support, Cisco HDLC, x75i, x75ui, x75bui line protocols, dial on demand.

#### Kernel version

- RouterOS version 6.x uses 3.3.5
- RouterOS version 7.x uses 5.6.3

#### Supported Encryptions

RouterOS 7 is used for the management of network (telecommunication) devices.

- RouterOS 7 includes encryption features (components), intended for data (information) security, passed through telecommunication channels and device control channels.
- All encryption features (components) are an integral part of RouterOS 7 and can not be changed by the end-users.
- RouterOS 7 is intended for installation by end-users without significant support from the vendor.
- RouterOS 7 uses the following security protocols.

| Supported security protocol | Encryption algorithm | Maximum key length |
| :-- | :-- | :-- |
| <br/> IPSec | DES | 56 bit |
|  | 3DES | 168 bit |
|  | AES | 128, 192, 256 bit |
|  | Blowfish | 448 bit |
|  | Twofish | 256 bit |
|  | Camellia | 128, 192, 256 bit |
| PPTP (with MPPE) | RC4 | 128 bit |
| L2TP (with MPPE) | RC4 | 128 bit |
| SNMP | DES | 56 bit |
|  | AES | 128 bit |
| SSH | Blowfish | 128 bit |
|  | 3DES | 168 bit |
|  | AES | 128, 192, 256 bit |
| SSTP | AES | 256 bit |
|  | RC4 | 128 bit |
| Used in WinBox connection (nameless) | AES | 128 bit |
| WEP | RC4 | 104 bit |
| WPA-TKIP | RC4 | 128 bit |
| WPA2-TKIP | RC4 | 128 bit |
| WPA-AES | AES | 128 bit |
| WPA2-AES | AES | 128, 256 bit |
| WPA3 | AES | 128, 256 bit |
| HTTPS | NULL, RC4, DES, DES40, 3DES, AES | 128, 192, 256 bit |

## Related topics

<DocCardList />
