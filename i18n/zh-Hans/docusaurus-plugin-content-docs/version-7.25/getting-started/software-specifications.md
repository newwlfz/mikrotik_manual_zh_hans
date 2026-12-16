---
title: "Software Specifications"
description: 'This page outlines RouterOS software specifications covering hardware compatibility, installation methods, configuration tools, backup/restore capabilities, firewall features, routing protocols, and MPLS support for MikroTik devices.'
tags:
  - 'firewall'
  - 'vpn'
source: https://manual.mikrotik.com/docs/7.25/getting-started/software-specifications
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T07:26:45.393Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

## 硬件支持 {#hardware-support}

**MikroTik 制造的设备：** RouterOS 与其预装的 MikroTik 硬件兼容。即使是已停产的旧款 MikroTik 设备也可以运行最新版 RouterOS，但性能可能有所差异。最古老的部分产品线存在少数例外。RouterOS v7 并非与所有 MIPS-LE 系列设备兼容（例如 RB100 系列、部分 RB700 系列设备；请查阅目标设备的架构）。软件兼容性和升级没有固定限制。即使设备已停产 20 年，只要 RAM 充足且并非基于 MIPS-LE CPU，仍可接收软件更新。

**第三方设备：** RouterOS 还可在满足以下要求的第三方设备上运行：

- x86 或由 AMPERE 驱动的 ARM CPU。
- RAM 至少 64 MB。
- IDE、SATA、USB 和闪存存储介质，可用空间至少 64 MB。
- Linux 内核支持的网卡。

:::info
NVMe storage is supported only for CHR, x86, Tile, and MMIPS architectures. Check each product brochure or block diagram for specific information.
:::

:::info
RouterOS 7 with default configuration requires at least 32 MB of RAM, but for more advanced configuration, we suggest at least 64 MB.
:::

## Installation

- [Netinstall](/docs/getting-started/installation-and-upgrade/netinstall): Full network-based installation from PXE- or EtherBoot-enabled network card.
- [CHR](/docs/getting-started/installation-and-upgrade/install/chr-installation): RouterOS version intended for running as a virtual machine.
- CD-based installation.

## Configuration

- MAC-based access for initial configuration.
- [WinBox](/docs/management-tools/winbox) – standalone Windows GUI configuration tool.
- [WebFig](/docs/management-tools/webfig) - advanced web-based configuration interface.
- MikroTik - [Android and iOS-based configuration tool](/docs/management-tools/mikrotik-mobile-app).
- Powerful command-line configuration interface with integrated scripting capabilities, accessible by using local terminal, serial console, telnet and ssh.
- API - the way to create your own configuration and monitoring applications.

## Backup/Restore

- Binary configuration [backup](/docs/getting-started/configuration-management/backup) saving and loading.
- [Configuration export and import](/docs/getting-started/configuration-management#configuration-export-and-import) in human-readable text format.

## Firewall

- Stateful filtering.
- Source and destination NAT.
- NAT helpers (h323, pptp, quake3, sip, ftp, irc, tftp).
- Internal connection, routing and packet marks.
- Filtering by IP address and address range, port and port range, IP protocol, DSCP and many more.
- Address lists.
- Custom Layer7 matcher.
- IPv6 support.
- PCC - per connection classifier, used in load balancing configurations.
- RAW filtering to bypass connection tracking.

## Routing

- Static routing.
- Virtual Routing and Forwarding (VRF).
- Policy based routing.
- Interface routing.
- ECMP routing.
- IPv4 dynamic routing protocols: RIP v1/v2, OSPFv2, BGP v4.
- IPv6 dynamic routing protocols: RIPng, OSPFv3, BGP.
- Bidirectional Forwarding Detection (BFD).

## MPLS

- Static Label bindings for IPv4.
- Label Distribution protocol for IPv4.
- RSVP Traffic Engineering tunnels.
- VPLS MP-BGP based autodiscovery and signaling.
- MP-BGP based MPLS IP VPN.

## VPN

- [IPSec](/docs/virtual-private-networks/ipsec) – tunnel and transport mode, certificate or PSK, AH and ESP security protocols.
- IKEv2 support.
- AES-NI hardware acceleration support for IPSec.
- Point-to-point tunneling ([OpenVPN](/docs/virtual-private-networks/openvpn), [PPTP](/docs/virtual-private-networks/pptp), [PPPoE](/docs/virtual-private-networks/pppoe), [L2TP](/docs/virtual-private-networks/l2tp), [SSTP](/docs/virtual-private-networks/sstp)).
- Advanced PPP features (MLPPP, BCP).
- BCP is supported on sstp, ppp, pptp, l2tp and pppoe.
- Simple tunnels ([IPIP](/docs/virtual-private-networks/ipip), [EoIP](/docs/virtual-private-networks/eoip)) IPv4 and IPv6 support.
- [6to4](/docs/virtual-private-networks/6to4) tunnel support (IPv6 over IPv4 network).
- VLAN – IEEE802.1q Virtual LAN support, Q-in-Q support.
- MPLS-based VPNs.
- [WireGuard](/docs/virtual-private-networks/wireguard).
- [ZeroTier](/docs/virtual-private-networks/zerotier).

## Wireless

- IEEE802.11a/b/g wireless client and access point.
- Full IEEE802.11n support.
- Nstreme and Nstreme2 proprietary protocols.
- NV2 protocol.
- Wireless Distribution System (WDS).
- Virtual AP.
- WEP, WPA, WPA2.
- Access control list.
- Wireless client roaming.
- WMM.
- HWMP+ Wireless MESH protocol.
- MME wireless routing protocol.

## DHCP

- Per interface DHCP server.
- DHCP client and relay.
- Static and dynamic DHCP leases.
- RADIUS support.
- Custom DHCP options.
- DHCPv6 Prefix Delegation (DHCPv6-PD).
- DHCPv6 Client.

## Hotspot

- Plug-n-Play access to the Network.
- Authentication of local Network Clients.
- User Accounting.
- RADIUS support for Authentication and Accounting.

## QoS

- Hierarchical Token Bucket (HTB) QoS system with CIR, MIR, burst and priority support.
- Simple and fast solution for basic QoS implementation - Simple queues.
- Dynamic client rate equalization (PCQ).

## Proxy

- HTTP caching proxy server.
- Transparent HTTP proxy.
- SOCKS protocol support.
- DNS static entries.
- Support for caching on a separate drive.
- Parent proxy support.
- Access control list.
- Caching list.

## Tools

- Ping, traceroute
- Bandwidth test, ping flood
- Packet sniffer, torch
- Telnet, ssh
- Email and SMS sending tools
- Automated script execution tools
- CALEA
- File Fetch tool
- Advanced traffic generator
- WoL (Wake on LAN) sending

## Other features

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

## Kernel version

- RouterOS version 6.x uses 3.3.5
- RouterOS version 7.x uses 5.6.3

## Supported Encryptions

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
