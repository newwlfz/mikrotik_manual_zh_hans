---
title: "PPPoE"
description: 'PPPoE enables IPv6 prefix delegation over PPP and MLPPP across Ethernet links, supporting both client-to-server and server-to-client configurations. It operates in discovery and session phases, with LCP/CHAP authentication and IPCP for IP address assignment. MTU considerations ensure proper encapsulation, while client properties like authentication methods and demand dialing enhance flexibility.'
tags:
  - 'pppoe'
  - 'discovery-phase'
  - 'mtu'
source: https://manual.mikrotik.com/docs/7.24/virtual-private-networks/pppoe
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T03:30:40.001Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

本节介绍 PPPoE 示例。可使用这些示例在 PPP 上配置 IPv6 前缀委派，并在一条或多条链路上配置 MLPPP。

<DocCardList />

PPPoE（Point to Point over Ethernet）是一种将 PPP 数据包封装到以太网帧中的方法。PPPoE 是标准 Point to Point Protocol（PPP）的扩展，也是 PPPoA 的后继协议。PPPoE 标准在 [RFC 2516](https://tools.ietf.org/html/rfc2516) 中定义。PPPoE 客户端和服务器可在路由器的任意二层以太网接口上运行，例如 Wireless、Ethernet、EoIP 等。一般而言，PPPoE 根据用户名认证（如有需要，也可根据工作站认证）向客户端分配 IP 地址，而不是仅通过工作站认证并使用静态 IP 地址或 DHCP。出于显而易见的安全原因，建议不要在与 PPPoE 相同的接口上使用静态 IP 地址或 DHCP。

## 简介 {#introduction}

PPPoE 能够通过简单的桥接接入设备，将主机网络连接到远程接入集中器。

支持的连接：

- MikroTik RouterOS PPPoE 客户端连接任意 PPPoE 服务器。
- MikroTik RouterOS 服务器（接入集中器）连接多个 PPPoE 客户端（客户端几乎适用于所有操作系统和大多数路由器）。

## PPPoE 工作过程 {#pppoe-operation}

PPPoE 有两个不同的阶段（phase）：

1. 发现阶段。
2. 会话阶段。

### 发现阶段 {#discovery-phase}

发现阶段包含四个步骤。该阶段完成后，两端均获知 PPPoE *SESSION\_ID* 和对端的以太网地址，二者共同唯一地确定 PPPoE 会话：

1. **PPPoE 主动发现初始化（PADI）**：PPPoE 客户端向广播地址发送 *PADI* 数据包。如果在 PPPoE 客户端的拨号网络属性中输入了服务名称，该数据包也可填充“service-name” 字段。如果未输入服务名称，则不填充该字段。
2. **PPPoE 主动发现提供（PADO）**：如果接入集中器能够处理 *PADI* 数据包中列出的“service-name” 字段，则 PPPoE 服务器或接入集中器应使用 *PADO* 响应 *PADI*。如果未列出“service-name” 字段，则接入集中器将使用 *PADO* 数据包响应，其中“service-name” 字段已填充该接入集中器可提供的服务名称。*PADO* 数据包发送至 PPPoE 客户端的单播地址。
3. **PPPoE 主动发现请求（PADR）**：收到 *PADO* 数据包后，PPPoE 客户端使用 *PADR* 数据包响应。该数据包发送至接入集中器的单播地址。客户端可能收到多个 *PADO* 数据包，但只会响应其收到的第一个有效 *PADO*。如果初始 *PADI* 数据包的“service-name” 字段为空，则客户端使用 *PADO* 数据包中返回的第一个服务名称填充 *PADR* 数据包的“service-name” 字段。
4. **PPPoE 主动发现会话确认（PADS）**：收到 *PADR* 后，接入集中器为 Point-to-Point Protocol（PPP）会话生成唯一的会话标识（ID），并在 *PADS* 数据包中将该 ID 返回给 PPPoE 客户端。该数据包发送至客户端的单播地址。

### PPPoE 会话终止 {#pppoe-session-termination}

- **PPPoE 主动发现终止（PADT）**：可在会话建立后的任意时间发送，以表示 PPPoE 会话已终止。服务器或客户端均可发送。

### 会话阶段 {#session-phase}

发现阶段完成后，双方均已知晓 *PPPoE Session ID* 和对端的 *以太网（MAC）地址*，二者共同定义 PPPoE 会话。PPP 帧封装在 PPPoE 会话帧中，其以太网帧类型为 **0x8864**。
当服务器发送确认且客户端收到确认后，PPP 会话即启动，该会话包含以下阶段：

1. **LCP 协商**阶段。
2. **认证（CHAP/PAP）**阶段。
3. **IPCP 协商**阶段：在此阶段为客户端分配 IP 地址。

:::warning
如果任一进程失败，将重新开始 LCP 协商建立阶段。
:::

PPPoE 服务器向客户端发送 *Echo-Request* 数据包以确定会话状态，否则，在客户端未发送 *Terminate-Request* 数据包便终止会话的情况下，服务器将无法判断会话已终止。

## MTU

通常，在不进行分片的情况下，可传输的最大以太网帧为 1500 字节。PPPoE 额外增加 6 字节开销，PPP 字段再增加 2 字节，因此留给 IP 数据报的空间为 1492 字节。所以，PPPoE 的最大 MRU 和 MTU 值不得大于 1492。

TCP 协议栈会尽量避免分片，因此使用 MSS（最大报文段长度）。默认情况下，MSS 取外出接口的 MTU 减去 TCP 和 IP 报头的常规大小（40 字节），在以太网接口上结果为 1460 字节。遗憾的是，中间链路可能具有更低的 MTU，从而导致分片。在这种情况下，TCP 协议栈会执行路径 MTU 发现。无法在不分片的情况下转发数据报的路由器，应丢弃该数据包，并向源主机发送 *ICMP-Fragmentation-Required*。主机收到此类 ICMP 数据包后，会尝试降低 MTU。在理想环境中，这应当可行；但在现实环境中，许多路由器不会生成需要分片的数据报；此外，许多防火墙会丢弃所有 ICMP 数据报。

此问题的解决方法是，在 MSS 过大时[调整 MSS](/docs/firewall-and-quality-of-service/firewall/mangle#change-mss)。

## PPPoE 客户端 {#pppoe-client}

### 属性 {#properties}

| 属性 | 说明 |
| :-- | :-- |
| **ac-name** (*string*; Default: **""**) | 接入集中器（AC）名称。可留空，此时客户端将连接到广播域中的任意接入集中器 |
| **add-default-route** (*yes\|no*; Default: **no**) | 启用/禁用是否自动添加默认路由 |
| **allow** (*mschap2\|mschap1\|chap\|pap*; Default: **mschap2,mschap1,chap,pap**) | 允许的认证方式；默认允许所有方式 |
| **default-route-distance** (*byte [0..255]*; Default:**1**) | 若同时选择了 add-default-route，则设置应用于自动创建的默认路由的 distance 值 |
| **dial-on-demand** (*yes\|no*; Default: **no**) | 仅在产生出站流量时才连接到 AC。选中后，在连接尚未建立期间将添加一条网关地址来自 10.112.112.0/24 网络的路由。 |
| **interface** (*string*; Default: ) | 客户端运行的接口名称 |
| **keepalive-timeout** (*integer*; Default:**10**) | 设置 keepalive 超时时间，单位为秒。 |
| **max-mru** (*integer*; Default: **1492**) | 最大接收单元 |
| **max-mtu** (*integer*; Default: **1492**) | 最大传输单元 |
| **mrru** (*integer: 512..65535\|disabled*; Default: **disabled**) | 链路上可接收的最大数据包大小。如果数据包大于隧道 MTU，它将被拆分为多个数据包，从而允许通过隧道发送完整大小的 IP 或以太网数据包。 |
| **name** (*string*; Default: **pppoe-out[i]**) | PPPoE 接口的名称；若未指定，则由 RouterOS 生成 |
| **password** (*string*; Default: ) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 用于认证的密码 |
| **profile** (*string*; Default: **default**) | 指定建立隧道时使用的 PPP profile 配置。 |
| **service-name** (*string*; Default: **""**) | 指定接入集中器上设置的服务名称；可留空以连接到任意 PPPoE 服务器 |
| **use-peer-dns** (*yes\|no*; Default: **no**) | 启用/禁用从对端获取 DNS 设置 |
| **user** (*string*; Default: **""**) | 用于认证的用户名 |

### 状态 {#status}

命令 `/interface/pppoe-client/monitor` 将显示当前 PPPoE 状态。

可用的只读属性：

| 属性 | 说明 |
| :-- | :-- |
| **ac-mac** (*MAC address*) | 客户端所连接的接入集中器（AC）的 MAC 地址 |
| **ac-name** (*string*) | 接入集中器（AC）的名称 |
| **active-links** (*integer*) | 已绑定的 MLPPP 连接数（未使用 MLPPP 时为 '1'） |
| **encoding** (*string*) | 此连接使用的加密与编码方式（若为非对称，则以 '/' 分隔） |
| **local-address** (*IP Address*) | 分配给客户端的 IP 地址 |
| **remote-address** (*IP Address*) | 分配给服务器的远端 IP 地址（即网关地址） |
| **mru** (*integer*) | 链路的有效 MRU |
| **mtu** (*integer*) | 链路的有效 MTU |
| **service-name** (*string*) | 使用的服务名称 |
| **status** (*string*) | 当前链路状态。可用值包括：<ul class="bullets"><li>dialing，</li><li>verifying password...</li><li>connected，</li><li>disconnected。</li></ul> |
| **uptime** (*time*) | 连接时间，以天、小时、分钟和秒显示 |

### Scanner

PPPoE Scanner 可以扫描二层广播域中所有活动的 PPPoE 服务器。运行该扫描器的命令如下：

```ros
/interface/pppoe-client/scan [interface]
```

#### 可用的只读属性 {#available-read-only-properties}

| 属性 | 说明 |
| :-- | :-- |
| **service** (*string*) | 服务器上配置的服务名称 |
| **mac-address** (*MAC*) | 检测到的服务器的 MAC 地址 |
| **ac-name** (*string*) | 接入集中器（AC）的名称 |

:::warning
在 Windows 上，某些连接说明可能使用这样的形式：指定“电话号码”（例如“MikroTik\_AC\mt1”），以表示“MikroTik\_AC”是接入集中器名称，而“mt1”是服务名称。

**警告：** 指定 MRRU 意味着在单条链路上启用 MP（Multilink PPP）。该协议用于将大数据包拆分为较小的数据包。在 Windows 上，可以在 Networking 选项卡中单击 Settings 按钮，启用“Negotiate multi-link for single link connections”。在 Windows 上，MRRU 硬编码为 1614。此设置有助于解决 PathMTU 发现失败的问题。应在两个对等端上均启用 MP 设置。
:::

## PPPoE 服务器 {#pppoe-server}

PPPoE 服务器配置中有两种接口（隧道）项：静态用户和动态连接。针对每个与给定服务器建立的隧道，都会创建一个接口。如果需要引用为特定用户创建的特定接口名称（在防火墙规则或其他位置），则以管理方式添加静态接口。每当用户连接且用户名不匹配任何现有静态条目时，动态接口会自动添加到此列表（或者在该条目已经处于活动状态时，因为同一名称不能引用两个独立的隧道接口——如果这会造成问题，请设置 *one-session-per-host* 值）。动态接口在用户连接时出现，并在用户断开连接后消失，因此无法在路由器配置中（例如在防火墙中）引用为该用户创建的隧道。因此，如果需要为该用户设置持久规则，请为其创建静态条目。否则，使用动态配置是安全的。

:::warning
无论哪种情况，都必须正确配置 PPP 用户——静态条目不能替代 PPP 配置。
:::

### 接入集中器 {#access-concentrator}

**子菜单：** `/interface/pppoe-server/server`

#### 属性 {#properties-1}

| Property | Description |
| :-- | :-- |
| **accept-untagged** (*yes \| no*; Default: **yes**) | This setting controls whether the PPPoE server will accept untagged (non-VLAN) PPPoE packets on its interface, when <code>pppoe-over-vlan-range</code> is specified. <br/> By default, untagged PPPoE packets are accepted. If you are using the <code>pppoe-over-vlan-range</code> property (which enables PPPoE over 802.1Q VLANs), this option lets you decide whether to still allow untagged clients on the same interface. If you are not using the <code>pppoe-over-vlan-range</code>, this setting does not have any effect. |
| **authentication** ( *mschap2 \| mschap1 \| chap \| pap*; Default: **"mschap2, mschap1, chap, pap"**) | Authentication algorithm. |
| **default-profile** (*string*; Default: **"default"**) |  |
| **interface** (*string*; Default: **""**) | Interface that the clients are connected to. |
| **keepalive-timeout** (*time*; Default: **"10", or disabled**) | Defines the time period (in seconds) after which the router is starting to send keepalive packets every second. If there is no traffic and no keepalive responses arrive for that period of time (i.e. 2 * keepalive-timeout), the non-responding client is proclaimed disconnected. <br/><br/><strong>Important:</strong> After a successful LCP handshake, the client sends LCP echo packets to verify MTU forwarding; if no reply is received, it falls back to a backup MTU of 1480. A new option, <code>keepalive-timeout=disabled</code>, disables sending echo packets, effectively turning off the MTU test. <br/><br/> |
| **max-mru** (*integer*; Default: **1480**) | Maximum Receive Unit. The optimal value is the MTU of the interface the tunnel is working over reduced by 20 (so, for 1500-byte Ethernet link, set the MTU to 1480 to avoid fragmentation of packets) |
| **max-mtu** (*integer*; Default: **1480**) | Maximum Transmission Unit. The optimal value is the MTU of the interface the tunnel is working over reduced by 20 (so, for 1500-byte Ethernet link, set the MTU to 1480 to avoid fragmentation of packets) |
| **max-sessions** (*integer*; Default: **"0"**) | Maximum number of clients that the AC can serve. '0' = no limitations. |
| **mrru** (*integer: 512..65535 \| disabled*; Default: **"disabled"**) | Maximum packet size that can be received on the link. If a packet is bigger than tunnel MTU, it will be split into multiple packets, allowing full size IP or Ethernet packets to be sent over the tunnel. |
| **one-session-per-host** (*yes \| no*; Default: **"no"**) | Allow only one session per host (determined by MAC address). If a host tries to establish a new session, the old one will be closed. |
| **pppoe-over-vlan-range** (*integer 1..4094*; Default: "") | This setting allows a PPPoE server to operate over 802.1Q VLANs. By default, a PPPoE server only accepts untagged packets on its interface. However, in scenarios where clients are on separate VLANs, instead of creating multiple 802.1Q VLAN interfaces and bridging them together or configuring individual PPPoE servers for each VLAN, you can specify the necessary VLANs directly in the PPPoE server settings. <br/> When you specify the VLAN IDs, the PPPoE server will accept 802.1Q tagged packets from clients, and it will reply using the same VLAN. You then have an option to accept or drop untagged PPPoE clients on the same interface using the <code>accept-untagged</code> property. <br/> You can configure the PPPoE server with <code>pppoe-over-vlan-range</code> setting even on <a href="/docs/bridging-and-switching/vlan">VLAN interface</a> enabling the QinQ setups as well. But keep in mind that the inner VLAN tag should be 802.1Q. <br/> The setting supports a range of VLAN IDs, as well as individual VLANs specified using comma-separated values. For example: pppoe-over-vlan-range=100-115,120,122,128-130. <br/><br/><strong>Caution:</strong> Avoid configuring a server with <code>pppoe-over-vlan-range</code> on an interface while also creating a VLAN interface using a VLAN ID that falls within that range. For example: <br/><code>/interface/vlan</code><br/><code>add interface=ether2 name=vlan15 vlan-id=15</code><br/><code>/interface/pppoe-server/server</code><br/><code>add disabled=no interface=ether2 pppoe-over-vlan-range=10-20</code> If you need this type of setup, remove the overlapping VLAN ID from <code>pppoe-over-vlan-range</code> and create a separate PPPoE server instance directly on the VLAN interface, like this: <br/><code>/interface/vlan</code><br/><code>add interface=ether2 name=vlan15 vlan-id=15</code><br/><code>/interface/pppoe-server/server</code><br/><code>add disabled=no interface=ether2 pppoe-over-vlan-range=10-14,16-20</code><br/><code>add disabled=no interface=vlan15</code><br/> |
| **service-name** (*string*; Default: **""**) | The PPPoE service name. Server will accept clients that send a PADI message with service-names that match this setting or if the service-name field in the PADI message is not set. |

PPPoE 服务器（访问集中器）可为每个接口支持多个服务器，且服务名称各不相同。访问集中器名称和 PPPoE 服务名称供客户端识别要注册的访问集中器。访问集中器名称与命令提示符前显示的路由器 identity 相同。identity 可在 *`/system/identity`* 子菜单中设置。

:::danger
不要为接收 PPPoE 请求的接口分配 IP 地址。
:::

指定 MRRU 意味着在单条链路上启用 MP（Multilink PPP）。该协议用于将大数据包拆分为较小的数据包。MRRU 固定为 1614。该设置有助于克服 PathMTU 发现失败的问题。MP 设置应在两端对等体上均启用。

:::warning
The default *keepalive-timeout* value of 10s is OK in most cases. If you set it to 0, the router will not disconnect clients until they explicitly log out or the router is restarted. To resolve this problem, the one-session-per-host property can be used.
:::

## Quick Example

### PPPoE Client {#pppoe-client-1}

To configure MikroTik RouterOS to be a PPPoE client, just add a PPPoE-client with the following parameters as in the example:

```ros
[admin@MikroTik] > interface pppoe-client add interface=ether2 password=StrongPass service-name=pppoeservice name=PPPoE-Out disabled=no user=MT-User
[admin@MikroTik] > interface pppoe-client print
Flags: X - disabled, I - invalid, R - running 
 0  R name="PPPoE-Out" max-mtu=auto max-mru=auto mrru=disabled interface=ether2 user="MT-User" 
      password="StrongPass" profile=default keepalive-timeout=10 service-name="pppoeservice" ac-name="" 
      add-default-route=no dial-on-demand=no use-peer-dns=no allow=pap,chap,mschap1,mschap2
```

### PPPoE Server {#pppoe-server-1}

To configure MikroTik RouterOS to be an Access Concentrator (PPPoE Server):

- add an IP address pool for the clients from 10.0.0.2-10.0.0.5.
- add a PPP profile.
- add a PPP secret (username/password).
- add the PPPoE server itself.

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

## Notes

It's not recommended to use a large amount of pppoe-clients on one device.
