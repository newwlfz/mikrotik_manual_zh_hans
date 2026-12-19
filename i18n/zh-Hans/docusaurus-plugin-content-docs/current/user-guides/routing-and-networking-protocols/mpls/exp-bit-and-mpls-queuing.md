---
sidebar_key: "user-guides/routing-and-networking-protocols/mpls/exp-bit-and-mpls-queuing"
sidebar_position: 1
title: "EXP 位与 MPLS 队列"
description: "MPLS 标签的 EXP 位以及 RouterOS 如何处理这些位：标签压入、交换、倒数第二跳弹出和本地交付时的优先级与入口优先级，以及按 EXP 标记数据包并重写 EXP 以便使用 queue tree 进行排队的 MPLS mangle 规则。"
tags:
  - 'mpls'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/mpls/exp-bit-and-mpls-queuing
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T11:12:45.709Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "EXP 位与 MPLS 队列"
---

MPLS 标签会为数据包增加 32 位（4 字节）。这 32 位包括：

- 标签值（20 位）。
- EXP 字段，即“experimental”（实验）字段（3 位）。[RFC 5462](https://www.rfc-editor.org/rfc/rfc5462) 将其更名为 Traffic Class。
- 栈底标志（1 位）。
- 生存时间（TTL，8 位）。

[RFC 3032](https://www.rfc-editor.org/rfc/rfc3032) 保留 EXP 位用于实验用途。[RFC 3270](https://www.rfc-editor.org/rfc/rfc3270) 定义了如何用其承载区分服务（QoS）信息，类似 VLAN 标签中的 802.1Q 优先级。该字段为 3 位，因此可承载 0 到 7 的取值：共八个流量类别。

## RouterOS 中的 EXP 字段处理 {#exp-field-treatment-in-routeros}

RouterOS 会为它处理的每个数据包保留两个标记：“priority”和“ingress priority”。它们不是数据包报头中的字段。RouterOS 收到 MPLS 数据包时，会将 ingress priority 设置为顶层标签的 EXP 值。RouterOS 添加标签时，会将 EXP 位设置为数据包的 priority（而不是 ingress priority）。RouterOS 交换 MPLS 数据包时，会将 ingress priority 复制到 priority。这样，标签交换会沿整个标签交换路径传递 priority。

有关 priority 和 ingress priority 的更多信息，请参阅 [WMM 和 VLAN 优先级](/docs/bridging-and-switching/user-guides/wmm-and-vlan-priority) 页面。

EXP 字段取决于路由器对数据包执行的操作：

- RouterOS 交换数据包（移除收到的标签并添加新标签）时，新标签的 EXP 值与收到的标签相同：
  - RouterOS 将 ingress priority 设置为所收到标签的 EXP 位。
  - 交换操作会将 ingress priority 复制到 priority。
  - RouterOS 添加新标签，其 EXP 位设置为 priority。
- RouterOS 通过倒数第二跳弹出交换数据包（移除收到的标签且不添加新标签）时，EXP 值保留在数据包的 priority 中。其他 MAC 协议（例如 WMM 或 802.1Q VLAN）可以使用该值。例如，当下一跳位于 VLAN 接口之后时：
  - RouterOS 将 ingress priority 设置为所收到标签的 EXP 位。
  - 交换操作会将 ingress priority 复制到 priority。
  - RouterOS 通过 VLAN 接口将不带标签的数据包发送到下一跳。
  - VLAN 接口将 VLAN 报头中的 802.1Q priority 设置为数据包的 priority。
- RouterOS 将数据包发送到标签交换路径（添加第一个标签）时，会将 EXP 位设置为 priority。可通过防火墙规则设置 priority，例如根据 IP 报头的 DSCP 字段设置。
- RouterOS 收到需要本地处理的数据包时，会将 ingress priority 设置为所收到数据包的 EXP 字段。随后，防火墙规则可以使用 ingress priority 设置 DSCP 字段，或根据 ingress priority 设置 priority。

倒数第二跳弹出会在最后一跳丢失标签交换路径的 QoS 信息。为将该信息保留到出口路由器，最后一跳应使用显式空标签而不是隐式空标签（在出口路由器上设置 `use-explicit-null=yes`，参见 [LDP](/docs/user-guides/routing-and-networking-protocols/mpls/ldp)）。MPLS TE 隧道默认在最后一跳使用显式空标签。

## MPLS mangle 和队列 {#mpls-mangle-and-queuing}

IP 防火墙仅作用于 IP 流量：它无法为队列标记 MPLS 数据包。可在入口边缘路由器添加标签前，或在出口边缘路由器移除标签后，对 IP 流量进行队列处理。

[`/mpls/mangle`](/docs/cli-reference/mpls/mangle) 作用于 MPLS 数据包。它匹配数据包的 EXP 位，可添加数据包标记、更改 EXP 位，或同时执行这两项操作：

- 在 `forward` 链中，在标签交换（P）路由器上，针对路由器交换的数据包。
- 在 `output` 链中，在边缘（PE）路由器上，针对路由器添加标签后发送的数据包。

### 在 P 路由器上标记并重写 EXP {#mark-and-rewrite-exp-on-a-p-router}

在此示例中，R2 是 [LDP 示例](/docs/user-guides/routing-and-networking-protocols/mpls/ldp)网络中的 P 路由器。它标记 EXP 为 0 的已交换数据包，通过其连接 R3 的链路（`ether3`）上的队列树限制这些数据包，并将其 EXP 改为 3：

```ros
/mpls/mangle
add chain=forward exp=0 set-exp=3 set-mark=exp0
/queue/tree
add name=mpls-exp0 parent=ether3 packet-mark=exp0 max-limit=800k
```

MPLS 数据包无法通过使用全局队列的队列（简单队列，或 `parent=global` 的队列树）进行排队：`packet-marks=exp0` 的简单队列不会计入这些数据包。请使用以接口为父级的队列树。

从 R1 到 R4 的 Traceroute 显示了这一变化：第 1 跳是 R3，它收到 EXP 为 3 的数据包。第 0 跳是 R2，它应用该规则。R1 以 EXP 0 发送数据包，因此第 0 跳显示的 EXP 值并不是 R2 收到的值。标签值可能与 [LDP](/docs/user-guides/routing-and-networking-protocols/mpls/ldp) 页面上的输出不同，因为每台路由器各自分配标签。

```text
[admin@MikroTik] > /tool/traceroute 10.255.255.4 src-address=10.255.255.1 count=3
Columns: ADDRESS, LOSS, SENT, LAST, AVG, BEST, WORST, STD-DEV, STATUS
#  ADDRESS       LOSS  SENT  LAST   AVG  BEST  WORST  STD-DEV  STATUS
0  10.0.12.2     0%       3  1.2ms  2.4  1.2   4.2    1.3      <MPLS:L=18,E=3>
1  10.0.23.2     0%       3  1.2ms  1.4  1.2   1.7    0.2      <MPLS:L=18,E=3>
2  10.255.255.4  0%       3  1ms    1.1  1     1.1    0
```

该规则匹配 R2 双向交换的数据包：发往 R4 的 Ping 请求和发往 R1 的回复。`PACKETS` 列对两者都计数，而队列树仅统计其排队发往 R3 的数据包：

```text
[admin@MikroTik] > /mpls/mangle/print
Columns: CHAIN, EXP, SET-EXP, SET-MARK, PACKETS
# CHAIN    EXP  SET-EXP  SET-MARK  PACKETS
0 forward    0        3  exp0           58
```

```text
[admin@MikroTik] > /queue/tree/print stats
0  name="mpls-exp0" parent=ether3 packet-mark=exp0 rate=3216 packet-rate=6
   queued-bytes=0 queued-packets=0 bytes=1756 packets=26 dropped=0
```

### 规则如何组合 {#how-the-rules-combine}

MPLS mangle 规则不会像 IP 防火墙 mangle 规则那样依次执行。MPLS mangle 会根据数据包到达时携带的 EXP 值，一并应用针对该 EXP 值的所有操作。例如：

```ros
/mpls/mangle
add chain=forward exp=0 set-mark=m0
add chain=forward exp=0 set-exp=3
add chain=forward exp=3 set-mark=m3
```

到达时 EXP 为 0 的数据包会获得标记 `m0`，并将 EXP 设为 3。尽管第二条规则已将其 EXP 更改为 3，第三条规则仍不适用于它：

```text
[admin@MikroTik] > /mpls/mangle/print
Columns: CHAIN, EXP, SET-EXP, SET-MARK, PACKETS
# CHAIN    EXP  SET-EXP  SET-MARK  PACKETS
0 forward    0           m0             20
1 forward    0        3                 20
2 forward    3           m3              0
```

对于每个 EXP 值和 chain，每个动作只能由一条规则设置。针对同一 EXP 值使用相同动作的第二条规则会失败：

```text
[admin@MikroTik] > /mpls/mangle/add chain=forward exp=0 set-mark=m4
failure: conflicting forward set-mark rule (/mpls/mangle/add; line 1)
```
