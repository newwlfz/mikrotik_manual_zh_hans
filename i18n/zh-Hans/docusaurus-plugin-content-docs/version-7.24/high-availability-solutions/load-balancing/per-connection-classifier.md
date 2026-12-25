---
title: "每连接分类器"
description: "MikroTik RouterOS 中的每连接分类器（PCC）利用源/目的地址和端口等 IP 报头字段将流量划分为多个流，从而把连接分发到不同链路，并通过哈希实现负载均衡。"
tags:
  - 'per-connection-classifier'
  - 'packet-matching'
  - 'hashing'
source: https://manual.mikrotik.com/docs/7.24/high-availability-solutions/load-balancing/per-connection-classifier
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "每连接分类器"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

PCC 匹配器可用于将流量划分为均等的流，并能够将带有特定选项集的数据包保留在同一个特定流中（可以从 src-address、src-port、dst-address、dst-port 指定这组选项）

### Theory

PCC 从 IP 报头中提取选定字段，并借助哈希算法将选定字段转换为 32 位值。然后将该值除以指定的 *Denominator*，并将余数与指定的 *Remainder* 比较；若相等，则捕获该数据包。在此操作中，可以选择报头中的 src-address、dst-address、src-port、dst-port。

:::danger
对于 Hotspot（强制门户），PCC 不是有效的方法，因为 Hotspot 目前使用 web-proxy，并且仅使用默认路由表。
:::

```ros
per-connection-classifier=
PerConnectionClassifier ::= [!]ValuesToHash:Denominator/Remainder
  Remainder ::= 0..4294967295    (integer number)
  Denominator ::= 1..4294967295    (integer number)
  ValuesToHash ::= both-addresses|both-ports|dst-address-and-port|
  src-address|src-port|both-addresses-and-ports|dst-address|dst-port|src-address-and-port 
```

### 示例 {#example}

此配置将根据源地址和端口将所有连接划分为 3 个组

```ros
/ip/firewall/mangle/add chain=prerouting action=mark-connection \
 new-connection-mark=1st_conn per-connection-classifier=src-address-and-port:3/0
/ip/firewall/mangle/add chain=prerouting action=mark-connection \
  new-connection-mark=2nd_conn per-connection-classifier=src-address-and-port:3/1
/ip/firewall/mangle/add chain=prerouting action=mark-connection \
  new-connection-mark=3rd_conn per-connection-classifier=src-address-and-port:3/2
```

### PCC 的工作原理 {#how-pcc-works}

本文旨在以通俗的方式解释 PCC 的工作原理。官方手册 wiki 页面中的定义如下：“PCC 从 IP 报头中提取选定字段，并借助哈希算法将选定字段转换为一个 32 位值。随后用该值除以指定的 Denominator，再将余数与指定的 Remainder 比较；如果相等，则捕获该数据包。在此操作中，可以从报头中选择 src-address、dst-address、src-port、dst-port 使用。”全部可用字段为：“both-addresses|both-ports|dst-address-and-port|src-address|src-port|both-addresses-and-ports|dst-address|dst-port|src-address-and-port”。如果您已理解该定义，那么本文对您而言不会有任何新内容。

首先，以下是理解该定义所需的术语。

IP 数据包有一个头部，其中包含多个字段。其中两个字段分别是数据包的源 IP 地址和目的 IP 地址。TCP 和 UDP 数据包也有头部，其中包含源端口和目的端口。

除数和余数是取模运算的组成部分。取模运算返回两数相除后剩余的整数，并且只取结果的整数部分。它用 % 符号表示。以下是一些示例：3 % 3 = 0，因为 3 能被 3 整除。4 % 3 = 1，因为比 4 小且能被 3 整除的最近一个数是 3，且 4 - 3 = 1。5 % 3 的结果为 2，因为比 5 小且能被 3 整除的最近一个数是 3，且 5 - 3 = 2。6 % 3 = 0，因为 6 能被 3 整除。

哈希是一种接收输入并产生输出的函数。哈希具有许多有趣的特性，但对本文而言，唯一重要的是哈希函数具有确定性。这意味着，当你向哈希函数输入内容为“hello”的输入并得到输出“1”时，可以确信：如果再次输入“hello”，它仍会产生输出“1”。向哈希函数输入相同内容时，它总会产生相同的输出。PCC 具体使用哪种哈希算法并不重要，因此为便于讨论，假设向它输入 IP 地址和端口时，它只是将 IP 地址的各个八位组按十进制数相加，再加上端口，然后取最后一位数字作为输出。示例如下：

向哈希函数输入源 IP 地址 1.1.1.1、源 TCP 端口 10000、目的 IP 地址 2.2.2.2 和目的 TCP 端口 80。输出为 1+1+1+1+10000+2+2+2+2+80 = 10092。该结果的最后一位是 2，因此哈希输出为 2。每次向它输入这组 IP 地址和端口时，它都会产生 2。

需要说明的是，尽管 PCC 最常用于在多条线路之间分摊负载，但 PCC 本身与路由、路由标记或负载分摊完全无关。PCC 只是一种匹配数据包的方式，并不直接涉及随后对这些已匹配数据包进行标记的操作，即使这才是其主要用途。

以下是 PCC 常用的三行配置及其说明：

```ros
/ip/firewall/mangle/add chain=prerouting action=mark-connection \
 new-connection-mark=1st_conn per-connection-classifier=src-address-and-port:3/0
/ip/firewall/mangle/add chain=prerouting action=mark-connection \
  new-connection-mark=2nd_conn per-connection-classifier=src-address-and-port:3/1
/ip/firewall/mangle/add chain=prerouting action=mark-connection \
  new-connection-mark=3rd_conn per-connection-classifier=src-address-and-port:3/2
```

以下说明各字段选项在数据包匹配中的含义；这些字段会送入哈希算法（并且，为了在多条链路之间分摊负载，将决定数据包被放到哪条链路上）。请记住，哈希函数在输入相同时始终产生相同的输出：

- src-address：客户端的源地址始终相同，因此来自特定客户端的全部流量始终匹配同一个 PCC 匹配器，并始终被分配到同一条链路。
- dst-address：特定服务器的目标地址始终相同，因此发往该服务器（例如 Mikrotik Wiki）的全部流量始终匹配同一个 PCC 匹配器，并始终被分配到同一条链路。
- both-addresses：同一客户端与服务器之间的源 IP 和目标 IP 对始终相同，因此特定客户端与特定服务器（例如你的笔记本电脑和 Mikrotik Wiki）之间的全部流量始终匹配同一个 PCC 匹配器，并始终被分配到同一条链路。
- src-port：客户端的源端口通常在建立连接时随机选择，因此在大量连接中，不同的源端口会送入哈希函数，不同的 PCC 匹配器会匹配，流量将分布到不同链路。然而，某些客户端协议始终选择相同的源端口，而位于路由器后方的服务器很可能始终使用相同的服务端口向客户端回送流量。路由器后方的 Web 服务器会通过其 HTTP (80) 和 HTTPS (443) 端口发送大部分流量，这些流量始终匹配同一个 PCC 匹配器，并被分配到同一条链路。
- dst-port：客户端的目标端口通常是定义明确的服务端口，你的客户端与互联网上的服务器之间的所有 HTTP (80) 流量始终匹配同一个 PCC 匹配器，并被分配到同一条链路。然而，同一批客户端进行 HTTPS (443) 流量时可能匹配不同的 PCC 匹配器，并经过不同链路。
- both-ports：由于客户端端口（通常）是随机选择的，两个端口的组合（通常）也是随机的，因此会将负载分摊到多条链路。
- src-address-and-port：注意事项同 src-port。
- dst-address-and-port：注意事项同 dst-port。
- both-addresses-and-ports：这是将流量分摊到多条链路时随机性最强的方式，因为其变量最多。

需要注意的是，尽管本文讨论的哈希函数经过了大幅简化，并非现实中使用的哈希函数，但它很好地展示了哈希函数的另一个特性：两个完全不同的输入可以产生相同的输出。在示例中，3 % 3 = 0，6 % 3 = 0；输入 3 和输入 6 都会得到 0。PCC 实际使用的函数也是如此：虽然无法得知它具体是什么，但从定义可知，它会输出一个 32 位值。IP 地址是 32 位，端口是 16 位，因此假设使用 both-addresses-and-ports，输入就是 32+32+16+16 = 96 位，而返回的只有 32 位，所以它必然会对不同输入产生相同输出。这意味着两个完全无关的连接可能匹配同一个 PCC 匹配器，并被放到同一条线路上。通过 PCC 分布的连接越多，哈希函数就越有机会产生不同输出，PCC 的效果也越好。

### 配置示例 {#configuration-example}

假设配置如下：

![](/img/a70a4d47aaab6e28.webp)

### IP 地址 {#ip-addresses}

```ros
/ip/address
add address=10.10.4.100/24 interface=ether_ISP1 network=10.10.4.0
add address=10.10.5.100/24 interface=ether_ISP2 network=10.10.5.0
add address=192.168.100.1/24 interface=ether_LAN network=192.168.100.0
```

路由器有两个上游（ISP）接口，地址分别为 10.10.4.100/24 和 10.10.5.100/24。LAN 接口的 IP 地址为 192.168.100.1/24。

此处添加两个新的路由表，稍后会用到：

```ros
/routing/table
add disabled=no fib name=ISP1_table
add disabled=no fib name=ISP2_table
```

### 策略路由 {#policy-routing}

```ros
/ip/firewall/mangle
add action=accept chain=prerouting dst-address=10.10.4.0/24 in-interface=ether_LAN
add action=accept chain=prerouting dst-address=10.10.5.0/24 in-interface=ether_LAN
```

使用策略路由，可将所有流量强制导向指定网关，即使流量要到达的是直连网络中的主机（而非该网关）。这样会产生路由环路，导致无法与这些主机通信。为避免此情况，需要允许发往直连网络的流量使用默认路由表。

```ros
add action=mark-connection chain=input connection-state=new in-interface=ether_ISP1 new-connection-mark=ISP1
add action=mark-connection chain=input connection-state=new in-interface=ether_ISP2 new-connection-mark=ISP2

add action=mark-connection chain=output connection-mark=no-mark connection-state=new new-connection-mark=ISP1 per-connection-classifier=both-addresses:2/0
add action=mark-connection chain=output connection-mark=no-mark connection-state=new new-connection-mark=ISP2 per-connection-classifier=both-addresses:2/1
```

首先，必须处理从外部发起的连接：响应必须经由请求进入时的同一接口（同一公网 IP）发出。将标记所有新的入站连接，以记住其进入的接口。

```ros
add action=mark-connection chain=prerouting connection-mark=no-mark connection-state=new dst-address-type=!local in-interface=ether_LAN new-connection-mark=ISP1 per-connection-classifier=both-addresses:2/0
add action=mark-connection chain=prerouting connection-mark=no-mark connection-state=new dst-address-type=!local in-interface=ether_LAN new-connection-mark=ISP2 per-connection-classifier=both-addresses:2/1
```

mark-routing 动作只能用于 mangle 链的 output 和 prerouting，但 mangle 链的 prerouting 会捕获所有发往路由器自身的流量。为避免此情况，将使用 dst-address-type=!local。借助新的 PCC，将根据源地址和目标地址把流量分为两组。

```ros
add action=mark-routing chain=output connection-mark=ISP1 new-routing-mark=ISP1_table
add action=mark-routing chain=prerouting connection-mark=ISP1 in-interface=ether_LAN new-routing-mark=ISP1_table

add action=mark-routing chain=output connection-mark=ISP2 new-routing-mark=ISP2_table
add action=mark-routing chain=prerouting connection-mark=ISP2 in-interface=ether_LAN new-routing-mark=ISP2_table
```

接着，需要为来自这些连接的所有数据包打上相应的标记。由于只有发往 Internet 的流量才需要策略路由，因此不要忘记指定 in-interface 选项。

```ros
/ip/route
add check-gateway=ping disabled=no dst-address=0.0.0.0/0 gateway=10.10.4.1 routing-table=ISP1_table suppress-hw-offload=no
add check-gateway=ping disabled=no dst-address=0.0.0.0/0 gateway=10.10.5.1 routing-table=ISP2_table suppress-hw-offload=no
```

为每个 routing-mark 创建路由

```ros
add distance=1 dst-address=0.0.0.0/0 gateway=10.10.4.1
add distance=2 dst-address=0.0.0.0/0 gateway=10.10.5.1
```

启用故障切换需要具备这样的路由：当其他路由因网关故障而失效时，它们会立即接管。（并且只有在 check-gateway 选项启用时才会发生这种情况。）

### NAT

```ros
/ip/firewall/nat
add action=masquerade chain=srcnat out-interface=ether_ISP1
add action=masquerade chain=srcnat out-interface=ether_ISP2
```

由于路由决策已经完成，只需使用规则为所有出站数据包修正 src-addresses。如果该数据包经由 ether\_ISP1 发出，则会被 NAT 为 10.10.4.100；如果经由 ether\_ISP2 发出，则会被 NAT 为 10.10.5.100。
