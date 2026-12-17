---
title: "PPPoE"
description: 'PPPoE enables IPv6 prefix delegation over PPP and MLPPP across Ethernet links, supporting both client-to-server and server-to-client configurations. It operates in discovery and session phases, with LCP/CHAP authentication and IPCP for IP address assignment. MTU considerations ensure proper encapsulation, while client properties like authentication methods and demand dialing enhance flexibility.'
tags:
  - 'pppoe'
  - 'discovery-phase'
  - 'mtu'
source: https://manual.mikrotik.com/docs/7.25/virtual-private-networks/pppoe
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T09:42:25.048Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

本节介绍 PPPoE 示例。可使用这些示例在 PPP 上配置 IPv6 前缀委派，并在一条或多条链路上配置 MLPPP。

以太网上的点对点协议（PPPoE）是一种将 PPP 数据包封装到以太网帧中的方法。PPPoE 是标准点对点协议（PPP）的扩展，也是 PPPoA 的后继者。PPPoE 标准定义于 [RFC 2516](https://tools.ietf.org/html/rfc2516)。PPPoE 客户端和服务器可在路由器上任意二层以太网级别的接口上工作，例如无线、以太网、EoIP 等。PPPoE 用于通过用户名（以及必要时的工作站）认证向客户端分配 IP 地址，而非仅使用工作站认证并配合静态 IP 地址或 DHCP。出于安全考虑，请勿在 PPPoE 使用的同一接口上使用静态 IP 地址或 DHCP。

## 简介 {#introduction}

PPPoE 能够通过简单的桥接接入设备，将主机网络连接到远程接入集中器。

支持的连接：

- MikroTik RouterOS PPPoE 客户端连接任意 PPPoE 服务器。
- MikroTik RouterOS 服务器（接入集中器）连接多个 PPPoE 客户端（客户端几乎适用于所有操作系统和大多数路由器）。

## PPPoE Operation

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

- **PPPoE Active Discovery Terminate (PADT) —** Can be sent at any time after a session is established to indicate that a PPPoE session has been terminated. It can be sent by either server or client.

### Session phase

When the discovery stage is completed, both peers know the *PPPoE Session ID* and the other peer's *Ethernet (MAC) address* which together define the PPPoE session. PPP frames are encapsulated in PPPoE session frames, which have Ethernet frame type **0x8864**.
When the server sends confirmation and the client receives it, the PPP session starts with the following stages:

1. **LCP negotiation** stage.
2. **Authentication (CHAP/PAP)** stage.
3. **IPCP negotiation** stage — where the client is assigned an IP address.

:::warning
If any process fails, the LCP negotiation establishment phase is started again.
:::

The PPPoE server sends *Echo-Request* packets to the client to determine the state of the session. Otherwise, the server cannot determine that the session is terminated if a client terminates the session without sending a *Terminate-Request* packet.

## MTU

Typically, the largest Ethernet frame that can be transmitted without fragmentation is 1500 bytes. PPPoE adds another 6 bytes of overhead and the PPP field adds two more bytes, leaving 1492 bytes for an IP datagram. Therefore, the maximum PPPoE MRU and MTU values must not be larger than 1492.

TCP stacks try to avoid fragmentation, so they use an MSS (Maximum Segment Size). By default, MSS is chosen as the MTU of the outgoing interface minus the usual size of the TCP and IP headers (40 bytes), which results in 1460 bytes for an Ethernet interface. Intermediate links with lower MTU can cause fragmentation. In such a case the TCP stack performs path MTU discovery. Routers that cannot forward the datagram without fragmentation are supposed to drop the packet and send *ICMP-Fragmentation-Required* to the originating host. When a host receives such an ICMP packet, it tries to lower the MTU. This should work in the ideal world; however, in the real world many routers do not generate fragmentation-required datagrams, and many firewalls drop all ICMP datagrams.

The workaround for this problem is to [adjust MSS](/docs/firewall-and-quality-of-service/firewall/mangle#change-mss) if it is too big.

## MRRU

Specifying MRRU means enabling MP (Multilink PPP) over a single link. This protocol is used to split big packets into smaller ones. The MRRU is hardcoded to 1614. This setting helps overcome PathMTU discovery failures. The MP setting should be enabled on both peers.  
On Windows, it can be enabled in the Networking tab, Settings button, "Negotiate multi-link for single link connections".

## Access concentrator

The PPPoE server (access concentrator) supports multiple servers for each interface — with differing service names. The access concentrator name and PPPoE service name are used by clients to identify the access concentrator to register with. The access concentrator name is the same as the identity of the router displayed before the command prompt. The identity is set within the *`/system/identity`* submenu.

Access concentrator is configured in [`/interface/pppoe-server/server`](/docs/cli-reference/interface/pppoe-server/server) menu.

:::tip
Do not assign an IP address to the interface you receive PPPoE requests on.
:::

:::warning
The default `keepalive-timeout` value of 10s is OK in most cases. If you set it to 0, the router does not disconnect clients until they explicitly log out or the router is restarted. To resolve this problem, the `one-session-per-host` property can be used.
:::

## Quick Example

### PPPoE Client

To configure MikroTik RouterOS to be a PPPoE client, add a PPPoE-client with the following parameters:

```ros
[admin@MikroTik] > interface pppoe-client add interface=ether2 password=StrongPass service-name=pppoeservice name=PPPoE-Out disabled=no user=MT-User
[admin@MikroTik] > interface pppoe-client print
Flags: X - disabled, I - invalid, R - running 
 0  R name="PPPoE-Out" max-mtu=auto max-mru=auto mrru=disabled interface=ether2 user="MT-User" 
      password="StrongPass" profile=default keepalive-timeout=10 service-name="pppoeservice" ac-name="" 
      add-default-route=no dial-on-demand=no use-peer-dns=no allow=pap,chap,mschap1,mschap2
```

### PPPoE Server

To configure MikroTik RouterOS to be an Access Concentrator (PPPoE Server):

- add an IP address pool for the clients from 10.0.0.2-10.0.0.5.
- add a PPP profile.
- add a PPP secret (username/password).
- add the PPPoE server itself.

:::warning
For Windows, some connection instructions may use the form where the "phone number", such as "MikroTik\_AC\mt1", is specified to indicate that "MikroTik\_AC" is the access concentrator name and "mt1" is the service name.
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

## PPPoE Over VLAN Range

Avoid configuring a server with `pppoe-over-vlan-range` on an interface while also creating a VLAN interface using a VLAN ID that falls within that range.  
For example:

```
/interface/vlan
add interface=ether2 name=vlan15 vlan-id=15
/interface/pppoe-server/server
add disabled=no interface=ether2 pppoe-over-vlan-range=10-20
```

If you need this type of setup, remove the overlapping VLAN ID from `pppoe-over-vlan-range` and create a separate PPPoE server instance directly on the VLAN interface, like this:

```
/interface/vlan
add interface=ether2 name=vlan15 vlan-id=15
/interface/pppoe-server/server
add disabled=no interface=ether2 pppoe-over-vlan-range=10-14,16-20
add disabled=no interface=vlan15
```

## Notes

Do not use a large number of PPPoE clients on one device.
