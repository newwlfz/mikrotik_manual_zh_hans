---
title: "DHCP"
description: 'How DHCP and DHCPv6 work in RouterOS: address assignment, leases and renewal, conflict checks, client identification, options and relays, and which RouterOS component to use: the DHCP client, server and relay for IPv4, and the DHCPv6 client, server and relay for IPv6.'
tags:
  - 'dhcp'
  - 'dhcpv6'
source: https://manual.mikrotik.com/docs/7.25/network-management/dhcp
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T07:43:09.459Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

动态主机配置协议（DHCP）会自动向主机分配 IP 地址和其他网络设置，因此无需手动配置主机。DHCP 服务器管理一组地址，并在限定时间内将这些地址连同子网掩码、默认网关和 DNS 服务器等设置一起租用给客户端。

RouterOS 按照 RFC 2131 实现 IPv4 的 DHCP，按照 RFC 8415 实现 DHCPv6，并分别为二者提供客户端、服务器和中继。

## RouterOS components

| 组件 | 菜单 | 用途 |
| :-- | :-- | :-- |
| [DHCP client](/docs/network-management/dhcp/client) | `/ip/dhcp-client` | 为接口获取 IPv4 地址和网络设置，例如从 ISP 获取。 |
| [DHCP server](/docs/network-management/dhcp/server) | `/ip/dhcp-server` | 为本地网络中的主机分配 IPv4 地址和网络设置。 |
| [DHCP relay](/docs/network-management/dhcp/relay) | `/ip/dhcp-relay`, `/ipv6/dhcp-relay` | 将客户端请求转发到另一网络中的 DHCP 或 DHCPv6 服务器。 |
| [DHCPv6 client](/docs/network-management/dhcp/dhcpv6-client) | `/ipv6/dhcp-client` | 获取 IPv6 地址或委派的 IPv6 前缀，例如从 ISP 获取。 |
| [DHCPv6 server](/docs/network-management/dhcp/dhcpv6-server) | `/ipv6/dhcp-server` | 向客户端委派 IPv6 前缀或分配 IPv6 地址。 |

## 客户端如何获取地址 {#how-a-client-gets-an-address}

没有 IP 地址的主机无法发送或接收普通的单播 IP 流量，因此最初的 DHCP 消息都是广播。客户端从 UDP 端口 68 向服务器监听的端口 67 发送。获取地址需要经过四条消息（RFC 2131 第 3.1 节）：

```mermaid
sequenceDiagram
    participant C as DHCP client
    participant S as DHCP server
    C->>S: DHCPDISCOVER (broadcast)
    S->>C: DHCPOFFER (offered address and settings)
    C->>S: DHCPREQUEST (broadcast, names the chosen server)
    S->>C: DHCPACK (address, lease time and settings)
```

1. 客户端广播 DHCPDISCOVER 消息，以查找网络中的服务器。
2. 每台能够为客户端提供服务的服务器都会回复 DHCPOFFER 消息，其中包含建议的 IP 地址和设置。
3. 客户端选择一个提议，并广播 DHCPREQUEST 消息以标识所选服务器。其他服务器发现自己的提议未被接受，便将所提供的地址归还到各自的地址池。
4. 所选服务器通过 DHCPACK 消息进行确认，客户端随后配置该地址。如果该地址不再可用，服务器则改为回复 DHCPNAK，客户端会重新开始。

在客户端配置好其地址之前，服务器要么广播其回复，要么以单播方式将其发送到客户端的 MAC 地址和所提议的 IP 地址。无法接收此类单播回复的客户端会在其消息中设置广播标志，服务器随后便广播其回复（RFC 2131 第 4.1 节）。在 RouterOS 中，DHCP Client 的 `use-broadcast` 属性控制该标志，而 DHCP Server 的 `always-broadcast` 属性使服务器无论该标志如何都广播其回复。

### 地址冲突检查 {#address-conflict-checks}

在使用地址之前，双方都会检查该地址是否空闲（RFC 2131 第 2.2 节）：

- 服务器应在提供地址之前探测该地址，例如发送 ICMP 回显请求。当启用 `conflict-detection`（默认启用）时，RouterOS DHCP 服务器会在提供地址之前，针对该地址发送 ARP 请求和 ICMP 回显请求。如果另一台主机应答，服务器会记录一条警告，在租期内将该地址保留为 `conflict` 状态的租约，并从地址池中提供另一个空闲地址。当另一台主机不再应答时，`check-status` 租约命令会释放该地址。静态租约的地址不会被探测，即使其他主机正在使用这些地址也会照常分配。
- 客户端应在配置地址之前检查所提供的地址，例如使用 ARP。如果另一台主机已在使用该地址，客户端会发送 DHCPDECLINE 消息并重新开始。RouterOS DHCP 服务器会将客户端拒绝的租约显示为 `declined` 状态；正常运行时不会出现这种情况。

## 租约与续租 {#leases-and-renewal}

地址以租约方式分配，而非永久分配。服务器会告知客户端租约的持续时间，客户端必须在租约到期前续租才能保留该地址。RFC 2131（第 4.4.5 节）为此定义了两个定时器，服务器也可以显式设置这两个定时器：

- **T1**，默认为租期的 50%：客户端以单播方式向发放该租约的服务器发送 DHCPREQUEST 消息（续租）。服务器确认后，租约即被延长。
- **T2**，默认为租期的 87.5%：如果服务器尚未应答，客户端会广播 DHCPREQUEST 消息，因此任何服务器都可以延长租约（重新绑定）。
- 如果租约到期而未延长，客户端会停止使用该地址，并重新从 DHCPDISCOVER 消息开始。

例如，RouterOS DHCP server 的默认租期为 30 分钟，使用默认计时器的客户端会在 15 分钟后续租，并在 26 分 15 秒后开始重新绑定。RouterOS DHCP client 的 `status` 属性显示客户端处于这些阶段中的哪一个。

不再需要其地址的客户端可以通过 DHCPRELEASE 消息提前归还该地址。RouterOS DHCP client 的 `release` 命令可执行此操作。

## 客户端标识 {#client-identification}

当客户端续租，或在重启后请求地址时，服务器需要再次识别该客户端。客户端若发送客户端标识符选项（option 61），则以该选项标识自身；否则以硬件（MAC）地址标识（RFC 2131 第 4.2 节）。

RouterOS DHCP server 默认同时使用这两种标识来识别客户端（`dynamic-lease-identifiers`），静态租约既可绑定到 MAC 地址，也可绑定到客户端标识符。RouterOS DHCP client 默认根据其 MAC 地址发送客户端标识符，也可以改为发送基于路由器 DHCP Unique Identifier（DUID）的标识符，如 RFC 4361 所述；该标识符与 DHCPv6 client 使用的标识符相同。

## 选项 {#options}

除 IP 地址本身外，所有设置都包含在选项中，每个选项由一个编号标识（RFC 2132）。常用选项：

| 代码 | 选项 |
| --: | :-- |
| 1 | 子网掩码 |
| 3 | 路由器（默认网关） |
| 6 | DNS 服务器 |
| 12 | 主机名 |
| 15 | 域名 |
| 42 | NTP 服务器 |
| 43 | 供应商特定信息 |
| 51 | 租约时间 |
| 54 | 服务器标识符 |
| 55 | 参数请求列表 |
| 60 | 供应商类标识符 |
| 61 | 客户端标识符 |
| 82 | 中继代理信息 |
| 121 | 无类静态路由 |

客户端在参数请求列表（选项 55）中列出其需要的选项，服务器则返回这些选项的值。当服务器发送无类静态路由（选项 121）时，客户端会忽略路由器选项（选项 3），因此默认路由也必须包含在选项 121 中（RFC 3442）。RouterOS DHCP Client 默认遵循此规则；使用 `add-default-route=special-classless` 时，它会同时安装无类路由和来自选项 3 的默认路由。

RouterOS DHCP Server 会发送匹配的网络（`/ip/dhcp-server/network`）的设置，还可定义其他自定义选项，请参阅 [DHCP 选项](/docs/network-management/dhcp/server#dhcp-options)。

## DHCP relay

DHCP 广播不会跨越路由器，因此 DHCP Server 只能收到与其直接相连的网络中的客户端消息。若要为其他网络提供服务，需要在客户端所在网络的路由器上运行 DHCP Relay。中继会接收客户端广播，并将其作为单播消息转发给一个或多个 DHCP Server（RFC 2131，第 4.1 节）。

中继会将其在客户端网络上的自身地址写入每个转发消息的网关地址字段（`giaddr`），服务器则会将回复发送回该地址。中继还可以添加中继代理信息选项（option 82，RFC 3046），以告知服务器该请求来自哪个端口或电路。

在 RouterOS 中，中继会将其 `local-address` 写入 `giaddr`；如果未设置 `local-address`，则写入其接口的地址。当 DHCP Server 的 `relay` 属性与该地址匹配，或设置为 `255.255.255.255` 以接受任意中继时，该 DHCP Server 会应答中继请求，并从自己的地址池中分配地址。完整示例请参阅 [DHCP relay](/docs/network-management/dhcp/relay)。

## DHCPv6

DHCPv6（RFC 8415）在 IPv6 中承担相同的作用，但工作方式在多个方面有所不同：

- Clients send their messages from their link-local address to the All_DHCP_Relay_Agents_and_Servers multicast address, `ff02::1:2`. Clients use UDP port 546 and servers use port 547.
- A client gets its configuration with Solicit, Advertise, Request and Reply messages. With Rapid Commit, Solicit and Reply are enough.
- Each device has a DHCP Unique Identifier (DUID), and each identity association of a client has an identity association identifier (IAID). The server identifies a client binding by DUID and IAID, not by MAC address.
- A client can request addresses (IA_NA) and delegated prefixes (IA_PD). With prefix delegation, a router receives a whole prefix, for example a /56 or /60 from an ISP, and uses it to number its own networks.
- DHCPv6 does not provide a default gateway. Hosts learn their default router from router advertisements (RFC 4861). The managed (M) and other configuration (O) flags in the router advertisements tell hosts whether to use DHCPv6 for addresses or only for other settings. In RouterOS, these flags are the `managed-address-configuration` and `other-configuration` properties of [`/ipv6/nd`](/docs/cli-reference/ipv6/nd). The RouterOS DHCPv6 client can optionally add a default route towards the server with `add-default-route`.

For address autoconfiguration without DHCPv6, see [IPv6 Neighbor Discovery](/docs/getting-started/networking-fundamentals/ipv6-neighbor-discovery). For prefix delegation over PPPoE, see [IPv6 PD over PPP](/docs/virtual-private-networks/pppoe/ipv6-pd-over-ppp).
