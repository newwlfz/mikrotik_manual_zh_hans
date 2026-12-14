---
title: "WireGuard"
description: 'WireGuard is a modern VPN solution offering fast, secure encryption across platforms with detailed configuration options including private/public keys, VRF routing, and peer management for establishing encrypted tunnels between devices.'
tags:
  - 'wireguard'
  - 'vpn'
source: https://manual.mikrotik.com/docs/7.24/virtual-private-networks/wireguard
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T03:30:40.001Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

WireGuard 是一种极为简单却又快速、现代的 VPN，采用最先进的加密技术。它的目标是比 IPsec 更快、更简单、更精简、更实用，同时避免大量令人头疼的问题。它力求性能大幅优于 OpenVPN。WireGuard 被设计为通用型 VPN，既可运行在嵌入式接口上，也可运行在超级计算机上，适用于各种不同的环境。它最初面向 Linux 内核发布，如今已跨平台（Windows、macOS、BSD、iOS、Android），可广泛部署。

## 属性 {#properties}

| 属性 | 说明 |
| :-- | :-- |
| **comment** (*string*; Default: ) | 隧道的简短说明。 |
| **disabled** (*yes \| no*; Default: **no**) | 启用或禁用隧道。 |
| **listen-port** (*integer; Default: 13231*) | WireGuard 服务用于侦听传入会话的端口。 |
| **mtu** (*integer [0..65536]*; Default: **1420**) | 三层最大传输单元。 |
| **name** (*string*; Default: ) | 隧道名称。 |
| **vrf** (string; Default: **main**) | 为 WireGuard 套接字指定 vrf，更多详情见下文。 |
| **private-key** (*string*; Default: ) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | Base64 私钥。若未指定，将在创建接口时自动生成。每个网络接口都有一个私钥和一个对等端列表。 |

### `The vrf` 参数在 WireGuard 上下文中的说明 {#the-vrf-parameter-in-wireguard-context}

:::info
The `vrf` parameter does **not** apply to the WireGuard interface itself (e.g., `wg0`, `wg1`), but rather to the **UDP socket** used for transporting encrypted packets.

There are two distinct layers in WireGuard operation:

1. **WireGuard interface** — this is the virtual network device through which *plain* (unencrypted) packets flow. These packets are encrypted and sent out through the UDP socket, or decrypted when they come in from it.
2. **UDP sockets** — these handle the *encrypted* traffic: receiving encrypted packets from the network and sending encrypted packets out.

The `vrf` parameter is relevant to **the UDP socket layer** (case 2). It specifies **which routing table (VRF)** the socket should use to determine how encrypted packets are sent or received.  
This ensures that encrypted traffic follows the correct routing path and uses the proper source IP, preventing issues where packets might otherwise go out via the wrong interface or route.  

#### 示例> 假设接口 `eth1` 属于 VRF `foo`。 {#example}
> 如果希望 WireGuard 通过 `eth1` 发送和接收加密数据包，应使用 `vrf=foo` 配置 WireGuard。  
> WireGuard 接口（`wg0`）本身所在的 VRF 与内部 UDP 套接字所使用的 `vrf` 参数指定的 VRF 不同，这是完全正常的。
:::

### 只读属性 {#read-only-properties}

| 属性 | 描述 |
| :-- | :-- |
| **public-key** (*string*) | Base64 公钥由私钥计算得出。每个对等端都有一个公钥。公钥用于对等端之间相互认证。可以分发公钥以便在配置文件中使用。 |
| **running** (*yes \| no*) | 接口是否正在运行。 |

## Peers

| 属性 | 描述 |
| :-- | :-- |
| **allowed-address** (*IP/IPv6 prefix*; *默认*: ) | 带有 CIDR 掩码的 IP（v4 或 v6）地址列表，该列表允许此对等端的入站流量，并将此对等端的出站流量定向到这些地址。allowed-address 前缀为该对等端定义路由和过滤规则，且无需与 WireGuard 接口地址处于同一子网。如果 WireGuard 接口地址为 192.168.99.1/24，则必须在客户端输入 192.168.99.2。在“Allowed Address”下添加此 IP，即表示仅允许该特定客户端（例如手机）连接到此对等端配置。同一接口上的 allowed-address 范围不能重叠，因此需要为每个对等端设置各自的范围。 |
| **comment** *(string; 默认: )* | 对等端的简短描述。 |
| **disabled** *(yes \| no; 默认: **no**)* | 启用或禁用该对等端。 |
| **endpoint-address** *(IP/Hostname; 默认: )* | IP 地址或主机名。WireGuard 使用它在两个对等端之间建立安全连接。 |
| **endpoint-port** (*integer:0..65535**; 默认:* ) | 端点端口是 WireGuard 对等端用于监听入站流量的 UDP 端口。 |
| **interface** (*string; 默认:* ) | 该对等端所属的 WireGuard 接口名称。 |
| **persistent-keepalive** (*integer:0..65535; 默认: 0*) | 向对等端发送经过认证的空数据包以持续保持有状态防火墙或 NAT 映射有效的间隔（以秒为单位，范围为 0 到 65535，含边界值）。值为 0 表示禁用保活。例如，如果接口很少发送流量，但随时可能从对等端接收流量，并且该接口位于 NAT 之后，则为接口设置 25 秒的 persistent-keepalive 间隔可能会有帮助。 |
| **preshared-key** (*string; 默认:* ) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | Base64 预共享密钥。此项可选，可以省略。该选项将额外的对称密钥加密层混入已有的公钥加密中，以增强抗量子能力。当系统管理员提供密钥时，也可以自动生成或手动输入。 |
| **private-key** *(auto/none; 默认: **none**) [sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | Base64 私钥。 |
| **public-key** (*string; 默认:* ) | Base64 公钥由私钥计算得出。每个对等端都有一个公钥。公钥用于对等端之间相互认证。可以分发公钥以便在配置文件中使用。 |
| **show-client-config**\**[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | *将显示已创建的对等端配置，并生成二维码，以便在客户端设备上更轻松地完成对等端设置。不会影响 WireGuard Server。自 7.21\_ab548 起，要查看二维码，需要开启 show-sensitive。* |
| 用于客户端-服务器设置场景：当客户端使用二维码导入配置时，在字段中设置完成后，带有 qrcode 的标签页上会显示配置详情： |  |
| **client-address** *(IP/IPv6 prefix; 默认: )* | 当客户端（例如手机）使用二维码导入配置时，该设备上会为 wg 接口设置此地址。 |
| **client-dns** *(IP/IPv6 prefix; 默认: )* | 指定将 WireGuard Server 用作对等端流量的 VPN 网关时使用的 DNS。 |
| **client-endpoint***(IP/IPv6 prefix; 默认: )* | WireGuard Server 的 IP 地址和端口号。 |
| **client-keepalive** (*integer:0..65535; 默认: 0*) | 与 **persistent-keepalive** 相同，但位于对等端一侧。 |
| **client-listen-port** (*integer:0..65535**; 默认:* ) | 此 WireGuard 隧道用于监听来自对等端入站流量的本地端口，也是其发送出站数据包时使用的源端口。 |
| **client-allowed-address *(****IP/IPv6 prefix; 默认: ::/0****)*** | 从 7.21 开始，可以配置 Allowed IPs。 |
| **name** (*string; 默认:*) | 允许为对等端添加名称。该名称将作为对等端在 WireGuard 日志中的引用。（自 RouterOS 7.15 版本起可用） |
| **responder***(yes \| no; 默认:* ***no****)* | 指定该对等端是作为连接发起方，还是仅作为响应方。应在 WireGuard 设备用作“服务器”、供其他设备作为客户端连接时使用。否则，路由器会反复尝试连接“endpoint-address”或“current-endpoint-address”。 |

通过 WireGuard 对等端导出（配置文件或二维码）提供给客户端的“**AllowedIPs**”配置无法更改，目前会设置为“0.0.0.0/0, ::/0”。如果需要在远端修改这些值，必须通过用于 WireGuard 连接的远端对等端软件完成。从 7.21 版本开始已支持此功能。

## 导入、导出 Wireguard {#importing-exporting-wireguard}

配置可通过多种方式完成，下面是一个简单的 wg import 文件示例：[export](pathname:///assets/319783040_export)

:::warning
在客户端设备上通过二维码/文件导入时，必须指定最低限度的参数。注意：如果客户端地址字段留空，生成二维码时会添加默认 IP 地址 [192.168.177.2/24](http://192.168.177.2/24 "Follow link")。

Example:

```
interface: wireguard1
public-key: v/oIzPyFm1FPHrqhytZgsKjU7mUToQHLrW+Tb5e601M=
private-key: KMwxqe/iXAU8Jn9dd1o5pPdHep2blGxNWm9I944/I24=
allowed-address: 192.168.88.3/24
client-address: 192.168.88.3/32
client-endpoint: example.com:13231
```

**警告：** 使用 `/interface/wireguard/wg-import` file= 时，可能会出现 Could not parse 错误；如果 WireGuard 导入文件以 # 开头，请按示例清理后再使用：

```
[Interface]  
Address =192.168.88.3/24  
ListenPort = 13533  
PrivateKey = UBLqJEFZZf9wszZSUF2BPWa9dsMX99RbEcxlNfxWffk=
```

我已准备好按简体中文（中国大陆）的 RouterOS 文档规范进行翻译。请发送需要翻译的文档内容。

```
/interface/wireguard/wg-import config-string="  
[Interface]  
Address =192.168.88.3/24  
ListenPort = 13533  
PrivateKey = UBLqJEFZZf9wszZSUF2BPWa9dsMX99RbEcxlNfxWffk=  
[Peer]  
PublicKey = EoF7HlFu3fbOnuYbyGqLMJkPZgQk9n3WwONZuJZ6qWc=  
Endpoint = 199.168.100.10:51820  
AllowedIPs = 0.0.0.0/0  
PersistentKeepalive = 25"
```
:::

### 只读属性 {#read-only-properties-1}

| 属性 | 说明 |
| :-- | :-- |
| **current-endpoint-address** (*IP/IPv6*) | 来自对端的、已正确通过认证的数据包的最新源 IP 地址。 |
| **current-endpoint-port** (*integer*) | 来自对端的、已正确通过认证的数据包的最新源 IP 端口。 |
| **last-handshake** (*integer*) | 距上次成功握手的时间，单位为秒。 |
| **rx** (*integer*) | 从对端接收的总字节数。 |
| **tx** (*integer*) | 向对端发送的总字节数。 |

:::note
当回复流量出现源地址错误的问题时，常见的解决方法是使用 NAT 将数据包源地址转换为 loopback 接口地址。这样可确保数据包在网络上回传时源地址保持一致且正确。
:::

### 应用示例 {#application-examples}

### 站点到站点 WireGuard 隧道 {#site-to-site-wireguard-tunnel}

如下所示考虑该设置。两台远程办公室路由器连接到互联网，办公室工作站位于 NAT 之后。每个办公室都有各自的本地子网：Office1 为 10.1.202.0/24，Office2 为 10.1.101.0/24。两个远程办公室都需要安全隧道，以连接到路由器后方的本地网络。

![](/img/e82d4ebd9d1188e7.webp)

#### WireGuard 接口配置 {#wireguard-interface-configuration}

首先，必须在两个站点上配置 WireGuard 接口，以允许自动生成私钥和公钥。两台路由器的命令相同：

```ros
/interface/wireguard
add listen-port=13231 name=wireguard1
```

现在打印接口详情时，私钥和公钥都应可见，以便进行交换。

:::warning
远程侧设备永远不需要任何私钥，因此得名 private。
:::

**Office1**

```ros
/interface/wireguard/print 
Flags: X - disabled; R - running 
 0  R name="wireguard1" mtu=1420 listen-port=13231 private-key="yKt9NJ4e5qlaSgh48WnPCDCEkDmq+VsBTt/DDEBWfEo=" 
      public-key="u7gYAg5tkioJDcm3hyS7pm79eADKPs/ZUGON6/fF3iI=" 
```

**Office2**

```ros
/interface/wireguard/print 
Flags: X - disabled; R - running 
 0  R name="wireguard1" mtu=1420 listen-port=13231 private-key="KMwxqe/iXAU8Jn9dd1o5pPdHep2blGxNWm9I944/I24=" 
      public-key="v/oIzPyFm1FPHrqhytZgsKjU7mUToQHLrW+Tb5e601M=" 
```

#### 对端配置 {#peer-configuration}

对端配置定义谁可以使用 WireGuard 接口，以及可以通过该接口发送何种流量。要标识远程对端，必须结合已创建的 WireGuard 接口指定其公钥。

**Office1**

```ros
/interface/wireguard/peers
add allowed-address=10.1.101.0/24,10.255.255.2/32 endpoint-address=192.168.80.1 endpoint-port=13231 interface=wireguard1 \
public-key="v/oIzPyFm1FPHrqhytZgsKjU7mUToQHLrW+Tb5e601M="
```

**Office2**

```ros
/interface/wireguard/peers
add allowed-address=10.1.202.0/24,10.255.255.1/32 endpoint-address=192.168.90.1 endpoint-port=13231 interface=wireguard1 \
public-key="u7gYAg5tkioJDcm3hyS7pm79eADKPs/ZUGON6/fF3iI="
```

#### IP 和路由配置 {#ip-and-routing-configuration}

最后，必须配置 IP 和路由信息，以允许流量通过隧道发送。

**Office1**

```ros
/ip/address
add address=10.255.255.1/30 interface=wireguard1
/ip/route
add dst-address=10.1.101.0/24 gateway=wireguard1
```

**Office2**

```ros
/ip/address
add address=10.255.255.2/30 interface=wireguard1
/ip/route
add dst-address=10.1.202.0/24 gateway=wireguard1
```

#### 防火墙注意事项 {#firewall-considerations}

RouterOS 的默认防火墙会阻止隧道正常建立。应在两个站点上的任何丢弃规则之前，在“input”链中接受该流量。

**Office1**

```ros
/ip/firewall/filter
add action=accept chain=input dst-port=13231 protocol=udp src-address=192.168.80.1
```

**Office2**

```ros
/ip/firewall/filter
add action=accept chain=input dst-port=13231 protocol=udp src-address=192.168.90.1
```

此外，“forward”链也可能限制子网之间的通信，因此也应在任何丢弃规则之前接受此类流量。

**Office1**

```ros
/ip/firewall/filter
add action=accept chain=forward dst-address=10.1.202.0/24 src-address=10.1.101.0/24
add action=accept chain=forward dst-address=10.1.101.0/24 src-address=10.1.202.0/24
```

**Office2**

```ros
/ip/firewall/filter
add action=accept chain=forward dst-address=10.1.101.0/24 src-address=10.1.202.0/24
add action=accept chain=forward dst-address=10.1.202.0/24 src-address=10.1.101.0/24
```

## RoadWarrior WireGuard 隧道 {#roadwarrior-wireguard-tunnel}

### RouterOS 配置 {#routeros-configuration}

添加新的 WireGuard 接口，并为其分配 IP 地址。

```ros
/interface/wireguard
add listen-port=13231 name=wireguard1
/ip/address
add address=192.168.100.1/24 interface=wireguard1
```

添加新的 WireGuard 接口会自动生成一对私钥和公钥。需要在远程设备上配置公钥。要获取公钥值，只需打印接口详细信息。

```ros
[admin@home] > /interface/wireguard/print 
Flags: X - disabled; R - running 
 0  R name="wireguard1" mtu=1420 listen-port=13231 private-key="cBPD6JNvbEQr73gJ7NmwepSrSPK3np381AWGvBk/QkU=" 
      public-key="VmGMh+cwPdb8//NOhuf1i1VIThypkMQrKAO9Y55ghG8=" 
```

接下来的步骤中，需要确定远程设备的公钥。获取后，指定远程设备的公钥以及允许通过 WireGuard 隧道通信的地址，添加新的对等体。

```ros
/interface/wireguard/peers
add allowed-address=192.168.100.2/32 interface=wireguard1 public-key="<paste public key from remote device here>"
```

## 防火墙注意事项 {#firewall-considerations-1}

如果已配置默认防火墙或严格防火墙，则需要允许远程设备与你的设备建立 WireGuard 连接。

```ros
/ip/firewall/filter
add action=accept chain=input comment="allow WireGuard" dst-port=13231 protocol=udp place-before=1
```

要允许远程设备连接 RouterOS 服务（例如请求 DNS），请在 input 链中允许 WireGuard 子网。

```ros
/ip/firewall/filter
add action=accept chain=input comment="allow WireGuard traffic" src-address=192.168.100.0/24 place-before=1
```

或者，直接将 WireGuard 接口添加到“LAN”接口列表即可。

```ros
/interface/list/member
add interface=wireguard1 list=LAN
```

### iOS 配置 {#ios-configuration}

从 App Store 下载 WireGuard 应用。打开该应用，并从零开始创建新配置。

![](/img/e4c782efd1e4a573.webp)

首先，为连接设置“Name”，并选择生成密钥对。生成的公钥是在 RouterOS 端配置对端所必需的。

**![](/img/595359132947760c.webp)**

在“Addresses”字段中指定一个与服务器端配置处于同一子网的 IP 地址。该地址将用于通信。本示例中，RouterOS 端使用了 192.168.100.1/24。此处可以使用 192.168.100.2。

如有必要，请配置 DNS 服务器。如果在 RouterOS 端的 IP/DNS 部分中将 allow-remote-requests 设置为 yes，则可在此处指定远程 WireGuard IP 地址。

**![](/img/e2f9bce3143b113d.webp)**

点击“Add peer”，将显示更多参数。

“Public key”值是在 RouterOS 一侧的 WireGuard 接口上生成的公钥值。

“Endpoint”是 RouterOS 设备的 IP 或 DNS（带端口号），iOS 设备可通过互联网与该设备通信。

“Allowed IPs”设置为 0.0.0.0/0，以允许所有流量通过 WireGuard 隧道发送。

![](/img/ff125611431949f1.webp)

```ros
Depending on your configuration, you may need to add a NAT rule
chain=dstnat action=dst-nat to-ports=port protocol=udp in-interface=interface dst-port=port
```

### Windows 10 配置 {#windows-10-configuration}

从 WireGuard 下载 WireGuard 安装程序  
以管理员身份运行。

![](/img/8e2cdd2818ccadf4.webp)

按 <kbd>Control</kbd>+<kbd>N</kbd> 新建一个空隧道，为接口添加名称，Public key 应自动生成。将其复制到 RouterOS 对等端配置。  
将其添加到服务器配置中，完整配置如下所示（将自动生成的 PrivateKey 保留在 [Interface] 部分：

```actionscript3
[Interface]
PrivateKey = your_autogenerated_private_key=
Address = 192.168.100.2/24
DNS = 192.168.100.1

[Peer]
PublicKey = your_MikroTik_public_KEY=
AllowedIPs = 0.0.0.0/0
Endpoint = example.com:13231
```

保存并激活

## Multi-WAN setup

For WireGuard there is no server-client relationship, both ends can serve as an endpoint and both ends are streaming UDP handshake messages to each other if they have endpoints defined in their configurations (this is not always the case, as you can enable "responder" option in the peer settings, which will allow you to emulate server-client behavior, as "server" peer will only reply to the handshake messages from "client" peers and will not stream the handshake messages by itself).  
Because of the nature described above of the tunnel establishment, handshake messages from different endpoints of the WireGuard tunnel are treated as two separate connections.  
We need to take this into account for the setups with multiple paths to the "client" peer, as this can cause the "server" to reply to the "client" not via incoming route but via some other route, depending on the setup.  
Further you can see a configuration example on how to address this behavior and ensure that the "server" uses incoming route to reply back to the "client".

### Configuration example

This example does not include WireGuard interface configuration as it is applicable to both [RoadWarrior](/docs/virtual-private-networks/wireguard#roadwarrior-wireguard-tunnel) and [Site to Site](/docs/virtual-private-networks/wireguard#site-to-site-wireguard-tunnel) setups with two WAN connections such as [PCC](/docs/high-availability-solutions/load-balancing/per-connection-classifier) setup.  
For these rules to work as intended, you need to enable the "responder" option in WireGuard peer settings, as the "server" could send handshakes via the incorrect interface because routing was not marked.

```ros
/ip/firewall/mangle 
add action=add-src-to-address-list chain=prerouting address-list=WAN2_WireGuard_clients address-list-timeout=1m dst-port=13231 in-interface=ether2 protocol=udp comment="add source IP address of WAN2 incoming WireGuard traffic to address list"
add action=mark-connection chain=output dst-address-list=WAN2_WireGuard_clients dst-port=13231 new-connection-mark=wan2 protocol=udp comment="mark WireGuard connection to the client peer by checking destination address from the address list" 
add action=mark-routing chain=output connection-mark=wan2 dst-port=13231 new-routing-mark=wan2 protocol=udp comment="ensure that WireGuard traffic uses routing table associated with the WAN2 incoming interface"
add action=add-src-to-address-list chain=prerouting address-list=WAN3_WireGuard_clients address-list-timeout=1m dst-port=13231 in-interface=ether3 protocol=udp comment="add source IP address of WAN3 incoming WireGuard traffic to address list"
add action=mark-connection chain=output dst-address-list=WAN3_WireGuard_clients dst-port=13231 new-connection-mark=wan3 protocol=udp comment="mark WireGuard connection to the client peer by checking destination address from the address list" 
add action=mark-routing chain=output connection-mark=wan3 dst-port=13231 new-routing-mark=wan3 protocol=udp comment="ensure that WireGuard traffic uses routing table associated with the WAN3 incoming interface"
 
/ip/firewall/nat 
add action=masquerade chain=srcnat log=yes out-interface=ether2 comment="ensure that packet has source IP of WAN2 interface"
add action=masquerade chain=srcnat log=yes out-interface=ether3 comment="ensure that packet has source IP of WAN3 interface"
```

The first mangle rule is used to catch the source IP address by matching the destination port of the incoming WireGuard handshake and add it to the list which further will be used as a way to mark the outgoing WireGuard handshake. The timeout is used to ensure that in the future the same source IP address can establish a WireGuard tunnel using a different WAN interface.  
The second mangle rule marks connections which are further used to mark routing and also ensures that the mark stays on the connection after the IP address is gone from the address list and the tunnel is established.  
The third mangle rule is used to force the packet to use the correct routing table for the second WAN interface.  
The last NAT rule is required to ensure that the packet is sent out with the correct source IP, as it is not adjusted by the mangle rules and if not implemented, the packet could have a different source IP depending on the setup.
As you can see, the rules are duplicated for WAN3, to ensure that the WAN3 interface is also usable with WireGuard.  
  
This rule set ensures that WireGuard tunnel is established on the interface that received the incoming handshake.

## 2FA setup

[HotSpot](/docs/authentication-authorization-accounting/hotspot-captive-portal) services can be bound to WireGuard interfaces in RouterOSv7. This allows administrators to combine WireGuard’s high-performance encryption with the HotSpot’s captive portal features, supporting additional user-level authentication via local database, User Manager, or RADIUS, and the OTP feature allows strengthening security even more.

### Configuration example

Make sure the Wireguard interface is configured on your device:

```routeros
/interface/wireguard> print 
Flags: X - DISABLED; R - RUNNING 
 0  R name="wg1" mtu=1420 listen-port=49422 
      public-key="MikroTikMikroTikMikroTik=" 
```

Set up HotSpot on Wireguard interface:

```routeros
/ip/hotspot> setup 
Select interface to run HotSpot on 
hotspot interface: wg1

or
/ip/hotspot/add interface=wg1

*Supported from 7.22
```

After HotSpot setup, once a Wireguard peer is connected, additional login to the portal will be required to proceed. Regular HotSpot username/password authorization could be used. For better security it is possible to utilize `/ip/hotspot/user` otp-password or `/user-manager/user` totp-password field. Add user with totp-secret:

```routeros
/ip/hotspot/user/add name=peer1 totp-secret=HVR4CFHAFOWFGGFAGSA5JVTIMMPG6GMT
```

You can find multiple open-source totp generator tools that can provide you with an appropriate key and necessary options to import it into your "authenticator" app.

Once setup is complete, launch Wireguard on your device, and after successful authorization by the Wireguard/HotSpot server, HotSpot login page will be prompted and you will need to enter the HotSpot username and totp 6-symbol password (that is changing once in 30 seconds) from the "authenticator" app.

It is strongly recommended to use an HTTPS login page for HotSpot, and make sure the Wireguard peer has an option to verify the login page certificate.
