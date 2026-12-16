---
title: "网络基础"
description: "本页介绍 MikroTik RouterOS 中的网络基础知识，涵盖 OSI 和 TCP/IP 模型及其分层、协议，以及 Ethernet 通信细节，包括 MAC 地址和帧转发类型。"
tags:
  - 'osi'
  - 'fundamentals'
  - 'arp'
  - 'ip'
  - 'ipv4'
source: https://manual.mikrotik.com/docs/7.25/getting-started/networking-fundamentals
captured_at: '2026-12-12T06:33:11.813Z'
pagination_prev: null
sidebar_label: "网络基础"
translated_at: "2026-12-16T07:26:45.393Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

计算机网络由多个不同组件和协议共同组成。为理解节点间通信的概念，**OSI 模型**和 **TCP/IP 模型**有助于直观理解节点间的通信方式。

### OSI 模型 {#osi-model}

开放系统互连（OSI）模型是一个 7 层模型，如今被用作教学工具。OSI 模型最初被构想为构建网络系统的标准架构，但在现实网络中，其分层远没有 OSI 模型所暗示的那样明确。

- **第 7 层（应用层）** - 定义服务器与客户端之间通信的协议，例如 HTTP。如果 Web 浏览器需要下载图像，该协议将组织并执行请求；
- **第 6 层（表示层）** - 确保接收的数据采用可用格式。加密在此层进行（但实际上可能并非如此，例如 IPsec）；
- **第 5 层（会话层）** - 负责建立、管理并关闭客户端与服务器之间的会话；
- **第 4 层（传输层）** - 传输层的主要职责是组装和重组，将数据流划分为块（段），分配序号，并封装到协议首部（例如 TCP、UDP）；
- **第 3 层（网络层）** - 负责逻辑设备寻址，数据封装在 IP 首部中，此时称为“数据包”；
- **第 2 层（数据链路层）** - 数据封装在自定义首部中（802.3 Ethernet 或 802.11 无线），此时称为“帧”，并负责流量控制；
- **第 1 层（物理层）** - 用于发送和接收比特的通信介质、电信号和硬件接口；

### TCP/IP 模型 {#tcpip-model}

该模型与 OSI 模型的用途相同，但更适合现代网络故障排查。与 OSI 模型相比，TCP/IP 是四层模型：

- **应用层（4）**：包含 OSI 模型的应用层、表示层和会话层，可显著简化网络故障排查；
- **传输层（3）**：与 OSI 模型中的传输层相同（TCP、UDP 协议）；
- **网际层（2）**：与 OSI 模型中的网络层作用相同（包括 ARP、IP 协议）；
- **链路层（1）**：也称为网络接入层。包含 OSI 模型的第 1 层和第 2 层，因此主要关注网络节点之间的物理数据交换；

| TCP/IP | OSI 模型 | 协议 |
|:--|:--|:--|
| 应用层 | 应用层 | DNS、DHCP、HTTP、SSH 等。 |
| | 表示层 | JPEG、MPEG、PICT 等。 |
| | 会话层 | PAP、SCP、ZIP 等。 |
| 传输层 | 传输层 | TCP、UDP |
| 网际层 | 网络层 | ICMP、IGMP、IPv4、IPv6、IPsec |
| 链路层 | 数据链路层 | ARP、CDP、MPLS、PPP 等。 |
| | 物理层 | Bluetooth、Ethernet、Wi-Fi 等。 |

## Ethernet

在计算机网络中，最常用的链路层协议（OSI Layer2）是 Ethernet 协议。为了通信，每个节点都有一个分配的唯一地址，称为 **MAC**（媒体访问控制地址），有时也称为 Ethernet 地址。

MAC 地址长度为 48 位，通常由制造商固定（不可更改），但如今自定义 MAC 地址已被广泛采用，RouterOS 也支持设置自定义 MAC 地址。

最常用的 MAC 格式是用冒号分隔的 6 个十六进制数（`D4:CA:6D:01:22:96`）

RouterOS 在配置中显示所有类以太网接口（如 Wireless、60G、VPLS）的 MAC 地址。

```ros
[admin@rack1_b32_CCR1036] /interface ethernet> print 
Flags: X - disabled, R - running, S - slave 
 #    NAME                  MTU MAC-ADDRESS       ARP             SWITCH               
 0 R  ether1               1500 D4:CA:6D:01:22:96 enabled        
 1 R  ether2               1500 D4:CA:6D:01:22:97 enabled        
 2 R  ether3               1500 D4:CA:6D:01:22:98 enabled        
 3    ether4               1500 D4:CA:6D:01:22:99 enabled        
 4    ether5               1500 D4:CA:6D:01:22:9A enabled        
 5    ether6               1500 D4:CA:6D:01:22:9B enabled        
 6    ether7               1500 D4:CA:6D:01:22:9C enabled        
 7 R  ether8               1500 D4:CA:6D:01:22:9D enabled        
 8    sfp-sfpplus1         1500 D4:CA:6D:01:22:94 enabled        
 9    sfp-sfpplus2         1500 D4:CA:6D:01:22:95 enabled 
```

在 Ethernet 网络上转发帧有三种类型：

- **单播** - 带有单播地址的帧会发送到冲突域内的所有节点，该冲突域通常是两个节点之间的以太网电缆，或者在无线情况下是所有能够检测到无线信号的接收方。仅 MAC 地址匹配的远程节点会接受该帧，除非启用了混杂模式。
- **广播** - 广播帧使用特殊地址之一（`FF:FF:FF:FF:FF:FF`），所有节点都会接受并在 Layer2 网络中转发该帧。
- **组播** - 配置为监听该地址的所有节点都会接收带有组播地址的帧。

## IP 网络 {#ip-networking}

Ethernet 协议足以在两个节点之间通过 Ethernet 网络传输数据，但不足以在相隔多跳、跨越多个 Ethernet 网段的节点之间传输数据。对于 Internet/网络层（OSI 第 3 层），使用 IP（Internet Protocol）通过唯一的逻辑地址来标识主机。

当前大多数网络使用 **IPv4**，它是采用点分十进制表示法（`192.168.88.1`）书写的 32 位地址，但 **IPv6**（128 位地址）的使用正在扩大。

可以为接口添加多个 IP 地址，也可以不为接口分配任何地址。在网桥或 PPPoE 连接的情况下，物理接口可能没有分配任何地址，但仍完全可用。为加入网桥的物理接口配置 IP 地址，实际上意味着在网桥接口本身上进行设置。

### Netmasks

可能存在多个逻辑网络，而为了确定 IP 地址属于哪个网络，需要使用**子网掩码**。**子网掩码**通常指定为用于标识逻辑网络的位数。该格式也可以采用十进制表示法，例如，24 位子网掩码可以写为 `255.255.255.0`

### IPv4 地址 {#ipv4-addresses}

IPv4 使用 4 字节地址，这些地址被划分为四个 8 位字段，称为八位组。每个八位组都会转换为十进制格式，并用点分隔。例如：

```
11000000 10101000 00000011 00011000 => 192.168.3.24
```

下面进一步查看 192.168.3.24/24，以及如何根据子网掩码确定有效范围：

```
11000000 10101000 00000011 00011000 => 192.168.3.24
11111111 11111111 11111111 00000000 => /24 or 255.255.255.0
```

在此示例中，高 24 位被掩码，剩余范围为 0-255。

- **网络地址** - 范围中的第一个地址用于标识网络（在本示例中，网络地址为 192.168.3.0）

- **广播地址**：该范围中的最后一个/最高地址（在本示例中为 192.168.3.255）。广播地址用于将数据发送到所有可能的目标（**全主机广播**），这样发送方只需发送一次数据，所有接收方都会收到其副本。在 IPv4 协议中，地址 255.255.255.255 用于**本地广播**。此外，还可以向网络广播地址发起定向（受限）广播。
- **单播地址**：该范围中的所有其他地址可用于标识网络中的特定主机（在本示例中，用于标识主机的地址范围为 1 到 254）。

与以太网协议一样，**组播**也有专门的地址范围。组播地址用于关联一组感兴趣的接收方。在 IPv4 中，地址 `224.0.0.0` 到 `239.255.255.255` 被指定为组播地址。发送方从其单播地址向组播组地址发送单个数据报，中间路由器负责制作副本并将其发送给所有已加入相应组播组的接收方；

逻辑 IP 网络、单播、广播和组播示意图：
![](/img/ae89b1af09de96ce.png)

此外，还有一些地址范围保留用于特殊用途：

- [私有地址范围（RFC 1918）](https://tools.ietf.org/html/rfc1918)，仅应在本地网络中使用，通常在转发到互联网时会被丢弃：
  - 10.0.0.0/8 - 起始：10.0.0.0；结束：10.255.255.255
  - 172.16.0.0/12 - 起始：172.16.0.0；结束：172.31.255.255
  - 192.168.0.0/16 - 起始：192.168.0.0；结束：192.168.255.255

- 198.18.0.0/15 - 基准测试
- 192.88.99.0/24 - 6to4 中继任播地址范围
- 192.0.2.0/24、198.51.100.0/24、203.0.113.0/24 - 文档用途
- 169.254.0.0/16 - 自动配置地址范围

#### 点对点寻址 {#point-to-point-addressing}

点对点寻址，顾名思义，可用于构建仅包含两个节点的三层网络。设置此类寻址有两种方式：

- 使用 /31 地址范围
- 当网络地址设置为对端节点的 IP 地址时，使用 /32 地址。  
  例如：

  ```mermaid
  flowchart LR
    H1 --- H2

    H1["**Host 1**<br />____________________<br /> **Address**: 192.168.0.1/32<br />**Network**: 192.168.0.2"]
    H2["**Host 2**<br />____________________<br /> **Address**: 192.168.0.2/32<br />**Network**: 192.168.0.1"]

    style H1 text-align:left
    style H2 text-align:left
  ```

#### 地址配置 {#address-configuration}

考虑这样一种部署：两台路由器通过线缆直连，且不希望浪费地址空间：

Router 1:

```ros
/ip address
add address=10.1.1.1/32 interface=ether1 network=172.16.1.1
```

Router 2:

```ros
/ip address
add address=172.16.1.1/32 interface=ether1 network=10.1.1.1
```

## ARP 与整体协同 {#arp-and-tying-it-all-together}

尽管 IP 数据包使用 IP 地址进行寻址，但实际在一台主机与另一台主机之间传输数据时，必须使用硬件地址。

下面介绍 **Address Resolution Protocol (ARP)**，该协议用于将主机的 **IPv4** 地址映射到硬件地址（MAC）。**ARP** 协议见 [RFC 826](https://tools.ietf.org/html/rfc826)。该协议在 IPv6 中已由组播取代，但只要仍使用 IPv4，该协议便会继续存在。

每台网络设备都有一张表，其中记录当前使用的 ARP 表项。通常该表是动态生成的，但为了提高网络安全性，可以通过添加静态表项，将其部分或全部静态生成。

当局域网中的一台主机要向该网络中的另一台主机发送 IP 数据包时，它必须在其 ARP 缓存中查找目标主机的以太网 MAC 地址。如果目标主机的 MAC 地址不在 ARP 表中，则会发送 ARP 请求，以查找具有相应 IP 地址的设备。ARP 向局域网中的所有设备发送广播请求消息，要求具有指定 IP 地址的设备以其 MAC 地址进行应答。识别出该 IP 地址属于自己的设备会返回带有自身 MAC 地址的 ARP 响应：

![](/img/c1a293bbaaa090ff.jpg)

进行简单配置，并仔细观察 **Host A** 尝试 ping **Host C** 时的处理过程。

首先，在 **Host A** 上添加 IP 地址：

```ros
/ip address add address=10.155.101.225/24 interface=ether1
```

**Host B**:

```ros
/ip address add address=10.155.101.221/24 interface=ether1
```

**Host C**:

```ros
/ip address add address=10.155.101.217/24 interface=ether1
```

运行 [`/tool/sniffer`](/docs/cli-reference/tool/sniffer)，将数据包转储保存到文件，并在 **主机 A** 上运行 Ping 命令：

```ros
/tool sniffer
  set file-name=arp.pcap filter-interface=ether1
  start 
/ping 10.155.101.217 count=1
/tool sniffer stop
```

现在，可以从路由器下载 arp.pcap 文件，并在 Wireshark 中打开进行分析：

![](/img/89cf3cd1daf79e24.png)

- **主机 A** 发送 **ARP** 消息，询问谁拥有“10.155.101.217”
- **主机 C** 回应称，10.155.101.217 可通过 MAC 地址 08:00:27:3C:79:3A 访问
- **主机 A** 和 **主机 C** 现在都已更新各自的 **ARP** 表，并且可以发送 ICMP（ping）数据包

运行 [`/ip/arp/print`](/docs/cli-reference/ip/arp) 查看两台主机的 ARP 表，应能看到相关条目：

```routeros
[admin@host_a] /ip arp> print 
Flags: D - DYNAMIC; C - COMPLETE
Columns: ADDRESS, MAC-ADDRESS, INTERFACE, VRF, STATUS
 #    ADDRESS         MAC-ADDRESS       INTERFACE     VRF   STATUS
 0 DC 10.155.101.217  08:00:27:3C:79:3A ether1        main  reachable

 [admin@host_b] /ip arp> print 
Flags: D - DYNAMIC; C - COMPLETE
Columns: ADDRESS, MAC-ADDRESS, INTERFACE, VRF, STATUS
 #    ADDRESS         MAC-ADDRESS       INTERFACE     VRF   STATUS
 0 DC 10.155.101.225  08:00:27:85:69:B5 ether1        main  reachable
```

某些场景下可能需要不同的行为。RouterOS 允许为支持 **ARP** 的接口配置不同模式：

- **Enabled** - 自动发现 ARP 条目，并将新的动态条目添加到 ARP 表中。这是接口的默认模式。
- **Disabled** - 若接口上禁用 ARP 功能，路由器不会响应客户端发出的 ARP 请求。因此，还需在客户端上添加静态 ARP 条目。例如，
  主机 A：

  ```ros
  /interface/set ether1 arp=disabled
  /ip arp add mac-address=08:00:27:3C:79:3A address=10.155.101.217 interface=ether1
  ```

  Host B:

  ```ros
  /ip arp add mac-address=08:00:27:85:69:B5 address=10.155.101.225 interface=ether1
  ```

- **Reply Only** - 若接口的 ARP 属性设置为 `reply-only`，路由器仅响应 ARP 请求。通过 `/ip/arp` 静态解析邻居 MAC 地址，但无需像禁用 ARP 时那样将路由器的 MAC 地址添加到其他主机的 ARP 表中。

- **代理 ARP** - 正确配置代理 ARP 功能的路由器，可在直连网络之间充当透明代理。例如，如果需要为拨入（PPP、PPPoE、PPTP）客户端分配 IP 地址，且这些地址来自所连接 LAN 使用的同一地址空间，则此行为会很有用。

- **Local Proxy ARP** - 如果接口的 arp 属性设置为 `local-proxy-arp`，则路由器仅在该接口上执行 Proxy ARP。即仅处理进入并离开同一接口的流量。在普通 LAN 中，两个网络主机默认直接相互通信，不经过路由器。
  路由器使用自身接口的 MAC 地址响应所有客户端主机，而不是使用另一主机的 MAC 地址。

  例如，如果主机 A（192.168.88.2/24）查询主机 B（192.168.88.3/24）的 MAC 地址，路由器会使用自身的 MAC 地址响应。换句话说，如果启用 local-proxy-arp，路由器将负责转发主机 A 192.168.88.2 与主机 B 192.168.88.3 之间的流量。主机 A 和主机 B 上的所有 ARP 缓存表项都指向路由器的 MAC 地址。在这种情况下，路由器对整个子网 192.168.88.0/24 执行 local-proxy-arp。

  RouterOS local-proxy-arp 的一个示例可以是带有 DHCP Server 和隔离的网桥端口的网桥配置，其中同一子网中的主机只能通过网桥 IP 在三层上相互访问。

  ```ros
  /interface bridge
  add arp=local-proxy-arp name=bridge1
  /interface bridge port
  add bridge=bridge1 horizon=1 interface=ether2
  add bridge=bridge1 horizon=1 interface=ether3
  add bridge=bridge1 horizon=1 interface=ether4
  ```

  这项技术有不同的名称：
  - 在 RFC 3069 中称为 VLAN Aggregation；
  - Cisco 和 Allied Telesis 称之为 Private VLAN；
  - Hewlett-Packard 称之为 Source-Port filtering 或 port-isolation；
  - Ericsson 称之为 MAC-Forced Forwarding（RFC Draft）。

### 代理 ARP 示例 {#proxy-arp-example}

请看示例图。  
![](/img/6656a080221d2bea.jpg)

**Host A**（172.16.1.2）位于子网 A，希望向子网 B 上的 **Host D**（172.16.2.3）发送数据包。**Host A** 的子网掩码为 /16，这意味着它认为自己直接连接到整个 172.16.0.0/16 网络（同一局域网）。它在子网 A 上广播，以获取 **Host D** 的 MAC 地址。

数据包分析软件提供的信息：

```text
 No.     Time   Source             Destination       Protocol  Info

 12   5.133205  00:1b:38:24:fc:13  ff:ff:ff:ff:ff:ff  ARP      Who has 173.16.2.3?  Tell 173.16.1.2

Packet details:

Ethernet II, Src: (00:1b:38:24:fc:13), Dst: (ff:ff:ff:ff:ff:ff)
    Destination: Broadcast (ff:ff:ff:ff:ff:ff)
    Source: (00:1b:38:24:fc:13)
    Type: ARP (0x0806)
Address Resolution Protocol (request)
    Hardware type: Ethernet (0x0001)
    Protocol type: IP (0x0800)
    Hardware size: 6
    Protocol size: 4
    Opcode: request (0x0001)
    [Is gratuitous: False]
    Sender MAC address: 00:1b:38:24:fc:13
    Sender IP address: 173.16.1.2
    Target MAC address: 00:00:00:00:00:00
    Target IP address: 173.16.2.3
```

通过此 ARP 请求，**Host A**（172.16.1.2）向 **Host D**（172.16.2.3）请求其 MAC 地址。二层广播是指数据帧发送至同一二层广播域中的所有主机，该广播域包括路由器的 **ether0** 接口，但无法到达 **Host D**，因为路由器默认不转发二层广播。

要解决此问题，需要在 ether0 上启用 `proxy-arp`：

```ros
/interface/ethernet set ether0 arp=proxy-arp
```

现在，路由器已知目标地址（172.16.2.3）位于另一个子网且可达，于是用它自己的 **MAC** 地址向 **Host A** 发送单播应答。实际上它是在说：“把这些数据包发给我，我会把它们送到该去的地方。”

```text
No.     Time   Source            Destination         Protocol   Info

13   5.133378  00:0c:42:52:2e:cf  00:1b:38:24:fc:13   ARP        172.16.2.3 is at 00:0c:42:52:2e:cf

Packet details:

Ethernet II, Src: 00:0c:42:52:2e:cf, Dst: 00:1b:38:24:fc:13
   Destination: 00:1b:38:24:fc:13
   Source: 00:0c:42:52:2e:cf
   Type: ARP (0x0806)
Address Resolution Protocol (reply)
   Hardware type: Ethernet (0x0001)
   Protocol type: IP (0x0800)
   Hardware size: 6
   Protocol size: 4
   Opcode: reply (0x0002)
   [Is gratuitous: False]
   Sender MAC address: 00:0c:42:52:2e:cf
   Sender IP address: 172.16.1.254
   Target MAC address: 00:1b:38:24:fc:13
   Target IP address: 172.16.1.2
```

当 Host A 收到 ARP 响应后，它会更新自己的 ARP 表，如下所示：

```text
C:\Users\And>arp -a
Interface: 173.16.2.1 --- 0x8
  Internet Address      Physical Address      Type
  173.16.1.254          00-0c-42-52-2e-cf    dynamic
  173.16.2.3            00-0c-42-52-2e-cf    dynamic
  173.16.2.2            00-0c-42-52-2e-cf    dynamic
```

MAC 表更新后，**Host A** 将所有发往 **Host D**（172.16.2.3）的数据包直接转发到路由器接口 ether0（00:0c:42:52:2e:cf），再由路由器把数据包转发给 **Host D**。子网 A 中各主机的 ARP 缓存中，子网 B 所有主机的条目都填入路由器的 MAC 地址。因此，所有发往子网 B 的数据包都会先发送到路由器。路由器再将这些数据包转发给子网 B 中的主机。

使用代理 ARP 时，主机上的多个 IP 地址会映射到同一个 MAC 地址。

### 免费 ARP {#gratuitous-arp}

在 RouterOS 中可以创建 Gratuitous ARP 请求。必须使用 [`/tool/traffic-generator/inject`](/docs/cli-reference/tool/traffic-generator/inject) 工具。以下示例说明如何生成 Gratuitous ARP 请求，以更新远程设备上的 ARP 表：

```ros
/tool/traffic-generator/inject interface=ether2 \
data="ffffffffffff4c5e0c14ef78080600010800060400014c5e0c14ef780a057a01ffffffffffff0a057a01000000000000000000000000000000000000"
```

必须将 MAC 地址（4c5e0c14ef78）和 IP 地址（0a057a01）改为你的路由器地址。IP 地址和 MAC 地址必须来自请求更新 ARP 表的设备。还需要指定通过哪个接口（ether2）发送 Gratuitous ARP 请求。请确保接收设备支持 Gratuitous ARP 请求。

## 传输层 {#transport-layer}

该层中的协议为应用程序提供端到端通信服务。这些协议应通过交换数据接收确认并重传丢失的数据包，确保数据包按序且无差错到达。

其中最著名且广泛使用的是 **Transmission Control Protocol (TCP)**，它用于面向连接的传输，并包含可靠数据传输机制。

无连接的 **User Datagram Protocol (UDP)** 是另一种用于简单数据传输的常见协议。

### TCP 协议工作原理 {#tcp-protocol-operation}

面向连接的协议在建立正确的连接之前不会发送任何数据。每当发送设备尝试与远程节点建立连接时，**TCP** 都会使用多步握手过程。由此会创建一个端到端虚拟（逻辑）电路，并在其中使用流量控制和确认机制来保证可靠交付。TCP 有多种消息类型，用于连接的建立和终止过程。

**三次握手**过程：

1. 需要初始化连接的 **HostA** 会向目标 **HostB** 发送 **SYN**（Synchronize）数据包，其中包含建议的初始序列号。
2. 当 **HostB** 收到 **SYN** 消息后，会回复一个数据包，其中 TCP 首部中的 **SYN** 和 **ACK** 标志位均已置位（SYN-ACK）。
3. 当 **HostA** 收到 SYN-ACK 后，会回复 **ACK**（Acknowledgment）数据包。**HostB** 收到 **ACK** 后，此时连接处于 **ESTABLISHED** 状态；

```mermaid
sequenceDiagram
    HostA->>HostB: Syn sent
    HostB->>HostA: Syn-Ack sent
    HostA->>HostB: Ack sent
Note right of HostB: Established
```

在了解了 **TCP** 连接是如何建立的之后，还需要理解数据传输是如何管理和维护的。

面向连接的协议服务通常会在成功交付后发送确认（ACK）。携带数据的数据包发送之后，发送方会等待接收方的确认。如果超时且发送方未收到 **ACK**，该数据包将被重传。

设想一下，当数据报的发送速度快于接收设备的处理能力时会发生什么。接收方会将其存储在称为缓冲区的内存中。但缓冲区空间并非无限，一旦超出其容量，接收方就会开始丢弃帧。所有被丢弃的帧都必须重新传输，这正是传输性能低下的原因。

为解决该问题，TCP 使用流量控制协议。窗口机制用于控制数据流。建立连接后，接收方在每个 TCP 帧中指定 window 字段。窗口大小表示接收方愿意在缓冲区中存储的已接收数据量。窗口大小（以字节为单位）与确认一同发送给发送方。因此，窗口大小决定了在未收到确认的情况下，一台主机可以向另一台主机传输的信息量。发送方仅发送窗口大小指定的字节数，然后等待携带更新后窗口大小的确认。

如果接收端应用处理数据的速度能跟得上数据从发送方到达的速度，那么接收方会在每次确认时发送正的窗口通告（增大窗口大小）。这一机制会一直有效，直到发送方变得比接收方更快，传入的数据最终填满接收方的缓冲区，使接收方通告带零窗口的确认。收到零窗口通告的发送方必须停止传输，直到收到正的窗口。下面来看图示的窗口过程：

1. **HostA** 以窗口大小 1000 开始发送，发送一个 1000 字节的数据帧。
2. 接收方 **HostB** 返回 **ACK**，将窗口大小增加至 2000。
3. **HostA** 接收 **ACK** 后发送两个数据帧，每个数据帧为 1000 字节。
4. 此后，接收方宣告初始窗口大小为 3000。随后，发送方发送三个数据帧并等待确认。
5. 前三个报文段填充接收方缓冲区的速度快于接收应用程序处理数据的速度，因此宣告的窗口大小降至零，表明必须等待后才能继续发送。
6. 窗口大小以及增减窗口大小的速度由多种 TCP 拥塞避免算法决定，如 Reno、Vegas 和 Tahoe。

```mermaid
sequenceDiagram
    HostA->>HostB: Window size of 1000
    HostB->>HostA: Ack1 window size=2
    HostA->>HostB: Window size of 2000
    HostA->>HostB:
    HostB->>HostA: Ack2 window size=3
rect rgb(185, 50, 50)
    HostA->>HostB: Window size of 3000
    HostA->>HostB:
    HostA->>HostB:
Note left of HostB: Buffer is full, stop sending...
    HostB->>HostA: Ack3 window size=0
end
Note left of HostB: Buffer have been freed, continue...
    HostB->>HostA: Ack window size=1
```

当数据传输完成、主机希望终止连接时，即启动终止过程。与通过 **三次握手** 建立 **TCP** 连接不同，连接终止采用 **四次挥手**。当双方都发送 **FIN**（finish，结束）并接收 **ACK**（Acknowledgment，确认），完成关闭流程后，连接即被终止。

**四次挥手**终止过程：

1. 需要终止连接的 **HostA** 发送带 **FIN** 标志的特殊报文，表明数据发送已完成。
2. 接收到 **FIN** 报文段的 **HostB** 不终止连接，而是进入“被动关闭”（CLOSE\_WAIT）状态，并向 **HostA** 返回 **FIN** 的 **ACK**。如果 **HostB** 没有要向 **HostA** 发送的数据，也会发送 **FIN** 报文。此时 **HostB** 进入 LAST\_ACK 状态。此时它不再接收来自 **HostA** 的数据，但可以继续发送数据。
3. **HostA** 接收到来自 **HostB** 的最后一个 **FIN** 后，进入（TIME\_WAIT）状态，并向 **HostB** 返回 **ACK**。
4. **HostB** 从 **HostA** 接收到 **ACK** 后，连接终止。

```mermaid
sequenceDiagram
    HostA->>HostB: Fin sent
Note right of HostB: CLOSE_WAIT
    HostB->>HostA: Ack sent
    HostB->>HostA: Fin sent
Note right of HostB: LAST_ACK
    HostA->>HostB: Ack sent
Note right of HostB: Terminated
```

## 另请参阅 {#see-more}

- [RFC 6890](https://tools.ietf.org/html/rfc6890) - 所有保留的 IPv4 和 IPv6 地址范围列表
- [RFC 3069](https://tools.ietf.org/html/rfc3069)
