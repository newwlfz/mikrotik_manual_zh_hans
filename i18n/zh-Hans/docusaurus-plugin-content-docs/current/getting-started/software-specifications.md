---
sidebar_key: "getting-started/software-specifications"
title: "软件规格"
description: "RouterOS 软件规格：支持的硬件和需求、安装和配置方法、备份，以及防火墙、路由、MPLS、VPN、无线、DHCP、HotSpot、QoS、代理和工具的主要功能，并包括 Linux 内核版本和支持的加密算法。"
tags:
  - 'firewall'
  - 'vpn'
source: https://manual.mikrotik.com/docs/getting-started/software-specifications
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T06:46:58.961Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "软件规格"
---

本页列出 RouterOS 支持的内容：运行硬件、安装与配置方法，以及按领域划分的主要功能。部分功能取决于路由器的 CPU 架构，或需要额外软件包；详情请参阅[基于架构的功能支持](/docs/getting-started/software-specifications/feature-support-based-on-architecture)。

## 硬件支持 {#hardware-support}

**MikroTik 设备：** RouterOS 运行在预装它的 MikroTik 硬件上。即使是较旧的、已停产的 MikroTik 设备也能运行最新的 RouterOS，但性能可能有所不同。最老旧的产品线存在少数例外：RouterOS 没有针对 MIPS-LE（`mipsle`）架构的软件包，例如 RB100 系列和部分 RB700 系列设备；请检查相关设备的架构。软件兼容性或升级没有固定限制：即使设备已停产 20 年，只要内存足够且不基于 MIPS-LE CPU，仍可获得软件更新。

**第三方设备：** RouterOS 也可运行在满足以下要求的第三方设备上：

- x86 或 Ampere 驱动的 ARM CPU。
- 至少 64 MB 内存。
- 至少 64 MB 空间的 IDE、SATA、USB 或闪存存储。
- Linux 内核支持的网络卡。

有关 x86 安装的要求，请参阅 [x86 licensing](/docs/getting-started/routeros-licensing/x86)。

:::info
NVMe 存储仅在 CHR、x86、TILE 和 MMIPS 架构上受支持。详情请查看各产品的宣传册或框图。
:::

:::info
使用默认配置的 RouterOS 7 至少需要 32 MB 内存。对于更高级的配置，建议至少 64 MB。
:::

## 安装 {#installation}

- [Netinstall](/docs/getting-started/installation-and-upgrade/netinstall)：使用支持 PXE 或 EtherBoot 的网卡执行基于网络的完整安装。
- [CHR](/docs/getting-started/installation-and-upgrade/install/chr-installation)：适用于虚拟机和云实例的 RouterOS。
- [x86 安装](/docs/getting-started/installation-and-upgrade/install/x86-installation)：使用写入 CD 或 USB 驱动器的镜像进行安装。

## 配置 {#configuration}

- 基于 MAC 的初始配置访问。
- [WinBox](/docs/management-tools/winbox)：适用于 Windows、macOS 和 Linux 的图形界面配置工具。
- [WebFig](/docs/management-tools/webfig)：基于 Web 的配置接口。
- [MikroTik mobile app](/docs/management-tools/mikrotik-mobile-app)：适用于 Android 和 iOS 的配置工具。
- 集成脚本功能的命令行接口，可通过本地终端、串行控制台、Telnet 和 SSH 使用。
- API：构建自己的配置和监控应用。

## Backup/Restore

- 二进制配置[备份](/docs/getting-started/configuration-management/backup)：保存和加载。
- 以人类可读的文本格式[导出和导入配置](/docs/getting-started/configuration-management#export-the-configuration)。

## Firewall

- 有状态过滤。
- 源 NAT 和目的 NAT。
- NAT 辅助功能（FTP、TFTP、IRC、H.323、SIP、PPTP、RTSP）。
- 内部连接标记、路由标记和数据包标记。
- 按 IP 地址和地址范围、端口和端口范围、IP 协议、DSCP 等进行过滤。
- 地址列表。
- 自定义 Layer7 匹配器。
- IPv6 支持。
- PCC（每连接分类器），用于负载均衡配置。
- RAW 过滤，用于绕过连接跟踪。

## Routing

- 静态路由。
- 虚拟路由和转发（VRF）。
- 基于策略的路由。
- 接口路由。
- ECMP 路由。
- IPv4 动态路由协议：RIP、OSPFv2、BGP-4、IS-IS。
- IPv6 动态路由协议：RIPng、OSPFv3、BGP。
- 双向转发检测（BFD）。

## MPLS

- 用于 IPv4 的静态标签绑定。
- 用于 IPv4 的标签分发协议（LDP）。
- RSVP 流量工程隧道。
- 基于 MP-BGP 的自动发现和信令的 VPLS。
- 基于 MP-BGP 的 MPLS IP VPN。

## VPN

- [IPsec](/docs/virtual-private-networks/ipsec)：隧道和传输模式，证书或 PSK，AH 和 ESP 安全协议。
- 支持 IKEv2。
- 用于 IPsec 的 AES-NI 硬件加速。
- 点对点隧道：[OpenVPN](/docs/virtual-private-networks/openvpn)、[PPTP](/docs/virtual-private-networks/pptp)、[PPPoE](/docs/virtual-private-networks/pppoe)、[L2TP](/docs/virtual-private-networks/l2tp)、[SSTP](/docs/virtual-private-networks/sstp)。
- 高级 PPP 功能（MLPPP、BCP）。SSTP、PPP、PPTP、L2TP 和 PPPoE 支持 BCP。
- 简单隧道（[IPIP](/docs/virtual-private-networks/ipip)、[EoIP](/docs/virtual-private-networks/eoip)），支持 IPv4 和 IPv6。
- [6to4](/docs/virtual-private-networks/6to4) 隧道（通过 IPv4 网络传输 IPv6）。
- VLAN：支持 IEEE 802.1Q 虚拟 LAN 和 Q-in-Q。
- 基于 MPLS 的 VPN。
- [WireGuard](/docs/virtual-private-networks/wireguard)。
- [ZeroTier](/docs/virtual-private-networks/zerotier)（ARM 和 ARM64 设备）。

## 无线 {#wireless}

支持的 Wi-Fi 标准和驱动程序取决于设备；详情请参阅 [Wireless](/docs/getting-started/docs/wireless)。

- IEEE 802.11a/b/g 无线客户端和接入点。
- 支持 IEEE 802.11n。
- 使用 WiFi 驱动程序包的 IEEE 802.11ac、802.11ax 和 802.11be 设备。
- Nstreme 和 Nstreme2 专有协议。
- Nv2 协议。
- 无线分布式系统（WDS）。
- 虚拟 AP。
- WEP、WPA、WPA2 和 WPA3。
- 访问控制列表。
- 无线客户端漫游。
- WMM。
- HWMP+ 无线网状协议。
- MME 无线路由协议。

## DHCP

- 每个接口的 DHCP Server。
- DHCP Client 和 DHCP 中继。
- 静态和动态 DHCP 租约。
- RADIUS 支持。
- 自定义 DHCP 选项。
- DHCPv6 前缀委派（DHCPv6-PD）。
- DHCPv6 客户端。

## Hotspot

- 即插即用的网络接入。
- 本地网络客户端认证。
- 用户计费。
- RADIUS 认证和计费支持。

## QoS

- 支持 CIR、MIR、burst 和优先级的 Hierarchical Token Bucket（HTB）QoS 系统。
- 用于基本 QoS 的简单队列。
- 动态客户端速率均衡（PCQ）。

## Proxy

- HTTP 缓存代理服务器。
- 透明 HTTP 代理。
- 支持 SOCKS 协议。
- DNS 静态条目。
- 在独立驱动器上进行缓存。
- 父代理支持。
- 访问控制列表。
- 缓存列表。

## 工具 {#tools}

- Ping、Traceroute。
- 带宽测试、Ping 洪水。
- 数据包嗅探器、Torch。
- Telnet、SSH。
- 电子邮件和 SMS 发送工具。
- 自动脚本执行工具。
- CALEA（额外软件包）。
- 文件 Fetch 工具。
- 高级流量生成器。
- Wake on LAN（WoL）发送。

## 其他功能 {#other-features}

- SMB 文件共享。
- OpenFlow 支持（额外软件包）。
- 网桥：Spanning Tree Protocol（STP、RSTP）、网桥防火墙和 MAC NAT。
- 动态 DNS 更新工具。
- NTP 客户端和服务器，以及与 GPS 同步。
- 支持 VRRP v2 和 v3。
- SNMP。
- M3P：用于无线链路和以太网的 MikroTik Packet Packer Protocol。
- 使用 MNDP（MikroTik Neighbor Discovery Protocol）、CDP（Cisco Discovery Protocol）和 LLDP 进行邻居发现。
- RADIUS 认证和计费。
- TFTP 服务器。
- 异步串行 PPP 拨入和拨出、按需拨号。

## 内核版本 {#kernel-version}

RouterOS v7 使用 Linux 内核 5.6.3。

## 支持的加密方式 {#supported-encryptions}

RouterOS 7 用于管理网络（电信）设备。

- RouterOS 7 包含加密功能（组件），用于保障通过电信通道和设备控制通道传输的数据的安全。
- 所有加密功能（组件）均为 RouterOS 7 的组成部分，最终用户无法更改。
- RouterOS 7 供最终用户安装，无需厂商提供大量支持。
- RouterOS 7 使用以下安全协议：

| 支持的安全协议 | 加密算法 | 最大密钥长度 |
| :-- | :-- | :-- |
| IPsec | DES | 56 bit |
|  | 3DES | 168 bit |
|  | AES (CBC, CTR, GCM) | 128, 192, 256 bit |
|  | ChaCha20-Poly1305 | 256 bit |
|  | Blowfish | 448 bit |
|  | Twofish | 256 bit |
|  | Camellia | 128, 192, 256 bit |
| PPTP (with MPPE) | RC4 | 128 bit |
| L2TP (with MPPE) | RC4 | 128 bit |
| SNMP | DES | 56 bit |
|  | AES | 128, 256 bit |
| SSH | 3DES | 168 bit |
|  | AES (CBC, CTR, GCM) | 128, 192, 256 bit |
| SSTP | AES | 256 bit |
| OpenVPN | Blowfish | 128 bit |
|  | AES (CBC, GCM) | 128, 192, 256 bit |
| 用于 WinBox 连接（无名称） | AES | 128 bit |
| WEP | RC4 | 104 bit |
| WPA-TKIP | RC4 | 128 bit |
| WPA2-TKIP | RC4 | 128 bit |
| WPA-AES | AES | 128 bit |
| WPA2-AES | AES | 128, 256 bit |
| WPA3 | AES | 128, 256 bit |
| HTTPS | NULL, RC4, DES, DES40, 3DES, AES | 128, 192, 256 bit |

## 相关主题 {#related-topics}

<DocCardList />
