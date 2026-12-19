---
sidebar_key: "high-availability-solutions/load-balancing/per-connection-classifier"
sidebar_position: 2
title: "每连接分类器"
description: "RouterOS 中的 Per connection classifier（PCC）：使用 Mangle 规则、路由表和故障转移在两条互联网链路上均衡连接，包含完整示例，以及该分类器如何划分连接。"
tags:
  - 'per-connection-classifier'
  - 'packet-matching'
  - 'hashing'
source: https://manual.mikrotik.com/docs/high-availability-solutions/load-balancing/per-connection-classifier
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T07:46:40.859Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "每连接分类器"
---

每连接分类器（PCC）是一种防火墙匹配器，它将连接划分为若干组，并使某条连接的所有数据包保持在同一组中。其最常见的用途是在两条或多条互联网链路之间共享一个网络的连接。

PCC 取数据包头的选定字段（来自 IP 头的地址、来自传输层头的端口），对其做 32 位哈希，将哈希值除以一个数（分母），再将余数与给定值比较。语法为：

```ros
per-connection-classifier=
PerConnectionClassifier ::= [!]ValuesToHash:Denominator/Remainder
  Remainder ::= 0..4294967295    (integer number)
  Denominator ::= 1..4294967295    (integer number)
  ValuesToHash ::= both-addresses|both-ports|dst-address-and-port|
  src-address|src-port|both-addresses-and-ports|dst-address|dst-port|src-address-and-port 
```

例如，`both-addresses:2/0` 和 `both-addresses:2/1` 是所有源地址与目的地址对的两半。

PCC 仅匹配数据包。它不会将流量发送到任何地方：连接标记只有在其他规则将其转换为路由标记，并且具有这些名称的路由表中存在路由时才会生效。本页示例包含所有这些部分。

:::warning
PCC 无法与 HotSpot 配合使用：HotSpot 使用 Web Proxy，而 Web Proxy 仅使用主路由表。
:::

## 平衡两条互联网链路 {#balance-two-internet-links}

在本示例中，路由器有两个运营商接口：`ether_ISP1`，地址为 10.10.4.100/24，网关为 10.10.4.1；`ether_ISP2`，地址为 10.10.5.100/24，网关为 10.10.5.1。LAN 接口 `ether_LAN` 的地址为 192.168.100.1/24。在采用默认配置的路由器上，请使用实际的接口名称：LAN 接口为 `bridge`，并且必须先将第二个运营商端口从网桥中移除（`/interface/bridge/port/remove [find interface=ether2]`）。

```mermaid
graph TB
    isp1["<b>ISP1 gateway</b><br />10.10.4.1"] ---|"ether_ISP1<br />10.10.4.100/24"| r["<b>Router</b>"]
    isp2["<b>ISP2 gateway</b><br />10.10.5.1"] ---|"ether_ISP2<br />10.10.5.100/24"| r
    r ---|"ether_LAN<br />192.168.100.1/24"| lan["LAN<br />192.168.100.0/24"]
```

```ros
/ip/address
add address=10.10.4.100/24 interface=ether_ISP1
add address=10.10.5.100/24 interface=ether_ISP2
add address=192.168.100.1/24 interface=ether_LAN
```

### 路由表 {#routing-tables}

为每个运营商添加路由表：

```ros
/routing/table
add name=ISP1_table fib
add name=ISP2_table fib
```

### 在主表中保留直连网络 {#keep-connected-networks-in-the-main-table}

后续的分类规则会检查来自 LAN 的所有连接。发往与路由器直连网络的数据流量不得添加路由标记，否则路由器会将其发送到运营商网关，导致这些网络中的主机无法访问。将直连网络放入地址列表，并在其他 Mangle 规则之前接受它们。`accept` 会结束对数据包的 Mangle 处理：

```ros
/ip/firewall/address-list
add address=10.10.4.0/24 list=ConnectedNetworks
add address=10.10.5.0/24 list=ConnectedNetworks
add address=192.168.100.0/24 list=ConnectedNetworks
/ip/firewall/mangle
add chain=prerouting action=accept \
    dst-address-list=ConnectedNetworks
add chain=output action=accept dst-address-list=ConnectedNetworks
```

`output` 链中的规则对路由器自身的连接执行相同操作。如果没有该规则，在添加针对路由器自身连接的规则后，路由器将无法访问其自身 LAN 中的设备。

### 对 LAN 的连接进行分类 {#classify-the-connections-of-the-lan}

下面的 Mangle 规则用于识别 LAN 的新连接，并将其分配给两个运营商：

```ros
/ip/firewall/mangle
add chain=prerouting action=mark-connection \
    connection-mark=no-mark connection-state=new \
    dst-address-type=!local in-interface=ether_LAN \
    per-connection-classifier=both-addresses:2/0 \
    new-connection-mark=ISP1
add chain=prerouting action=mark-connection \
    connection-mark=no-mark connection-state=new \
    dst-address-type=!local in-interface=ether_LAN \
    per-connection-classifier=both-addresses:2/1 \
    new-connection-mark=ISP2
```

- `connection-mark=no-mark` 只选择尚不属于任何组的连接，`connection-state=new` 则仅在连接开始时进行匹配。因此分类只在连接的首批数据包上执行一次，此后不再对后续数据包执行；该标记适用于连接的所有数据包。
- `per-connection-classifier` 根据源地址和目的地址将连接划分到两个组之一。
- `dst-address-type=!local` 排除发往路由器自身的数据包。
- 这些规则位于 `prerouting` 链中，因为路由标记必须在路由决策之前设置。若在 `forward` 链中首次标记连接，其首个数据包会经由 main 表发出：单数据包连接（如 DNS 请求）将始终使用 main 表，而 TCP 连接的后续数据包会经由与首个数据包不同的运营商发出。

### 将连接标记转换为路由标记 {#change-the-connection-marks-into-routing-marks}

```ros
/ip/firewall/mangle
add chain=prerouting action=mark-routing connection-mark=ISP1 \
    in-interface=ether_LAN new-routing-mark=ISP1_table
add chain=prerouting action=mark-routing connection-mark=ISP2 \
    in-interface=ether_LAN new-routing-mark=ISP2_table
```

`mark-routing` 仅在 `prerouting` 和 `output` 链中生效。`prerouting` 规则设置了 `in-interface=ether_LAN`,因此来自提供商的流量会遵循正常的路由决策：否则，只有主路由表能够到达的流量会在提供商路由表内完成路由查找后直接离开。路由器自身的连接在 `output` 链中转换其标记（见下文小节）；如果没有这些连接转换，上述两条规则就已满足示例需要。

### 路由 {#routes}

为每个提供商路由表添加一条默认路由，并为 main 路由表添加两条距离不同的默认路由：

```ros
/ip/route
add gateway=10.10.4.1 routing-table=ISP1_table check-gateway=ping
add gateway=10.10.5.1 routing-table=ISP2_table check-gateway=ping
add gateway=10.10.4.1 distance=1 check-gateway=ping
add gateway=10.10.5.1 distance=2 check-gateway=ping
```

main 路由表中的路由提供故障转移。当某个提供商的网关无响应时，`check-gateway` 会使其对应路由表中的路由变为非活动状态。带有该路由标记的流量随后使用[主路由表](/docs/user-guides/routing-and-networking-protocols/routing-decision)，其中经由另一提供商的处于活动状态的路由会被采用。

主表中的路由也需要 `check-gateway=ping`。否则，经由故障网关的路由会在主表中保持活动，该组的连接将会丢失。网关发生故障或恢复时已建立的连接可能会中断，必须重新建立。

### NAT

在默认配置下，将两个提供商接口都添加到 `WAN` 接口列表中：其 masquerade 规则和防火墙随后就能覆盖这两个接口，无需下面两条规则。

默认 fasttrack 规则需要做一处修改。被 fasttrack 处理的连接，其数据包会经过快速路径，而快速路径会在路由标记生效之前查找路由：已标记连接会经由主路由表发出，其数据包将按主表的决定转发，而不是走其所属组的提供商。添加 `connection-mark=no-mark`，使该规则继续对未标记连接执行 fasttrack，并不再覆盖已标记连接：

```ros
/ip/firewall/filter
set [find comment="defconf: fasttrack"] connection-mark=no-mark
```

这样，已标记连接会跳过 fasttrack，并保留 `prerouting` 中的 `mark-routing` 规则；未标记连接则保留 fasttrack 及其在主表中的位置。

如果没有默认配置，为每个接口添加一条 masquerade 规则。此时已完成路由决策。NAT 规则仅设置数据包的源地址：从 `ether_ISP1` 离开的数据包设置为 10.10.4.100，从 `ether_ISP2` 离开的数据包设置为 10.10.5.100。

```ros
/ip/firewall/nat
add chain=srcnat action=masquerade out-interface=ether_ISP1
add chain=srcnat action=masquerade out-interface=ether_ISP2
```

### 检查 {#check}

- `/ip/firewall/mangle/print stats` 显示规则的数据包计数器。当来自多个设备的流量发往多个目标时，LAN 的两条 `mark-connection` 规则都会统计数据包。
- `/ip/route/print` 显示三个表中的路由。故障网关的路由带有 `I` 标志。
- `/ip/firewall/connection/print` 在 `connection-mark` 中显示每个连接的标记。

使用 `both-addresses` 时，同一设备与同一服务器之间的所有连接都使用同一提供商。不同服务器可以使用不同提供商，因此对单个服务器进行测试时始终显示同一条链路。

基于端口进行哈希的分类器仅从 TCP、UDP、UDPLITE、SCTP 和 DCCP 数据包中读取端口。ICMP、GRE 或 ESP 等其他协议不会向哈希添加任何端口字节。此时，仅端口字段没有任何输入，因此所有这些数据包都会匹配同一个余数并使用同一条链路；而地址加端口字段则只对地址进行哈希。请使用 TCP 或 UDP 流量测试负载均衡，不要使用 ping。

哈希种子在分类器加载时随机选择。在一次运行期间，相同的输入始终得到相同的结果；但重启之后，同一连接可能落入不同的组。

## 路由器的连接 {#connections-of-the-router}

上面的示例在 LAN 与互联网之间转移连接。路由器自身也有连接：对从互联网发往路由器的连接（例如发往 VPN 服务器）的应答，以及路由器主动发起的连接。本节为可选内容：如果路由器仅服务于 LAN 用户且不运行任何服务，可以省略这些规则。

```ros
/ip/firewall/mangle
add chain=input action=mark-connection connection-state=new \
    in-interface=ether_ISP1 new-connection-mark=ISP1
add chain=input action=mark-connection connection-state=new \
    in-interface=ether_ISP2 new-connection-mark=ISP2
add chain=output action=mark-connection \
    connection-mark=no-mark connection-state=new \
    per-connection-classifier=both-addresses:2/0 \
    new-connection-mark=ISP1
add chain=output action=mark-connection \
    connection-mark=no-mark connection-state=new \
    per-connection-classifier=both-addresses:2/1 \
    new-connection-mark=ISP2
add chain=output action=mark-routing connection-mark=ISP1 \
    new-routing-mark=ISP1_table
add chain=output action=mark-routing connection-mark=ISP2 \
    new-routing-mark=ISP2_table
```

- `input` 规则不使用分类器：标记会记住连接进入时所经过的接口，因此其应答会从同一接口、以同一公网地址发出。
- `output` 规则通过分类器将路由器发起的连接分为两组，而 `mark-routing` 在 `output` 链中转换它们的标记，因为路由器自身的数据包不经过 `prerouting`。

端口转发的连接从外部进入，经过一个运营商接口。`chain=forward` 规则配合 `in-interface=ether_ISP1` 会从首个数据包开始标记整个连接。该标记比 `prerouting` 规则设置标记晚一个链，但在这里不会改变结果：入站数据包的路由决策本来就在 forward 链之前完成，而从第一个应答开始，`prerouting` 中的 `mark-routing` 规则就能看到连接的标记。NAT 一节中相同的 fasttrack 更改也适用于这些连接：若不进行该更改，其 fasttrack 数据包会跳过 `prerouting`，并从主表发出。

## 超过两条链路的故障转移 {#failover-with-more-than-two-links}

将上述示例扩展为在 `ether_ISP3` 上增加第三个运营商（网关 10.10.6.1）、路由表 `ISP3_table` 以及第三条 masquerade 规则（或将所有运营商接口移入 `WAN` 列表）。

每个提供商表中有一条默认路由时，故障链路的份额会回落到主表，并按 distance 经由某一个提供商发出。若要将故障份额分摊到所有剩余链路，则每个表将剩余网关保留为一个等距集合：

```ros
/ip/route
add gateway=10.10.4.1 routing-table=ISP1_table check-gateway=ping
add gateway=10.10.5.1 routing-table=ISP1_table distance=2 check-gateway=ping
add gateway=10.10.6.1 routing-table=ISP1_table distance=2 check-gateway=ping

add gateway=10.10.5.1 routing-table=ISP2_table check-gateway=ping
add gateway=10.10.4.1 routing-table=ISP2_table distance=2 check-gateway=ping
add gateway=10.10.6.1 routing-table=ISP2_table distance=2 check-gateway=ping

add gateway=10.10.6.1 routing-table=ISP3_table check-gateway=ping
add gateway=10.10.4.1 routing-table=ISP3_table distance=2 check-gateway=ping
add gateway=10.10.5.1 routing-table=ISP3_table distance=2 check-gateway=ping
```

每个表首先经由自己的提供商承载流量。当某个表的网关停止响应时，两条 `distance=2` 路由会合并为一条 ECMP 路由（在 `/ip/route/print` 中标记为 `+`），故障链路的份额则平均经由剩余两条链路发出。在三链路配置中，每条链路承载三分之一的连接，每条剩余链路最终承担全部流量的一半。

剩余链路之间的分配遵循 ECMP 哈希策略。默认情况下，Layer3 策略根据地址对每条连接进行哈希，并将其保持在一条链路上。启用 [L3 hardware offloading](/docs/bridging-and-switching/l3-hardware-offloading) 后，交换机使用自己的哈希掩码，配置的哈希策略会被忽略；详情请参阅 [Multipath (ECMP) routes](/docs/user-guides/routing-and-networking-protocols/routing-decision#multipath-ecmp-routes)。链路故障或恢复时已建立的连接遵循两条链路的规则：连接会中断，必须重新建立。

若故障份额应按已知顺序迁移而不是平均分摊，请为表中每条回退路由设置不同的 `distance`。这样每个表都会将流量发往 distance 最小的活动路由，且每个表保留各自的优先级顺序。

## PCC 的工作原理 {#how-pcc-works}

本文旨在以通俗的方式解释 PCC 的工作原理。官方手册 wiki 页面中的定义如下：“PCC 从 IP 报头中提取选定字段，并借助哈希算法将选定字段转换为一个 32 位值。随后用该值除以指定的 Denominator，再将余数与指定的 Remainder 比较；如果相等，则捕获该数据包。在此操作中，可以从报头中选择 src-address、dst-address、src-port、dst-port 使用。”全部可用字段为：“both-addresses|both-ports|dst-address-and-port|src-address|src-port|both-addresses-and-ports|dst-address|dst-port|src-address-and-port”。如果您已理解该定义，那么本文对您而言不会有任何新内容。

首先，以下是理解该定义所需的术语。

IP 数据包有一个头部，其中包含多个字段。其中两个字段分别是数据包的源 IP 地址和目的 IP 地址。TCP 和 UDP 数据包也有头部，其中包含源端口和目的端口。

除数和余数是取模运算的组成部分。取模运算返回两数相除后剩余的整数，并且只取结果的整数部分。它用 % 符号表示。以下是一些示例：3 % 3 = 0，因为 3 能被 3 整除。4 % 3 = 1，因为比 4 小且能被 3 整除的最近一个数是 3，且 4 - 3 = 1。5 % 3 的结果为 2，因为比 5 小且能被 3 整除的最近一个数是 3，且 5 - 3 = 2。6 % 3 = 0，因为 6 能被 3 整除。

哈希是一种接收输入并产生输出的函数。哈希具有许多有趣的特性，但对本文而言，唯一重要的是哈希函数具有确定性。这意味着，当你向哈希函数输入内容为“hello”的输入并得到输出“1”时，可以确信：如果再次输入“hello”，它仍会产生输出“1”。向哈希函数输入相同内容时，它总会产生相同的输出。PCC 具体使用哪种哈希算法并不重要，因此为便于讨论，假设向它输入 IP 地址和端口时，它只是将 IP 地址的各个八位组按十进制数相加，再加上端口，然后取最后一位数字作为输出。示例如下：

向哈希函数输入源 IP 地址 1.1.1.1、源 TCP 端口 10000、目的 IP 地址 2.2.2.2 和目的 TCP 端口 80。输出为 1+1+1+1+10000+2+2+2+2+80 = 10092。该结果的最后一位是 2，因此哈希输出为 2。每次向它输入这组 IP 地址和端口时，它都会产生 2。

需要说明的是，尽管 PCC 最常用于在多条线路之间分摊负载，但 PCC 本身与路由、路由标记或负载分摊完全无关。PCC 只是一种匹配数据包的方式，并不直接涉及随后对这些已匹配数据包进行标记的操作，即使这才是其主要用途。

按 PCC 对连接进行分类的 Mangle 规则如下所示：

```ros
/ip/firewall/mangle/add chain=prerouting action=mark-connection \
 new-connection-mark=1st_conn per-connection-classifier=src-address-and-port:3/0
/ip/firewall/mangle/add chain=prerouting action=mark-connection \
  new-connection-mark=2nd_conn per-connection-classifier=src-address-and-port:3/1
/ip/firewall/mangle/add chain=prerouting action=mark-connection \
  new-connection-mark=3rd_conn per-connection-classifier=src-address-and-port:3/2
```

这三条规则仅对连接进行分类。在可正常工作的负载均衡配置中，周边环节同样重要：分类前接受哪些数据包、连接标记在何处转换为路由标记，以及特殊路由表中包含哪些路由。Configuration Example 将这些环节整合在一起。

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
