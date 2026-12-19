---
sidebar_key: "system-information-and-utilities/services"
sidebar_position: 14
title: "服务"
description: "`/ip/service` 菜单列出了 RouterOS 的管理服务（WinBox、SSH、Telnet、FTP、Web 服务器、API），以及其他功能和 Container 所监听的端口。本页说明如何查看路由器监听的内容、将服务限制到可信地址、将其迁移到管理 VRF，并列出 RouterOS 使用的端口和 IP 协议。"
tags:
  - 'ip-services'
  - 'firewall'
source: https://manual.mikrotik.com/docs/system-information-and-utilities/services
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T10:43:40.281Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "服务"
---

`/ip/service` 菜单列出了路由器为管理和访问提供的服务：WinBox、SSH、Telnet、FTP、Web 服务器、API 和反向代理。每项服务都有一个端口、接受客户端连接的地址和 VRF，对于 TLS 服务还包括证书。无法添加服务，只能修改、禁用和启用现有服务。

同一菜单还会显示动态条目：其他功能和 Container 监听的端口，以及路由器服务上已建立的连接。使用该列表可查看路由器上已开放的端口，以及防火墙需要允许或阻止的内容。

有关应禁用哪些服务以及如何通过防火墙或 VPN 保护管理访问的建议，请参阅 [保护路由器](/docs/getting-started/securing-your-router#management-service-ports)。

| 服务 | 默认端口 | 用途 |
| :-- | :-- | :-- |
| `ftp` | 21 | 与路由器存储之间传输 FTP 文件 |
| `ssh` | 22 | SSH 访问 |
| `telnet` | 23 | Telnet 访问 |
| `www` | 80 | 通过 HTTP 提供 Web 服务器：WebFig、REST API 和图表 |
| `www-ssl` | 443 | 通过 HTTPS 提供 Web 服务器；需要证书，请参阅[启用 HTTPS](/docs/management-tools/webfig#enable-https) |
| `winbox` | 8291 | [WinBox](/docs/management-tools/winbox)、MikroTik 移动应用和 The Dude |
| `api` | 8728 | [API](/docs/developer-guides/api) |
| `api-ssl` | 8729 | 基于 TLS 的 API |
| `reverse-proxy` | 443 | [反向代理](/docs/network-management/proxy/reverse-proxy)；仅在至少存在一条已启用规则时监听 |

## 查看路由器在监听哪些端口 {#see-what-the-router-listens-on}

动态条目显示 RouterOS 功能模块和 Container 所监听的端口，以及到路由器各项服务的已打开连接：

```ros
/ip/service/print where dynamic
```

```text
Flags: D - DYNAMIC; c - CONNECTION
Columns: NAME, PORT, PROTO, LOCAL, REMOTE
#    NAME       PORT  PROTO  LOCAL          REMOTE
3 Dc ssh          22  tcp    192.168.88.1   192.168.88.10:53163
4 D  resolver     53  tcp
5 D  resolver     53  udp
0 D  btest      2000  tcp
1 D  discover   5678  udp
2 D  cloud     54103  udp
```

- 仅带有 `D` 标志的条目是某项功能所监听的端口。`NAME` 是功能或程序名，例如 DNS 服务器的 `resolver`、[带宽测试](/docs/diagnostics-monitoring-and-troubleshooting/bandwidth-test)服务器的 `btest`、[邻居发现](/docs/system-information-and-utilities/neighbor-discovery)的 `discover`，以及 [MikroTik cloud](/docs/network-management/cloud/communication-mikrotik-cloud-servers) 服务用于与云服务器通信的本地端口的 `cloud`。
- 带有 `c` 标志的条目是到某个服务的已打开连接。`LOCAL` 是路由器的地址，`REMOTE` 是客户端的地址和端口。
- Container 所监听的端口还会显示 `NETNS` 和 `CONTAINER` 列：网络命名空间和 Container 的名称。

当某项功能开始监听时，就会出现相应的条目。例如，在 [`/ip/dns`](/docs/network-management/dns) 中设置 `allow-remote-requests=yes` 后，53 端口上的 `resolver` 条目就会出现。路由器会在动态条目的端口以及已启用服务的端口（`/ip/service/print` 中没有 `X` 标志的条目）上接受连接。没有端口的 IP 协议（如 GRE 或 OSPF）不在该列表中；本页末尾的表格列出了它们。功能模块等待客户端连接的端口（如 `resolver` 或 `btest`），就是防火墙 input 链必须对需要它们的客户端放行、对其他所有客户端阻断的端口；默认防火墙已从互联网方向丢弃了到这些端口的连接。无法在 `/ip/service` 中修改动态条目；请改为在功能自身的菜单中修改或禁用该功能。

## 限制可以使用服务的来源 {#limit-who-can-use-a-service}

要仅接受来自 LAN 和 VPN 客户端的 WinBox 与 SSH 连接：

```ros
/ip/service/set winbox,ssh available-from=192.168.88.0/24,10.8.0.0/24
/ip/service/print proplist=name,port,available-from where !dynamic
```

```text
Flags: X - DISABLED, I - INVALID
Columns: NAME, PORT, AVAILABLE-FROM
 #   NAME           PORT  AVAILABLE-FROM
 6   ftp              21
 7   ssh              22  192.168.88.0/24
                          10.8.0.0/24
 8   telnet           23
 9   www              80
10 X www-ssl         443
11   reverse-proxy   443
12   winbox         8291  192.168.88.0/24
                          10.8.0.0/24
13   api            8728
14   api-ssl        8729
```

`available-from` 接受一个 IPv4 和 IPv6 前缀列表，例如 `10.5.101.0/24,2001:db8:fade::/64`。空列表表示任意地址。仅包含 IPv4 前缀的列表会拒绝所有 IPv6 客户端；请添加需要访问的 IPv6 前缀。

:::warning
请包含你管理路由器时使用的地址。更改后，路由器会拒绝来自其他地址的新连接，包括你下次登录所用的地址（如果该地址不在列表中）。
:::

来自其他地址的客户端仍可建立 TCP 连接，随后路由器会在不向该客户端提供服务的情况下关闭连接，因此端口扫描仍会发现该端口处于开放状态。`available-from` 适合在可信网络内限制访问。若要阻止来自互联网和其他不可信网络的访问，请在防火墙 input 链中丢弃相应流量，详情请参阅[保护路由器](/docs/getting-started/securing-your-router#securing-access-to-the-device)。

## 在 VRF 中运行管理服务 {#run-management-services-in-a-vrf}

管理 VRF 可将管理访问与路由器所服务的网络隔离开来。若要让 WinBox 和 SSH 仅通过专用的管理端口 `ether5`（该端口具有管理地址，例如 10.99.0.1/24）可用：

```ros
/ip/vrf/add name=mgmt interfaces=ether5
/ip/service/set winbox,ssh vrf=mgmt
```

服务仅在其所属的 VRF 中监听。完成上述更改后，路由器将拒绝通过主路由表中的地址发起的 WinBox 和 SSH 连接，并仅通过 `ether5` 提供这些服务。有关 VRF 的更多信息，请参阅 [VRF](/docs/user-guides/routing-and-networking-protocols/vrf)。

:::warning
更改后，只能通过 VRF 的接口访问 WinBox 和 SSH。通过其他接口进入的会话，或在 `ether5` 加入 VRF 之前通过它建立的会话，都会被切断。请同时运行这两条命令，通过 `ether5` 重新连接，并保留另一种登录方式，例如 MAC WinBox。
:::

## 在 WinBox 中管理服务 {#manage-services-in-winbox}

打开 **IP > Services**。列表中也可能显示动态监听器和活动连接；请打开可配置的服务行（例如 `winbox`），而不是动态连接条目。使用 **Find** 按名称查找服务。

1. 在服务对话框中检查 **Port**。更改它会改变客户端连接时必须使用的端口。
2. 使用 **Available From** 旁边的 **+** 控件输入应具有访问权限的客户端地址或子网，然后选择 **OK**。在限制你当前连接所使用的服务之前，请先加入管理计算机的地址。空列表不会限制客户端地址。

![WinBox IP Service dialog for the winbox service](/img/a78155bbd65df0ef.webp)

要在不更改端口的情况下关闭未使用的服务，请在 Services 列表中选择该服务所在的行，然后选择 **Disable**。要重新开启该服务，请选择 **Enable**。

## Web 服务器 {#web-server}

Web 服务器为其各部分提供了单独的设置：主页、WebFig、图表、REST API，以及 CRL、SCEP 和 ACME 端点。`-plain` 设置控制 HTTP 连接（`www` 服务），`-secure` 设置控制 HTTPS 连接（`www-ssl` 服务）。所有部分默认启用。有关这些设置，请参阅 [`/ip/service/webserver` CLI 参考](/docs/cli-reference/ip/service/webserver)。

## 协议和端口 {#protocols-and-ports}

以下表格列出了 RouterOS 使用的端口和 IP 协议。大多数端口是路由器在启用相应功能时监听的端口。有些是客户端端口：DHCP 客户端在 UDP 端口 68 上接收回复，DHCPv6 客户端则在 UDP 端口 546 上接收回复。FTP 服务器不监听 TCP 端口 20：在主动模式下，其数据连接由该端口发起。对于 [OpenFlow](/docs/network-management/openflow)，路由器会连接到控制器，地址和端口由 `/openflow` 中的 `controllers` 设置，例如 TCP 端口 6653，并且不监听任何端口。

### TCP ports

| Port | Used by |
| :-- | :-- |
| 21 | FTP (`ftp` service) |
| 22 | SSH (`ssh` service) |
| 23 | Telnet (`telnet` service) |
| 53 | [DNS](/docs/network-management/dns) server, when `allow-remote-requests=yes` |
| 80 | HTTP (`www` service) |
| 179 | [BGP](/docs/user-guides/routing-and-networking-protocols/unicast/bgp) |
| 443 | HTTPS (`www-ssl` service) and the [reverse proxy](/docs/network-management/proxy/reverse-proxy) (`reverse-proxy` service) |
| 646 | [LDP](/docs/user-guides/routing-and-networking-protocols/mpls/ldp) transport session |
| 1080 | [SOCKS](/docs/network-management/socks) proxy |
| 1194 | [OpenVPN](/docs/virtual-private-networks/openvpn) server |
| 1723 | [PPTP](/docs/virtual-private-networks/pptp) server |
| 2000 | [Bandwidth test](/docs/diagnostics-monitoring-and-troubleshooting/bandwidth-test) server |
| 2828 | [UPnP](/docs/firewall-and-quality-of-service/upnp) control, on the internal interfaces |
| 5246 | [CAPsMAN](/docs/wireless/wifi/capsman) control for WiFi |
| 8080 | [Web proxy](/docs/network-management/proxy/web-proxy), default port |
| 8291 | [WinBox](/docs/management-tools/winbox) (`winbox` service) |
| 8728 | [API](/docs/developer-guides/api) (`api` service) |
| 8729 | API over TLS (`api-ssl` service) |

### UDP ports

| Port | Used by |
| :-- | :-- |
| 53 | [DNS](/docs/network-management/dns) server, when `allow-remote-requests=yes` |
| 67 | [DHCP server](/docs/network-management/dhcp/server) |
| 68 | [DHCP client](/docs/network-management/dhcp/client) (client port) |
| 69 | [TFTP](/docs/system-information-and-utilities/tftp) server |
| 123 | [NTP](/docs/system-information-and-utilities/ntp) server |
| 161 | [SNMP](/docs/diagnostics-monitoring-and-troubleshooting/snmp) |
| 500 | IKE for [IPsec](/docs/virtual-private-networks/ipsec) |
| 520 | [RIP](/docs/user-guides/routing-and-networking-protocols/unicast/rip) |
| 521 | RIPng |
| 546 | [DHCPv6 client](/docs/network-management/dhcp/dhcpv6-client) (client port) |
| 547 | [DHCPv6 server](/docs/network-management/dhcp/dhcpv6-server) |
| 646 | [LDP](/docs/user-guides/routing-and-networking-protocols/mpls/ldp) hello messages |
| 1701 | [L2TP](/docs/virtual-private-networks/l2tp) |
| 1900 | [UPnP](/docs/firewall-and-quality-of-service/upnp) discovery (SSDP), on the internal interfaces |
| 3799 | [RADIUS](/docs/authentication-authorization-accounting/radius) incoming requests (CoA and disconnect) |
| 4500 | IPsec NAT traversal |
| 5246 | CAPsMAN control, for [WiFi](/docs/wireless/wifi/capsman) and for [legacy wireless](/docs/wireless/abgn/capsman/ap-controller-capsman) |
| 5247 | CAPsMAN data, for legacy wireless |
| 5248 | [CAPsMAN](/docs/wireless/wifi/capsman) data for WiFi, when client traffic is processed on CAPsMAN |
| 5350 | [NAT-PMP](/docs/firewall-and-quality-of-service/nat-pmp) announcements, which the router sends to clients at 224.0.0.1 |
| 5351 | [NAT-PMP](/docs/firewall-and-quality-of-service/nat-pmp) server |
| 5678 | MikroTik Neighbor Discovery Protocol ([MNDP](/docs/system-information-and-utilities/neighbor-discovery)) |
| 20561 | MAC Telnet, MAC WinBox and MAC ping ([MAC server](/docs/management-tools/mac-server)) |
| `listen-port` | [WireGuard](/docs/virtual-private-networks/wireguard): the port set on each interface |

:::note
MAC Telnet、MAC WinBox 和 MAC ping 工作在二层：数据包发往路由器的 MAC 地址，并携带 IP 地址 0.0.0.0 和 255.255.255.255。IP 防火墙不会阻止它们：即使过滤规则丢弃 UDP 端口 20561，MAC 服务器仍会应答。要限制 MAC 访问，请在 [`/tool/mac-server`](/docs/management-tools/mac-server) 中设置 `allowed-interface-list`。
:::

### IP protocols

| Protocol | Used by |
| :-- | :-- |
| 1 | ICMP |
| 2 | IGMP ([IGMP proxy](/docs/user-guides/routing-and-networking-protocols/multicast/igmp-proxy)) |
| 4 | [IPIP](/docs/virtual-private-networks/ipip) tunnels |
| 41 | IPv6 encapsulation ([6to4](/docs/virtual-private-networks/6to4)) |
| 46 | RSVP for [MPLS traffic engineering](/docs/user-guides/routing-and-networking-protocols/mpls/traffic-eng) |
| 47 | GRE: [PPTP](/docs/virtual-private-networks/pptp), [EoIP](/docs/virtual-private-networks/eoip) and [GRE](/docs/virtual-private-networks/gre) tunnels |
| 50 | ESP for [IPsec](/docs/virtual-private-networks/ipsec) |
| 51 | AH for IPsec |
| 58 | ICMPv6, including IPv6 Neighbor Discovery |
| 89 | [OSPF](/docs/user-guides/routing-and-networking-protocols/unicast/ospf) |
| 103 | PIM ([PIM-SM](/docs/user-guides/routing-and-networking-protocols/multicast/pim-sm)) |
| 112 | [VRRP](/docs/high-availability-solutions/vrrp) |

有关所有属性，请参阅 CLI 参考中的 [`/ip/service`](/docs/cli-reference/ip/service) 和 [`/ip/service/webserver`](/docs/cli-reference/ip/service/webserver)。
