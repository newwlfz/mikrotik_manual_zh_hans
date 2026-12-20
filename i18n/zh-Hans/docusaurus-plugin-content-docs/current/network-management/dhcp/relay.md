---
sidebar_key: "network-management/dhcp/relay"
sidebar_position: 3
title: "DHCP Relay"
description: "DHCP Relay 将客户端发出的 DHCP 和 DHCPv6 请求转发到另一网络中的 DHCP Server，并可选支持中继代理信息（option 82）和 VRF。"
tags:
  - 'dhcp'
  - 'dhcpv6'
source: https://manual.mikrotik.com/docs/network-management/dhcp/relay
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-20T11:29:26.667Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

DHCP Relay 会将某个网络中的 DHCP Client 请求转发到另一个网络中的 DHCP Server，并将回复送回客户端。当一台集中式 DHCP Server 为多个与其并非直接相连的网络提供服务时，可使用 DHCP Relay。关于 DHCP Relay 与 DHCP Server 如何协同工作，请参阅 [DHCP 概念](/docs/network-management/dhcp)。

## DHCPv4 Relay

**Sub-menu:** `/ip/dhcp-relay`

DHCP Relay 在其接口上监听 DHCP 请求，并将每个请求转发给 `dhcp-server` 中列出的所有 DHCP Server；它不会从中选择一个。它将 `local-address`（若未设置 `local-address`，则为其接口的地址）写入所转发请求的网关地址字段（`giaddr`）。DHCP Server 将回复发送到该地址，并利用该地址区分不同的 DHCP Relay：将服务器的 `relay` 属性设置为该 DHCP Relay 的地址，如下例所示。新建的 DHCP Relay 默认处于禁用状态，请在添加后启用。

DHCP Relay 的所有属性均在 [`/ip/dhcp-relay`](/docs/cli-reference/ip/dhcp-relay) CLI 参考中说明。

### Relay agent information (option 82)

使用 `add-relay-info=yes` 时，DHCP Relay 会向转发的请求添加中继代理信息选项（option 82）。circuit ID 是接收请求的 DHCP Relay 接口的 MAC 地址，remote ID 是客户端的 MAC 地址，或 `relay-info-remote-id` 中设置的文本。

RouterOS DHCP Server 会在租约中显示以下值（`active-agent-circuit-id` 和 `active-agent-remote-id` 为十六进制形式，`active-agent-circuit-id-ascii` 和 `active-agent-remote-id-ascii` 为可读文本），并将它们传递给租约脚本。即使客户端的 MAC 地址不同，静态租约也可通过它们（`agent-circuit-id`、`agent-remote-id`）匹配客户端；启用 `dynamic-lease-identifiers=opt-82` 后，服务器仅通过 option 82 识别客户端。

### 配置示例 {#configuration-example}

在此示例中，一台路由器 DHCP-Server 为两个网络 192.168.1.0/24 和 192.168.2.0/24 分配地址，这两个网络位于另一台路由器 DHCP-Relay 之后。

```mermaid
graph TB
    net(("Internet")) ---|"Public<br />10.1.0.2/24"| srv["<b>DHCP-Server</b>"]
    srv ---|"To-DHCP-Relay 192.168.0.1/24<br />To-DHCP-Server 192.168.0.2/24"| rel["<b>DHCP-Relay</b>"]
    rel ---|"Local1<br />192.168.1.1/24"| l1["Clients<br />192.168.1.0/24"]
    rel ---|"Local2<br />192.168.2.1/24"| l2["Clients<br />192.168.2.0/24"]
```

路由器具有以下地址。在 DHCP-Server 上：

```ros
/ip/address/add address=192.168.0.1/24 interface=To-DHCP-Relay
/ip/address/add address=10.1.0.2/24 interface=Public
```

关于 DHCP-Relay：

```ros
/ip/address/add address=192.168.0.2/24 interface=To-DHCP-Server
/ip/address/add address=192.168.1.1/24 interface=Local1
/ip/address/add address=192.168.2.1/24 interface=Local2
```

#### DHCP Server 配置 {#dhcp-server-setup}

在 DHCP-Server 上，为每个中继网络分别添加地址池、DHCP 服务器和网络。两个服务器都运行在朝向中继的接口上；`relay` 属性使每个服务器只应答从各自网络经中继转发的请求，并通过中继在该网络中的地址来标识这些请求：

```ros
/ip/pool/add name=Local1-Pool ranges=192.168.1.11-192.168.1.100
/ip/pool/add name=Local2-Pool ranges=192.168.2.11-192.168.2.100
/ip/dhcp-server/add interface=To-DHCP-Relay relay=192.168.1.1 address-pool=Local1-Pool name=DHCP-1
/ip/dhcp-server/add interface=To-DHCP-Relay relay=192.168.2.1 address-pool=Local2-Pool name=DHCP-2
/ip/dhcp-server/network/add address=192.168.1.0/24 gateway=192.168.1.1 dns-server=159.148.60.20
/ip/dhcp-server/network/add address=192.168.2.0/24 gateway=192.168.2.1 dns-server=159.148.60.20
```

DHCP 服务器不需要到客户端网络的路由：它会把回复（包括发给续租客户端的回复）发送回请求来源的路由器。

#### DHCP Relay 配置 {#dhcp-relay-setup}

在 DHCP-Relay 上，为每个本地接口添加一个 relay。新建的 relay 默认处于禁用状态，因此添加时请使用 `disabled=no`：

```ros
/ip/dhcp-relay/add name=Local1-Relay interface=Local1 dhcp-server=192.168.0.1 local-address=192.168.1.1 disabled=no
/ip/dhcp-relay/add name=Local2-Relay interface=Local2 dhcp-server=192.168.0.1 local-address=192.168.2.1 disabled=no
```

使用 `/ip/dhcp-relay/monitor` 查看某个 relay 转发了多少请求、送达了多少回复。

### 使用 VRF 的 DHCP Relay {#dhcp-relay-with-vrf}

当面向 DHCP Server 的接口与 DHCP Relay 的客户端接口位于不同的 VRF 时，将 `dhcp-server-vrf` 设置为服务器侧的 VRF。本示例沿用之前的配置，其中 DHCP Relay 的每个接口都位于各自的 VRF 中：

```ros
/ip/vrf
add interfaces=To-DHCP-Server name=vrf_server
add interfaces=Local1 name=vrf1
add interfaces=Local2 name=vrf2
/ip/dhcp-relay/set [find] dhcp-server-vrf=vrf_server
```

服务器将其回复发送到 DHCP Relay 的 `local-address`，该地址位于客户端 VRF 中，但回复会到达位于 `vrf_server` 中的服务器侧接口。使用 dst-nat 规则将这些回复重定向到 DHCP Relay 的服务器侧地址：

```ros
/ip/firewall/nat
add action=dst-nat chain=dstnat dst-address=192.168.1.1 dst-port=67 in-interface=To-DHCP-Server protocol=udp src-address=192.168.0.1 to-addresses=192.168.0.2
add action=dst-nat chain=dstnat dst-address=192.168.2.1 dst-port=67 in-interface=To-DHCP-Server protocol=udp src-address=192.168.0.1 to-addresses=192.168.0.2
```

客户端通过向服务器发送单播消息来续租，因此各 VRF 还需要有通往彼此网络的路由：

```ros
/ip/route
add dst-address=192.168.0.0/24 gateway=To-DHCP-Server@vrf_server routing-table=vrf1
add dst-address=192.168.0.0/24 gateway=To-DHCP-Server@vrf_server routing-table=vrf2
add dst-address=192.168.1.0/24 gateway=Local1@vrf1 routing-table=vrf_server
add dst-address=192.168.2.0/24 gateway=Local2@vrf2 routing-table=vrf_server
```

如果没有 dst-nat 规则，客户端将无法获得地址；如果没有路由，客户端虽能获得地址，但无法续约。

## DHCPv6 Relay

**Sub-menu:** `/ipv6/dhcp-relay`

DHCPv6 中继会将其接口上的客户端发送的 DHCPv6 消息转发到 `dhcp-server` 中列出的服务器。它会把每条客户端消息封装在 Relay-Forward 消息中，该消息还携带客户端的链路本地地址、Interface-ID 选项，并默认携带客户端链路层地址（选项 79，通过 `dhcp-options` 设置）。除非设置 `link-address`，否则 Relay-Forward 消息的链路地址字段为 `::`；例如，如果 DHCPv6 服务器需要据此识别客户端网络，可将其设为客户端网络的某个地址。服务器会应答中继，中继再将应答传回客户端。这样，一台 DHCPv6 服务器无需直接连接到每个网络，即可为多个网络提供服务。

中继通过 UDP 端口 547 接收客户端消息。如果路由器过滤入站流量，请在客户端侧接口上允许 UDP 端口 547：RouterOS 的默认防火墙配置会在不属于 `LAN` 接口列表的接口上丢弃该流量。服务器的应答会作为同一连接的一部分被接受。要路由客户端的流量，路由器还需要 IPv6 转发，该功能默认启用。

所有中继属性均在 [`/ipv6/dhcp-relay`](/docs/cli-reference/ipv6/dhcp-relay) CLI 参考中说明。

### 通往委派前缀的路由 {#routes-to-delegated-prefixes}

当作为中继的路由器同时也是客户端的网关时，它需要通往委派给这些客户端的前缀的路由。在 `store-relayed-bindings=yes` 时，中继会从服务器的应答中读取绑定，将它们列在 `/ipv6/dhcp-relay/routes` 中，并为每个委派前缀添加一条经由客户端的路由。
