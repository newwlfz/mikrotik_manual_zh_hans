---
sidebar_key: "getting-started/networking-fundamentals"
title: "网络基础"
description: "RouterOS 用户的网络基础知识：OSI 和 TCP/IP 模型、以太网和 MAC 地址、IPv4 地址和子网掩码、点对点寻址、ARP 及其接口模式、代理 ARP，以及 TCP 如何建立、控制速率和关闭连接。"
tags:
  - 'osi'
  - 'fundamentals'
  - 'arp'
  - 'ip'
  - 'ipv4'
source: https://manual.mikrotik.com/docs/getting-started/networking-fundamentals
captured_at: '2026-12-18T09:09:40.362Z'
pagination_prev: null
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "网络基础"
---

计算机网络由许多协同工作的组件和协议构成。本页说明手册其余部分所依赖的基础知识：网络各层如何组合、以太网和 IPv4 如何为设备编址、ARP 如何连接两者，以及 TCP 如何可靠地传输数据。IPv6 基础知识位于单独的页面：

- [IPv6 地址](/docs/getting-started/networking-fundamentals/ipv6-addresses)：地址类型、表示法、链路本地地址和 EUI-64 地址。
- [IPv6 邻居发现](/docs/getting-started/networking-fundamentals/ipv6-neighbor-discovery)：路由器通告和无状态地址自动配置。

## 网络模型 {#network-models}

**OSI 模型**和 **TCP/IP 模型**将网络通信划分为多个层。每一层使用下一层的服务，并向上一层提供服务。

### OSI 模型 {#osi-model}

开放系统互连（OSI）模型共有七层。它被设计为构建网络系统的标准架构。如今它主要用作教学工具，因为真实网络并不像该模型所描述的那样严格分层。

- **第 7 层（应用层）**：定义服务器与客户端之间通信的协议，例如 HTTP。当 Web 浏览器下载图像时，由该协议组织并执行请求。
- **第 6 层（表示层）**：确保数据以可用的格式到达。在模型中加密属于这一层，尽管实际协议并不总是遵循这一点（例如 IPsec 在网络层加密）。
- **第 5 层（会话层）**：建立、管理和关闭客户端与服务器之间的会话。
- **第 4 层（传输层）**：将数据流划分为数据块（段），为其编号，并在另一端重新组装。这些段承载于协议头中，例如 TCP 或 UDP。
- **第 3 层（网络层）**：为设备提供逻辑地址。数据承载于 IP 头中，称为数据包。
- **第 2 层（数据链路层）**：将数据承载于链路头中，例如 802.3（Ethernet）或 802.11（无线），称为帧。该层还处理链路上的流量控制。
- **第 1 层（物理层）**：发送和接收比特的介质：电信号或无线电信号以及硬件接口。

### TCP/IP 模型 {#tcpip-model}

TCP/IP 模型与 OSI 模型目的相同，但它与当今网络所使用的协议相对应，因此在实际故障排查中更为实用。它分为四层：

- **应用层（4）**：合并了 OSI 模型的应用层、表示层和会话层。
- **传输层（3）**：与 OSI 传输层相同（TCP、UDP）。
- **Internet 层（2）**：承担与 OSI 网络层相同的职能（IP、ICMP）。
- **链路层（1）**：也称为网络接入层。它合并了 OSI 的第 1 层和第 2 层，处理节点之间数据的物理交换。

| TCP/IP | OSI 模型 | 协议 |
| :-- | :-- | :-- |
| 应用层 | 应用层 | DNS、DHCP、HTTP、SSH 等 |
| | 表示层 | JPEG、MPEG、PICT 等 |
| | 会话层 | PAP、SCP、ZIP 等 |
| 传输层 | 传输层 | TCP、UDP |
| 互联网层 | 网络层 | ICMP、IGMP、IPv4、IPv6、IPsec |
| 链路层 | 数据链路层 | ARP、CDP、MPLS、PPP 等 |
| | 物理层 | Bluetooth、Ethernet、Wi-Fi 等 |

## Ethernet

以太网是使用最广泛的链路层（OSI 第 2 层）协议。以太网中的每个节点都有唯一地址，即 **MAC 地址**（Media Access Control address，媒体访问控制地址），也称为以太网地址。

MAC 地址长度为 48 位。过去它由制造商固定，但如今更改它很常见，RouterOS 可在接口上设置自定义 MAC 地址。常见格式为以冒号分隔的六个十六进制数，例如 `D4:CA:6D:01:22:96`。

RouterOS 会在其配置中显示每个类以太网接口（Ethernet、wireless、VPLS 等）的 MAC 地址：

```ros
[admin@MikroTik] > /interface/ethernet/print
Flags: R - RUNNING
Columns: NAME, MTU, MAC-ADDRESS, ARP
#   NAME     MTU  MAC-ADDRESS        ARP
0 R ether1  9001  02:FF:D5:5D:51:27  enabled
```

以太网帧通过以下三种方式之一交付：

- **单播**：帧携带一个节点的 MAC 地址。在共享介质（集线器，或无线信号覆盖范围内的所有接收方）上，每个节点都会收到该帧，但只有 MAC 地址匹配的节点会接受它，除非接口处于混杂模式。
- **广播**：帧被发送到特殊地址 `FF:FF:FF:FF:FF:FF`。二层网络上的每个节点都会接受它，交换机则将其转发到所有端口。
- **组播**：帧被发送到组播地址，并由所有配置为监听该地址的节点接收。

## IP 网络 {#ip-networking}

以太网足以在同一以太网网络的两个节点之间交付数据，但无法跨越其他网络交付到数跳之外的节点。为此，网络层（OSI 第 3 层）使用 Internet Protocol（IP），为每台主机分配唯一的逻辑地址。

大多数网络使用 **IPv4**，其地址为 32 位，以点分十进制表示法书写（`192.168.88.1`）。**IPv6** 使用 128 位地址，应用日益广泛。

一个接口可以有多个 IP 地址，也可以没有。没有地址的物理接口仍然可以承载流量：例如网桥端口或仅承载 PPPoE 连接的接口。请在网桥接口上设置网桥的 IP 地址，而不是在其端口上设置：网桥端口上的地址会带有 `S`（slave）标志，并且路由器不会为其网络添加路由。

### Netmasks

IP 网络是地址的一个范围，**netmask** 指明地址中哪一部分标识网络。子网掩码通常写成标识网络的位数，例如 `/24`。同一掩码也可以用点分十进制表示法书写：24 位子网掩码为 `255.255.255.0`。

### IPv4 地址 {#ipv4-addresses}

IPv4 地址有四个字节，分为四个 8 位字段，称为八位组。每个八位组写成十进制数，各八位组之间用点分隔。例如：

```text
11000000 10101000 00000011 00011000 => 192.168.3.24
```

`192.168.3.24/24` 的子网掩码就是这样得出地址范围的：

```text
11000000 10101000 00000011 00011000 => 192.168.3.24
11111111 11111111 11111111 00000000 => /24 or 255.255.255.0
```

掩码覆盖前 24 位，因此最后一个八位组可以自由分配，范围为 `192.168.3.0` 到 `192.168.3.255`。该范围包含三类地址：

- **网络地址**：范围中的第一个地址，用于标识网络（本例中为 `192.168.3.0`）。
- **广播地址**：范围中的最后一个地址（`192.168.3.255`）。发送到该**定向广播**地址的数据包会到达网络中的所有主机，因此发送方只需发送一次数据，每个接收方都能收到一份副本。地址 `255.255.255.255` 是**受限广播**：它到达本地网段上的所有主机，路由器不会转发该数据包。
- **单播地址**：范围中的其他所有地址，用于标识单个主机（本例中为 `192.168.3.1` 到 `192.168.3.254`）。

与以太网一样，**多播**也有专用的地址范围。多播地址代表一组有意接收数据的主机。在 IPv4 中，`224.0.0.0` 到 `239.255.255.255` 是多播地址。发送方从其单播地址向组地址发送单个数据包，沿途的路由器会将其复制给已加入该组的每个接收方。

![Three clouds of hosts: in unicast one host sends to one other host, in broadcast one host sends to every host, in multicast one host sends to the group of interested hosts only](/img/ae89b1af09de96ce.png)

部分地址范围保留用于特殊用途：

- [私有地址范围（RFC 1918）](https://tools.ietf.org/html/rfc1918)，仅用于本地网络。它们不在互联网上路由：
  - `10.0.0.0/8`：`10.0.0.0` 至 `10.255.255.255`
  - `172.16.0.0/12`：`172.16.0.0` 至 `172.31.255.255`
  - `192.168.0.0/16`：`192.168.0.0` 至 `192.168.255.255`
- `198.18.0.0/15`：基准测试。
- `192.88.99.0/24`：6to4 中继任播（已被 RFC 7526 弃用）。
- `192.0.2.0/24`、`198.51.100.0/24`、`203.0.113.0/24`：文档用途。
- `169.254.0.0/16`：当没有其他可用地址时，主机自行分配的链路本地地址。

#### 点对点寻址 {#point-to-point-addressing}

点对点链路是仅包含两个节点的三层网络，例如用一根线缆连接的两台路由器。为节省地址空间，可通过以下两种方式之一为这类链路分配地址：

- 使用 `/31` 网络：该范围中的两个地址分别是两台主机，且该范围没有网络地址或广播地址。
- 使用 `/32` 地址，并将另一端的地址设置为每个地址的网络地址。例如：

  ```mermaid
  flowchart LR
    H1 --- H2

    H1["**Host 1**<br />____________________<br /> **Address**: 192.168.0.1/32<br />**Network**: 192.168.0.2"]
    H2["**Host 2**<br />____________________<br /> **Address**: 192.168.0.2/32<br />**Network**: 192.168.0.1"]

    style H1 text-align:left
    style H2 text-align:left
  ```

#### 地址配置 {#address-configuration}

在 [`/ip/address`](/docs/cli-reference/ip/address) 中添加 IPv4 地址，子网掩码写在斜杠之后。以下命令为本地网络的网桥分配网络 `192.168.88.0/24` 中的地址 `192.168.88.1`：

```ros
/ip/address/add address=192.168.88.1/24 interface=bridge1
```

使用 `/32` 方法时，两台直连的路由器可以使用不相关网段的地址，而无需为链路消耗整个子网。每台路由器在 `network` 中设置对端的地址：

路由器 1：

```ros
/ip/address
add address=10.1.1.1/32 interface=ether2 network=172.16.1.1
```

路由器 2：

```ros
/ip/address
add address=172.16.1.1/32 interface=ether2 network=10.1.1.1
```

随后，每台路由器都会拥有一条通往对端地址的直连路由，两台路由器即可互相通信。在 Router 1 上：

```ros
[admin@MikroTik] > /ip/route/print where dst-address=172.16.1.1/32
Flags: D - DYNAMIC; A - ACTIVE; c - CONNECT
Columns: DST-ADDRESS, GATEWAY, ROUTING-TABLE, DISTANCE
    DST-ADDRESS    GATEWAY  ROUTING-TABLE  DISTANCE
DAc 172.16.1.1/32  ether2   main                  0
[admin@MikroTik] > /ping 172.16.1.1 count=3
  SEQ HOST                                     SIZE TTL TIME       STATUS
    0 172.16.1.1                                 56  64 973us
    1 172.16.1.1                                 56  64 631us
    2 172.16.1.1                                 56  64 631us
    sent=3 received=3 packet-loss=0% min-rtt=631us avg-rtt=745us
   max-rtt=973us
```

## ARP 与整体协同 {#arp-and-tying-it-all-together}

IP 数据包使用 IP 地址进行寻址，但在以太网中，承载数据包的帧是按 MAC 地址投递的。发送方必须查明目标 IP 地址对应哪个 MAC 地址。

这正是**地址解析协议（ARP）**的职责所在：它将主机的 **IPv4** 地址映射为其硬件（MAC）地址。ARP 的定义见 [RFC 826](https://tools.ietf.org/html/rfc826)。IPv6 不使用 ARP，它改用组播[邻居发现](/docs/getting-started/networking-fundamentals/ipv6-neighbor-discovery)消息来解析地址。

每台网络设备都维护一张记录其使用的 ARP 表项的表。默认情况下，该表是动态构建的。为提高网络安全性，可以改为使用静态表项来构建其中的部分或全部内容。

当主机要向同一本地网络中的另一台主机发送 IP 数据包时，它会在自己的 ARP 表中查找目的主机的 MAC 地址。如果表中没有该地址，主机就会发送 ARP 请求：这是一条向网络上所有设备广播的消息，要求具有该 IP 地址的设备回复自己的 MAC 地址。拥有该 IP 地址的设备会以 ARP 应答作为响应，其中携带自己的 MAC 地址：

```mermaid
sequenceDiagram
    participant A as Host A<br/>192.168.99.1
    participant B as Host B<br/>192.168.99.2
    participant C as Host C<br/>192.168.99.3
    A->>B: ARP request (broadcast): who has 192.168.99.3?
    A->>C: ARP request (broadcast): who has 192.168.99.3?
    C->>A: ARP reply (unicast): 192.168.99.3 is at the MAC address of C
    A->>C: ICMP echo request (ping)
    C->>A: ICMP echo reply
```

要在路由器上查看该过程，请通过各自 `ether2` 端口将三台 RouterOS 设备连接到同一以太网，并为每台设备添加一个地址。

**Host A**：

```ros
/ip/address/add address=192.168.99.1/24 interface=ether2
```

**Host B**：

```ros
/ip/address/add address=192.168.99.2/24 interface=ether2
```

**Host C**：

```ros
/ip/address/add address=192.168.99.3/24 interface=ether2
```

在 **Host A** 上，启动 [数据包嗅探器](/docs/cli-reference/tool/sniffer)（它将数据包保存到文件），对 **Host C** 执行一次 ping，然后停止嗅探器：

```ros
/tool/sniffer/set file-name=arp.pcap filter-interface=ether2
/tool/sniffer/start
/ping 192.168.99.3 count=1
/tool/sniffer/stop
```

从路由器下载 `arp.pcap`，并在 Wireshark 或其他数据包分析器中打开。其中包含四个数据包：

```text
    1 0.000000000 2e:f6:6d:87:b6:4c → Broadcast    ARP 42 Who has 192.168.99.3? Tell 192.168.99.1
    2 0.000411833 32:07:40:aa:9f:d7 → 2e:f6:6d:87:b6:4c ARP 42 192.168.99.3 is at 32:07:40:aa:9f:d7
    3 0.000418229 192.168.99.1 → 192.168.99.3 ICMP 70 Echo (ping) request  id=0xff00, seq=0/0, ttl=255
    4 0.000750811 192.168.99.3 → 192.168.99.1 ICMP 70 Echo (ping) reply    id=0xff00, seq=0/0, ttl=64 (request in 3)
```

- **Host A** 广播一个 **ARP** 请求，询问谁拥有 `192.168.99.3`。
- **Host C** 回复 `192.168.99.3` 位于其 MAC 地址。
- 两台主机将彼此添加到各自的 **ARP** 表中，随后即可发送 ICMP（ping）数据包。

两台主机的 ARP 表（[`/ip/arp/print`](/docs/cli-reference/ip/arp)）现在都保存有另一台主机的条目：

```ros
[admin@HostA] > /ip/arp/print where interface=ether2
Flags: D - DYNAMIC; C - COMPLETE
Columns: ADDRESS, MAC-ADDRESS, INTERFACE, VRF, STATUS
#    ADDRESS       MAC-ADDRESS        INTERFACE  VRF   STATUS
0 DC 192.168.99.3  32:07:40:AA:9F:D7  ether2     main  reachable

[admin@HostC] > /ip/arp/print where interface=ether2
Flags: D - DYNAMIC; C - COMPLETE
Columns: ADDRESS, MAC-ADDRESS, INTERFACE, VRF, STATUS
#    ADDRESS       MAC-ADDRESS        INTERFACE  VRF   STATUS
1 DC 192.168.99.1  2E:F6:6D:87:B6:4C  ether2     main  reachable
```

**Host B** 也收到了该广播请求，但没有为 **Host A** 添加条目。

### ARP 模式 {#arp-modes}

每个支持 **ARP** 的接口都有一个 `arp` 设置，用于改变路由器在该接口上使用 ARP 的方式：

- **enabled**：路由器自动解析地址，并向 ARP 表添加动态条目。这是默认设置。
- **disabled**：路由器不发送 ARP 请求，也不响应其他主机的请求。此时双方都需要静态 ARP 条目，否则无法互相通信。例如，**Host A** 上禁用 ARP 且仅能访问 **Host C** 时：

  主机 A：

  ```ros
  /interface/ethernet/set ether2 arp=disabled
  /ip/arp/add mac-address=32:07:40:AA:9F:D7 address=192.168.99.3 \
      interface=ether2
  ```

  主机 C：

  ```ros
  /ip/arp/add mac-address=2E:F6:6D:87:B6:4C address=192.168.99.1 \
      interface=ether2
  ```

- **reply-only**：路由器会应答 ARP 请求，但不发送自己的 ARP 请求，也不学习动态条目，因此它只能到达其 `/ip/arp` 表中存在静态条目的邻居。与 `disabled` 不同，其他主机不需要为路由器添加静态条目。
- **proxy-arp**：路由器会应答那些针对它可通过另一个接口到达的地址的 ARP 请求，从而在直连网络之间充当透明代理。例如，可用它向拨入（PPP、PPPoE、PPTP）客户端分配与本地网络同一地址范围的地址。下一节中的代理 ARP 示例展示了其工作方式。
- **local-proxy-arp**：路由器对从同一个接口进入并从该接口发出的流量执行代理 ARP。在 LAN 中，两台主机通常直接通信，不经过路由器。使用 `local-proxy-arp` 时，路由器会以自身的 MAC 地址（而不是另一台主机的 MAC 地址）应答该接口上主机的 ARP 请求。

  例如，当主机 A（`192.168.88.2/24`）请求主机 B（`192.168.88.3/24`）的 MAC 地址时，路由器会以自身的 MAC 地址应答。于是主机 A 和主机 B 的 ARP 表相互指向路由器，由路由器在两者之间转发流量。一种典型用法是带有隔离网桥端口（`horizon` 值相同）的网桥，此时同一子网中的主机只能通过路由器在第三层相互通信：

  ```ros
  /interface/bridge
  add arp=local-proxy-arp name=bridge1
  /interface/bridge/port
  add bridge=bridge1 horizon=1 interface=ether2
  add bridge=bridge1 horizon=1 interface=ether3
  add bridge=bridge1 horizon=1 interface=ether4
  ```

  该技术还有其他名称：
  - VLAN 聚合（RFC 3069）。
  - Private VLAN（Cisco、Allied Telesis）。
  - 源端口过滤或端口隔离（Hewlett-Packard）。
  - MAC 强制转发（Ericsson，RFC 草案）。

### 代理 ARP 示例 {#proxy-arp-example}

在该网络中，路由器连接两个子网：`ether2` 上的 `172.16.1.0/24` 和 `ether3` 上的 `172.16.2.0/24`。**主机 A** 错误地使用了 `/16` 子网掩码，因此认为整个 `172.16.0.0/16` 范围（包括**主机 D**）都位于自身所在的网段。**主机 D** 使用路由器（`172.16.2.254`）作为网关：

```mermaid
flowchart TB
  subgraph SA["Subnet A: 172.16.1.0/24"]
    A["Host A<br/>172.16.1.2/16"]
  end
  R["Router<br/>ether2: 172.16.1.254/24<br/>ether3: 172.16.2.254/24"]
  subgraph SB["Subnet B: 172.16.2.0/24"]
    D["Host D<br/>172.16.2.3/24"]
  end
  A --- R
  R --- D
```

为了访问**主机 D**（`172.16.2.3`），**主机 A**（`172.16.1.2`）不会将数据包发送到网关，而是在子网 A 上广播 ARP 请求。该广播会到达路由器的 `ether2`，但不会到达**主机 D**，因为路由器不会转发二层广播。如果没有代理 ARP，就没有任何设备应答，**主机 A** 也就无法访问**主机 D**。

在路由器的 `ether2` 上启用代理 ARP：

```ros
/interface/ethernet/set ether2 arp=proxy-arp
```

路由器知道 `172.16.2.3` 位于它可到达的另一个子网，因此它使用自己的 MAC 地址自行应答该请求。实际上，它表示：“将这些数据包发给我，由我来转发。”`ether2` 上的数据包分析器显示来自**主机 A** 的请求：

```text
Address Resolution Protocol (request)
    Hardware type: Ethernet (1)
    Protocol type: IPv4 (0x0800)
    Hardware size: 6
    Protocol size: 4
    Opcode: request (1)
    Sender MAC address: 62:d8:bc:cd:96:a9 (62:d8:bc:cd:96:a9)
    Sender IP address: 172.16.1.2
    Target MAC address: 00:00:00_00:00:00 (00:00:00:00:00:00)
    Target IP address: 172.16.2.3
```

路由器的应答，该应答以其 `ether2` 的 MAC 地址作为 **Host D** 的地址：

```text
Address Resolution Protocol (reply)
    Hardware type: Ethernet (1)
    Protocol type: IPv4 (0x0800)
    Hardware size: 6
    Protocol size: 4
    Opcode: reply (2)
    Sender MAC address: 92:e8:17:7b:46:cc (92:e8:17:7b:46:cc)
    Sender IP address: 172.16.2.3
    Target MAC address: 62:d8:bc:cd:96:a9 (62:d8:bc:cd:96:a9)
    Target IP address: 172.16.1.2
```

**Host A** 将该应答添加到自己的 ARP 表中。当 **Host A** 是 RouterOS 设备时，其 ARP 表如下：

```ros
[admin@HostA] > /ip/arp/print where interface=ether2
Flags: D - DYNAMIC; C - COMPLETE
Columns: ADDRESS, MAC-ADDRESS, INTERFACE, VRF, STATUS
#    ADDRESS     MAC-ADDRESS        INTERFACE  VRF   STATUS
5 DC 172.16.2.3  92:E8:17:7B:46:CC  ether2     main  reachable
```

从此以后，**Host A** 发往 **Host D** 的所有数据包都发往路由器的 MAC 地址，再由路由器转发给 **Host D**。**Host A** 与之通信的子网 B 中每台其他主机也同样如此：使用代理 ARP 时，多个 IP 地址会映射到路由器的同一个 MAC 地址。

### 免费 ARP {#gratuitous-arp}

RouterOS 可以使用 [`/tool/traffic-generator/inject`](/docs/cli-reference/tool/traffic-generator/inject) 工具生成免费 ARP 请求。以下示例发送一个免费 ARP 请求，用于更新远程设备上的 ARP 表：

```ros
/tool/traffic-generator/inject interface=ether2 \
data="ffffffffffff4c5e0c14ef78080600010800060400014c5e0c14ef780a057a01ffffffffffff0a057a01000000000000000000000000000000000000"
```

将 MAC 地址（`4c5e0c14ef78`）和 IP 地址（`0a057a01`）替换为需要更新 ARP 表的设备的地址，将 `ether2` 替换为发送请求的接口。接收方设备必须支持免费 ARP 请求。流量生成器需要使用 [Device-mode](/docs/system-information-and-utilities/device-mode) 的 `traffic-gen` 功能。

## 传输层 {#transport-layer}

传输层协议在应用程序之间端到端地传输数据。其中一些协议确保数据包按顺序到达且不出错：接收方确认收到的数据，发送方重传丢失的数据包。

最知名、使用最广泛的协议是 **传输控制协议（TCP）**。它面向连接，并具备可靠数据传输机制。

无连接的 **用户数据报协议（UDP）** 是另一种常用协议，用于简单的数据传输。

### TCP 协议工作原理 {#tcp-protocol-operation}

面向连接的协议在建立连接之前不发送任何数据。**TCP** 通过握手建立连接，结果是形成一条端到端虚拟（逻辑）电路，具备流量控制和确认机制，以实现可靠传输。TCP 使用多种报文类型来建立和关闭连接。

**三次握手**：

1. 发起连接的 **HostA** 向 **HostB** 发送一个 **SYN**（同步）数据包，其中包含建议的初始序列号。
2. **HostB** 收到 **SYN** 后回复一个数据包，其 TCP 头部同时设置了 **SYN** 和 **ACK** 标志（SYN-ACK）。
3. **HostA** 收到 SYN-ACK 后回复一个 **ACK**（确认）数据包。当 **HostB** 收到该 **ACK** 时，连接**建立完成**。

```mermaid
sequenceDiagram
    HostA->>HostB: SYN
    HostB->>HostA: SYN-ACK
    HostA->>HostB: ACK
Note right of HostB: Established
```

传输过程中，接收方会确认收到的数据。发送方发送数据包后，会等待确认。如果未及时收到 **ACK**，发送方会重新发送该数据包。

如果发送方发送数据的速度快于接收方处理数据的速度，接收方会将数据存储在缓冲区中。当缓冲区已满时，接收方会丢弃放不下的数据，发送方必须重新发送这些数据，从而降低传输速度。

TCP 通过基于窗口的流量控制来避免这种情况。在每个 TCP 段中，接收方设置窗口字段：即其缓冲区准备接收的数据量（以字节为单位）。发送方只发送窗口允许的数据量，然后等待带有更新窗口的确认。

当接收方应用程序处理数据的速度与数据到达的速度一样快时，接收方会在每次确认时通告更大的窗口。当发送方更快时，数据会填满缓冲区，接收方会通告零窗口。收到零窗口的发送方会停止发送，直到收到大于零的窗口。窗口机制示例：

1. **HostA** 以 1000 字节的窗口开始，并发送一个 1000 字节的段。
2. **HostB** 确认该段，并将窗口增大到 2000 字节。
3. **HostA** 收到 **ACK**，并发送两个 1000 字节的段。
4. **HostB** 将窗口增大到 3000 字节。**HostA** 发送三个段并等待确认。
5. 这三个段填满 **HostB** 缓冲区的速度快于其应用程序处理数据的速度，因此 **HostB** 通告零窗口，**HostA** 在发送更多数据前等待。
6. 当缓冲区再次有可用空间时，**HostB** 通告更大的窗口，**HostA** 继续传输。

接收方的窗口用于流量控制。发送方也会维护自己的拥塞窗口，发送的数据量不超过两个窗口中较小的一个。拥塞窗口如何增长取决于 TCP 拥塞控制算法，例如 Reno、Vegas 或 Tahoe。

```mermaid
sequenceDiagram
    HostA->>HostB: 1000 bytes (window 1000)
    HostB->>HostA: ACK, window 2000
    HostA->>HostB: 1000 bytes
    HostA->>HostB: 1000 bytes
    HostB->>HostA: ACK, window 3000
rect rgb(185, 50, 50)
    HostA->>HostB: 1000 bytes
    HostA->>HostB: 1000 bytes
    HostA->>HostB: 1000 bytes
Note left of HostB: Buffer is full, stop sending
    HostB->>HostA: ACK, window 0
end
Note left of HostB: Buffer has free space, continue
    HostB->>HostA: ACK, window 1000
```

传输完成后，主机会关闭连接。建立连接需要**三次握手**，而关闭连接需要**四条**消息：每一方都发送一个 **FIN**（结束）并接收一个 **ACK**。

**四次**终止过程：

1. 关闭连接的 **HostA** 发送一个带有 **FIN** 标志的报文段，表示它已发送完数据。
2. **HostB** 收到 **FIN**，用 **ACK** 确认，并进入被动关闭（CLOSE\_WAIT）状态。它仍可以发送数据。当 **HostB** 没有更多数据要发送时，它发送自己的 **FIN** 并进入 LAST\_ACK 状态。
3. **HostA** 收到 **HostB** 的 **FIN**，回送一个 **ACK** 并进入 TIME\_WAIT 状态。
4. **HostB** 收到 **ACK**，连接关闭。

```mermaid
sequenceDiagram
    HostA->>HostB: FIN
Note right of HostB: CLOSE_WAIT
    HostB->>HostA: ACK
    HostB->>HostA: FIN
Note right of HostB: LAST_ACK
    HostA->>HostB: ACK
Note right of HostB: Closed
```

## 另请参阅 {#see-more}

- [RFC 6890](https://tools.ietf.org/html/rfc6890)：所有特殊用途的 IPv4 和 IPv6 地址范围。
- [RFC 3069](https://tools.ietf.org/html/rfc3069)：VLAN 聚合。
- CLI 参考：[`/ip/address`](/docs/cli-reference/ip/address)、[`/ip/arp`](/docs/cli-reference/ip/arp)、[`/interface/ethernet`](/docs/cli-reference/interface/ethernet)、[`/tool/sniffer`](/docs/cli-reference/tool/sniffer)。
