---
sidebar_key: "user-guides/routing-and-networking-protocols/route-selection-and-filtering"
sidebar_position: 10
title: "路由选择与过滤"
description: "RouterOS 中的路由过滤器用于接受、拒绝和修改路由协议接收和发送的路由，规则类似脚本并按链分组。选择规则用于确定 BGP 向对等体发送哪些候选路由。"
tags:
  - 'routing-filtering'
  - 'route-selection'
  - 'bgp'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T11:41:27.419Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "路由选择与过滤"
---

路由过滤器接受、拒绝和修改路由协议接收或发送的路由。过滤规则在 [`/routing/filter/rule`](/docs/cli-reference/routing/filter/rule) 菜单中分组到命名链。协议按名称使用链，例如 [BGP 连接](/docs/cli-reference/routing/bgp/connection) 的 `input.filter` 和 `output.filter-chain`，或 [OSPF 实例](/docs/cli-reference/routing/ospf/instance) 的 `in-filter-chain` 和 `out-filter-chain`。[`/routing/filter/select-rule`](/docs/cli-reference/routing/filter/select-rule) 中的选择规则决定 BGP 向对等体发送哪些候选路由。

本页示例使用 eBGP。路由器位于 AS 65001。它从 BGP 连接 `peer1`（AS 65002）和 `peer2`（AS 65004）接收路由，并向 `peer3`（AS 65003）发送路由。

## 路由过滤 {#route-filtering}

### 规则语法和链处理 {#rule-syntax-and-chain-processing}

过滤规则是一种类似脚本的语句，包含匹配器和操作：

```text
if ( [matchers] ) { [actions] } else { [actions] }
```

不带 `if` 的规则会对每条路由执行其操作。以下规则匹配 192.0.2.0/24 中掩码长于 /24 的子网，并将其距离增加 1。其他所有路由的距离则减少 1：

```ros
/routing/filter/rule
add chain=myChain \
    rule="if (dst in 192.0.2.0/24 && dst-len>24) {set distance +1; accept} else {set distance -1; accept}"
```

RouterOS 会按顺序对每条路由运行链中的规则：

- `accept` 和 `reject` 会结束该路由在链中的处理。
- 既不接受也不拒绝的规则会将该路由及其所做的更改传递给下一条规则。多条规则所做的更改会累加。
- 到达链末尾的路由会被拒绝。不含 `accept` 的链会拒绝所有路由。
- `jump` 会运行另一条链。在该链末尾或执行到 `return` 时，调用链会继续执行其下一条规则。被调用链中的 `accept` 或 `reject` 会结束处理。
- 在 input 链中，被拒绝的路由会保留在路由表中，并带有 `F`（filtered）标志。它不会成为最佳路由的候选，但会占用内存。要在 BGP 前缀存储之前将其丢弃，请使用 [BGP connection](/docs/cli-reference/routing/bgp/connection) 的 `input.accept-*` 参数，例如 `input.accept-nlri`。
- 在 output 链中，被拒绝的路由不会发送给对等体。

输入链或输出链发生更改后，会作用于路由器已有的路由。BGP 会话无需重置。

例如，仅接受来自 `peer1` 且前缀长度不超过 /24 的 192.0.2.0/24 路由，并为带有团体属性 65002:100 的路由设置更高的本地优先级：

```ros
/routing/filter/rule
add chain=peer1-in rule="if (dst-len > 24) { reject }"
add chain=peer1-in \
    rule="if (bgp-communities includes 65002:100) { set bgp-local-pref 200 }"
add chain=peer1-in rule="if (dst in 192.0.2.0/24) { accept }"
/routing/bgp/connection/set [find name=peer1] input.filter=peer1-in
```

更长的前缀以及 192.0.2.0/24 之外的路由会被过滤：

```ros
[admin@MikroTik] > /routing/route/print where bgp.session=peer1-1
Flags: F - FILTERED, A - ACTIVE; b - BGP
Columns: DST-ADDRESS, GATEWAY, AFI, ROUTING-TABLE, DISTANCE, SCOPE,
         TARGET-SCOPE, IMMEDIATE-GW
   DST-ADDRESS      GATEWAY     AFI  ROUT  DI  SCOPE  TA  IMMEDIATE-GW
Ab 192.0.2.0/24     172.16.1.2  ip   main  20     40  10  172.16.1.2%ether2
Fb 192.0.2.0/25     172.16.1.2  ip   main  20     40  10  172.16.1.2%ether2
Fb 192.0.2.5/32     172.16.1.2  ip   main  20     40  10  172.16.1.2%ether2
Fb 192.0.2.128/26   172.16.1.2  ip   main  20     40  10  172.16.1.2%ether2
Fb 198.51.100.0/24  172.16.1.2  ip   main  20     40  10  172.16.1.2%ether2
Fb 203.0.113.0/24   172.16.1.2  ip   main  20     40  10  172.16.1.2%ether2
```

被接受的路由具有新的本地优先级：

```ros
[admin@MikroTik] > /routing/route/print detail where dst-address=192.0.2.0/24
Flags: A - ACTIVE; b - BGP
Ab afi=ip contribution=active dst-address=192.0.2.0/24 routing-table=main
   gateway=172.16.1.2 immediate-gw=172.16.1.2%ether2 distance=20 scope=40
   target-scope=10 belongs-to="bgp-IP-172.16.1.2" bgp.session=peer1-1
   .as-path="65002" .communities=graceful-shutdown,65002:100,65002:200
   .ext-communities=rt:65002:10,soo:65002:20,rt:1.1.1.1:222,
      raw:8006000000000000 .large-communities=7010:5:5,65551:1:100
   .local-pref=200 .origin=igp debug.fwp-ptr=0x203C2480

 b afi=ip contribution=candidate dst-address=192.0.2.0/24 routing-table=main
   gateway=172.16.4.4 immediate-gw=172.16.4.4%ether3 distance=20 scope=40
   target-scope=10 belongs-to="bgp-IP-172.16.4.4" bgp.session=peer2-1
   .as-path="65004" .origin=igp debug.fwp-ptr=0x203C2420
```

### Read-only properties

只读属性只能用于匹配。数值属性与数字或另一个数值属性进行比较，例如 `if (bgp-path-len < dst-len)`。只有一种可能操作的匹配器不需要运算符，例如 `if (protocol connected)`。标志属性不需要运算符或值，例如 `if (ospf-dn) { reject }`。

数值属性：

| Property | Description |
| :-- | :-- |
| `dst-len` | 目标前缀长度。 |
| `bgp-path-len` | BGP AS 路径中的 AS 号数量。对于没有 AS 路径的路由，例如 BGP 输出链中的直连路由，该值为 0。 |
| `bgp-input-local-as` | 接收该路由的 BGP 会话的本地 AS 号。 |
| `bgp-input-remote-as` | 该路由来自的对等体的 AS 号。 |
| `bgp-output-local-as` | 发送该路由的 BGP 会话的本地 AS 号。 |
| `bgp-output-remote-as` | 该路由发送到的对等体的 AS 号。 |
| `ospf-metric` | 路由的 OSPF 度量值。 |
| `ospf-tag` | 路由的 OSPF 标记。 |
| `rip-metric` | 路由的 RIP 度量值。 |
| `rip-tag` | 路由的 RIP 标记。 |

标志属性：

| 属性 | 描述 |
| :-- | :-- |
| `active` | 该路由处于活动状态。 |
| `bgp-atomic-aggregate` | 该路由带有 BGP ATOMIC_AGGREGATE 属性。 |
| `bgp-communities-empty` | 该路由没有 BGP 社区。 |
| `bgp-ext-communities-empty` | 该路由没有 BGP 扩展社区。 |
| `bgp-large-communities-empty` | 该路由没有 BGP 大社区。 |
| `bgp-network` | 该路由由本路由器从 BGP `output.network` 地址列表始发。 |
| `ospf-dn` | 该 OSPF 路由设置了 DN 位。 |

前缀属性：

| 属性 | 描述 |
| :-- | :-- |
| `dst` | 目标前缀。 |
| `ospf-fwd` | OSPF 转发地址。 |
| `bgp-input-local-addr` | 接收该路由的 BGP 会话的本地地址。 |
| `bgp-input-remote-addr` | 接收该路由的对等体地址。 |
| `bgp-output-local-addr` | 发送该路由的 BGP 会话的本地地址。 |
| `bgp-output-remote-addr` | 该路由发送到的对等体地址。 |

其他属性：

| 属性 | 值 | 描述 |
| :-- | :-- | :-- |
| `afi` | `ipv4`, `ipv6`, `l2vpn`, `l2vpn-cisco`, `vpnv4`, `vpnv6` | 路由的地址族。多个地址族用逗号分隔：`if (afi ipv4,ipv6)`。路由表中将 IPv4 路由显示为 `ip`，而过滤器使用 `ipv4`。 |
| `bgp-as-path` | regexp | 使用作用于 AS 编号的正则表达式匹配 AS 路径。请参阅本页后面的 AS 路径正则表达式匹配部分。 |
| `bgp-as-path-slow-legacy` | regexp | 已弃用。以文本字符串形式匹配 AS 路径，因此模式 `500` 会匹配 AS 65002。该匹配器速度较慢。仅在将配置迁移到 `bgp-as-path` 期间短时间使用。 |
| `chain` | chain name | 将另一个链作为匹配器运行：`if (chain other-chain)`。当该链接受路由时，匹配器为真。该链对路由所做的更改会保留。 |
| `origin` | instance name | 匹配来自特定 OSPF 或 RIP 实例的路由：`if (origin ospf-instance-1)`。 |
| `ospf-type` | `ext1`, `ext2`, `inter`, `intra`, `nssa1`, `nssa2` | OSPF 路由的类型：带 type 1 或 type 2 度量的外部路由（type 5 LSA）、区域间路由（type 3 LSA）、区域内路由（type 1 或 2 LSA），或带 type 1 或 type 2 度量的 NSSA 路由（type 7 LSA）。 |
| `protocol` | `bgp`, `bgp-mpls-vpn`, `connected`, `dhcp`, `fantasy`, `isis`, `modem`, `ospf`, `rip`, `slaac`, `static`, `vpn` | 路由来源的协议。 |
| `rpki` | `invalid`, `unknown`, `valid`, `unverified` | 路由的 [RPKI](/docs/user-guides/routing-and-networking-protocols/unicast/rpki) 前缀来源验证状态。 |
| `rpki-aspa` | `invalid`, `unknown`, `valid`, `unverified` | AS 路径的 [ASPA](/docs/user-guides/routing-and-networking-protocols/unicast/rpki#aspa-validation) 验证状态。 |
| `rtab` | table name | 路由所属的路由表。 |
| `vrf` | VRF name | 路由所属的 VRF。 |

### 可写属性 {#writable-properties}

可写属性可以通过 `set` 进行匹配和更改。数值可以取另一个数值属性的值（`set distance bgp-med`），值前面的 `+` 或 `-` 会按该数量更改当前值：`set bgp-local-pref +1`、`set distance +bgp-path-len`。使用 `yes` 或 `no` 设置标志：`set blackhole yes`。

数值属性：

| 属性 | 描述 |
| :-- | :-- |
| `distance` | 路由距离。 |
| `scope` | 路由作用域。 |
| `scope-target` | 路由的目标作用域。路由表中将其显示为 `target-scope`。 |
| `bgp-weight` | BGP 权重。 |
| `bgp-med` | 该路由器上路由的 BGP MED。路由器将其发送给 iBGP 对等体，而不发送给 eBGP 对等体。 |
| `bgp-out-med` | 发送给对等体的 BGP MED。在 eBGP 连接的输出链中设置。iBGP 对等体不会收到它。 |
| `bgp-local-pref` | BGP LOCAL_PREF。 |
| `bgp-igp-metric` | BGP IGP 度量值。 |
| `bgp-path-peer-prepend` | 对等体的 AS 号在 AS 路径开头重复的次数。在输入链中，`if (bgp-path-peer-prepend > 4) { reject }` 会拒绝对等体重复添加超过 4 次的路由，而 `set bgp-path-peer-prepend 1` 会移除对等体额外添加的重复项。在输出链中，`set bgp-path-peer-prepend 3` 会重复添加接收该路由的对等体的 AS 号：发送的路径中该 AS 号出现 3 次。对于该路由器始发的路由，在输出时此设置不起作用。 |
| `bgp-path-prepend` | 本地 AS 号在发送给对等体的 AS 路径中出现的次数。在 BGP 输出链中设置。 |
| `ospf-ext-metric` | 外部 OSPF 路由的度量值。 |
| `ospf-ext-tag` | 外部 OSPF 路由的标记。 |
| `rip-ext-metric` | 外部 RIP 路由的度量值。 |
| `rip-ext-tag` | 外部 RIP 路由的标记。 |

标志属性：

| 属性 | 描述 |
| :-- | :-- |
| `ospf-ext-dn` | 外部 OSPF 路由的 DN 位。 |
| `blackhole` | 将该路由设为黑洞路由。 |
| `suppress-hw-offload` | 是否[抑制路由的 L3 硬件卸载](/docs/bridging-and-switching/l3-hardware-offloading#suppressing-hw-offload)。 |
| `use-te-nexthop` | |

其他属性：

| 属性 | 值 | 描述 |
| :-- | :-- | :-- |
| `gw` | IP 地址或接口名称 | 路由的网关，为 IPv4 或 IPv6 地址或接口名称。在 BGP 输出中，当路由器是路由反射器、当 `nexthop-choice` 为 `propagate`，或对于没有 `nexthop-choice=force-self` 的非 eBGP 会话时，可以更改网关。 |
| `gw-ll` | IPv6 链路本地地址 | IPv6 链路本地下一跳。请与接口一起指定：`set gw-ll fe80::1%ether2`。适用与 `gw` 相同的 BGP 输出条件。 |
| `gw-interface` | 接口名称 | 网关的接口部分，例如用于下一跳 `192.0.2.1%ether1`。 |
| `gw-check` | `none`、`arp`、`icmp`、`bfd` | 路由器检查网关的方式。 |
| `pref-src` | IPv4 或 IPv6 地址 | 首选源地址。 |
| `bgp-origin` | `igp`、`egp`、`incomplete` | BGP ORIGIN 属性。 |
| `ospf-ext-fwd` | IPv4 或 IPv6 地址 | 外部 OSPF 路由的转发地址。 |
| `ospf-ext-type` | `type1`、`type2` | 外部 OSPF 路由的度量类型。 |
| `comment` | 字符串 | 路由的注释。路由表将其显示为 `;;;` 行。 |
| `bgp-communities` | 团体或 `community-list` 名称 | BGP 团体属性（[RFC 1997](https://tools.ietf.org/html/rfc1997)）。每个团体为 32 位。 |
| `bgp-ext-communities` | 扩展团体或 `community-ext-list` 名称 | BGP 扩展团体属性（[RFC 4360](https://tools.ietf.org/html/rfc4360)）。RouterOS 会解析路由目标（前缀 `rt:`）和源站点（前缀 `soo:`）值，例如 `set bgp-ext-communities rt:65002:10`。其他类型请写成 64 位十六进制值：`set bgp-ext-communities 0x8006000000000000`。RouterOS 可解析类型的十六进制值会以该类型显示，例如 `0x0002fde800000064` 显示为 `rt:65000:100`。 |
| `bgp-large-communities` | 大型团体或 `community-large-list` 名称 | BGP 大型团体属性（[RFC 8092](https://datatracker.ietf.org/doc/html/rfc8092)）。它包含 32 位 AS 号，这些 AS 号无法放入标准团体（`65551:100` 会被作为标准团体拒绝）。每个团体为 12 字节，分为三部分：`global-admin:local-part-1:local-part-2`。 |

### 命令 {#commands}

| 命令 | 说明 |
| :-- | :-- |
| `accept` | 接受路由并停止处理该链。 |
| `reject` | 拒绝路由并停止处理该链。在 input 链中，路由器将该路由保留为 filtered（`F` 标志），且该路由不是最佳路由的候选。在 output 链中，不发送该路由。 |
| `return` | 返回到调用链。 |
| `jump <chain>` | 运行另一条链的规则。 |
| `set <property> <value>` | 设置可写属性。 |
| `unset <property>` | 移除 `pref-src`、`bgp-med`、`bgp-out-med` 或 `bgp-local-pref` 的值。 |
| `append <property> <value>` | 添加到 `bgp-communities`、`bgp-ext-communities`、`bgp-large-communities` 或 `comment`。 |
| `delete <property> <value>` | 从 `bgp-communities`、`bgp-ext-communities` 或 `bgp-large-communities` 中删除团体。关键字列于“删除 BGP 团体”部分。 |
| `filter <property> <value>` | `delete` 的反向操作：仅保留给定团体并删除其余团体。作用于与 `delete` 相同的属性。 |
| `rpki-verify <group>` | 对照 [RPKI](/docs/user-guides/routing-and-networking-protocols/unicast/rpki) 组检查链中的路由，以进行前缀源验证。将其放在该链的 `rpki` 匹配器之前：`rpki-verify group1`，然后 `if (rpki invalid) { reject }`。若链中没有 `rpki-verify`，则 `rpki unknown` 和 `rpki unverified` 不匹配。当该组没有 RPKI 数据时，状态为 `unverified`。 |
| `rpki-aspa-verify <group>` | 对照 RPKI 组检查链中的路由，以进行 [ASPA](/docs/user-guides/routing-and-networking-protocols/unicast/rpki#aspa-validation) 验证。 |

### Operators

#### 逻辑运算符 {#logical-operators}

| 运算符 | 说明 | 示例 |
| :-- | :-- | :-- |
| `&&` | 逻辑与。 | `if (dst in 192.168.0.0/16 && dst-len in 16-32) { reject }` |
| `\|\|` | 逻辑或。 | `if (dst in 192.168.0.0/16 \|\| dst-len in 16-32) { reject }` |
| `not` | 逻辑非。 | `if (not bgp-network) { reject }` |

#### 数值运算符 {#numeric-operators}

| 运算符 | 描述 |
| :-- | :-- |
| `in` | 当值位于该范围内时为 true。将范围写为 `16-32` 或 `16..32`。 |
| `==` | 当两个值相等时为 true。 |
| `!=` | 当两个值不相等时为 true。 |
| `>` | 当左侧值大于右侧值时为 true。 |
| `<` | 当左侧值小于右侧值时为 true。 |
| `>=` | 当左侧值大于或等于右侧值时为 true。 |
| `<=` | 当左侧值小于或等于右侧值时为 true。 |

#### 前缀运算符 {#prefix-operators}

| 运算符 | 描述 |
| :-- | :-- |
| `in` | 当前缀为指定的网络或其子网之一时为 true：`dst in 192.0.2.0/24` 匹配 192.0.2.0/24 和 192.0.2.0/25。 |
| `==` | 当前缀等于指定值时为 true。 |
| `!=` | 当前缀不等于指定值时为 true。 |

`in` 也接受防火墙地址列表（`/ip/firewall/address-list`）的名称：`dst in list_name`。与地址列表配合使用时，`in` 匹配列表中的精确前缀，也匹配列表条目内部的 /32 路由，因为地址列表匹配主机地址。列表条目 192.0.2.0/24 匹配路由 192.0.2.0/24 和 192.0.2.5/32，但不匹配 192.0.2.0/25。若要排除 /32 路由，请添加前缀长度：`if (dst in list_name && dst-len < 32) { accept }`。

#### 团体属性运算符 {#community-operators}

这些运算符作用于 `bgp-communities`、`bgp-ext-communities` 和 `bgp-large-communities`。在示例中，路由具有团体属性 65002:100 和 65002:200，且没有其他团体属性时，即为匹配。

| 运算符 | 条件为真时 | 匹配示例 |
| :-- | :-- | :-- |
| `equal` | 路由恰好具有给定的团体属性。 | `equal 65002:100,65002:200` |
| `equal-list` | 路由恰好具有列表中的团体属性。 | |
| `any` | 路由至少具有给定的一个团体属性。 | `any 65002:100,65002:300` |
| `any-list` | 路由至少具有列表中的一个团体属性。 | |
| `includes` | 路由具有所有给定的团体属性，且可能更多。 | `includes 65002:100` |
| `includes-list` | 路由具有列表中的所有团体属性。 | |
| `subset` | 路由的每个团体属性都是给定的团体属性之一。 | `subset 65002:100,65002:200,65002:300` |
| `subset-list` | 路由的每个团体属性都在列表中。 | |
| `any-regexp` | 路由的至少一个团体属性与 regexp 匹配。regexp 语法请参阅“Community regexp matching”。 | `any-regexp ^65002:2` |
| `subset-regexp` | 路由的每个团体属性都与 regexp 匹配。 | `subset-regexp ^65002:` |

:::note
当路由没有该类型的团体属性时，“any”运算符（`any`、`any-list`、`any-regexp`）为 false，因为路由没有可匹配的团体属性。“subset”运算符（`subset`、`subset-list`、`subset-regexp`）为 true，因为空集是任何集合的子集。要检查空属性，请使用 `bgp-communities-empty`、`bgp-ext-communities-empty` 或 `bgp-large-communities-empty`。
:::

#### 字符串运算符 {#string-operators}

| 运算符 | 描述 | 示例 |
| :-- | :-- | :-- |
| `find` | 当值包含该子字符串时为真。 | `if (comment find c12)` |
| `regexp` | 当值与正则表达式匹配时为真。 | `if (comment regexp ^abc[0-9]+)` |

### 删除 BGP 团体 {#delete-bgp-communities}

`delete` 命令从路由中删除团体。除了团体值和列表名称外，它还接受针对每种团体类型的关键字：

- `bgp-communities`:
  - `wk` - 删除公认团体。
  - `other` - 删除非公认团体。
  - `regexp "<pattern>"` - 删除匹配正则表达式的团体。
  - `<community-list name>` - 删除该列表中的团体，包括与该列表中 `regexp` 条目匹配的团体。
- `bgp-ext-communities`:
  - `rt` - 删除路由目标。
  - `soo` - 删除站点起源值。
  - `other` - 删除非路由目标或站点起源值的扩展团体。
  - `regexp "<pattern>"` - 删除匹配正则表达式的扩展团体。
  - `<community-ext-list name>` - 删除该列表中的扩展团体，包括与该列表中 `regexp` 条目匹配的扩展团体。
- `bgp-large-communities`:
  - `all` - 删除所有大团体。
  - `regexp "<pattern>"` - 删除匹配正则表达式的大团体。
  - `<community-large-list name>` - 删除该列表中的大团体，包括与该列表中 `regexp` 条目匹配的大团体。

多个值之间用逗号分隔。例如，从 `community-ext-list` 中删除所有站点起源值、其他类型的扩展团体和路由目标：

```ros
/routing/filter/community-ext-list
add list=myRTList communities="rt:1.1.1.1:222"
/routing/filter/rule
add chain=myChain rule="delete bgp-ext-communities soo,other,myRTList;"
```

删除管理域 65551 的所有大团体，无论另外两部分是什么：

```ros
/routing/filter/rule
add chain=myChain \
    rule="delete bgp-large-communities regexp \"^65551:[0-9]+:[0-9]+\$\""
```

### AS 路径正则表达式匹配 {#as-path-regexp-matching}

AS 路径是一串自治系统号（ASN）的序列。例如，AS 路径 `123 456 789` 表示该路由起源于 AS 789，并在到达 AS 123 之前经过了 AS 456。要在 AS 路径中匹配 AS 号或 AS 号集合，请使用带 `bgp-as-path` 匹配器的正则表达式（regexp）。

正则表达式可以通过两种方式作用于 AS 路径：

- 作用于转换为字符串的整条 AS 路径。正则表达式匹配字符。Cisco 路由器以及已弃用的 `bgp-as-path-slow-legacy` 匹配器采用这种方式。
- 作用于路径中的每个 AS 号（按数字处理）。正则表达式匹配 AS 号。Juniper 路由器和 `bgp-as-path` 匹配器采用这种方式。

按 AS 号逐个匹配比字符串匹配更快，且消耗的资源更少。为字符串匹配编写的模式无法原样复制使用：它们可能产生语法错误，或匹配到其他路径。

以本条规则为例：

```ros
/routing/filter/rule
add chain=myChain rule="if (bgp-as-path .1234.) {accept}"
```

该模式匹配 AS 路径中间任意位置的 AS 号 1234，例如 `1 1234 2`。使用字符串匹配时，`.` 可以匹配任意字符，包括 AS 号之间的空格，因此同一模式也会匹配不包含 AS 1234 的路径，例如 `112345`。

字符串模式 `1234[5-9]` 匹配路径中任意位置的文本 12345 到 12349，例如 `12345 3434` 和 `11 9123467 22`。按 AS 号匹配时，同一模式匹配 AS 号 1234 后接 5 到 9 之间的 AS 号，例如 `1234 7 111` 或 `111 1234 5 222`。它不匹配 `12345 3434`。

:::warning
不要从字符串匹配配置（例如 Cisco 配置）中复制 regexp 模式。它们可能匹配与预期不同的路径，从而导致危险的配置。
:::

`^$` 匹配 AS 路径为空的 BGP 路由，例如由 iBGP 对等体发起的路由。没有 AS 路径的路由（例如 BGP 输出链中的直连路由）不匹配任何正则表达式，甚至不匹配 `^$`。要同时匹配两者，请使用 `bgp-path-len == 0`。在输出链中，AS 路径不包含本地 AS 号。

#### 测试正则表达式 {#test-a-regexp}

`/routing/filter/test-as-path-regexp` 命令可在过滤器中使用正则表达式之前，先将其与 AS 路径进行比对。该命令还接受来自 [`/routing/filter/num-list`](/docs/cli-reference/routing/filter/num-list) 的数字列表。创建列表：

```ros
/routing/filter/num-list/add list=test range=100-1500
```

测试使用该列表的正则表达式：

```ros
[admin@MikroTik] > /routing/filter/test-as-path-regexp regexp="[[:test:]] 5678\$" as-path="1234,5678"
 match
```

在命令中，引号字符串内的 `$` 需写作 `\$`。该命令会输出 `match` 或 `no match`。

#### 支持的运算符 {#supported-operators}

| 运算符 | 说明 | 示例 | 匹配 | 不匹配 |
| :-- | :-- | :-- | :-- | :-- |
| `^` | 路径的开头。 | `^1234`：路径以 AS 1234 开头。 | `1234 5678` | `5678 1234` |
| `$` | 路径的结尾。 | `1234$`：路由始发于 AS 1234。 | `5678 1234` | `1234 5678` |
| `*` | AS 号出现零次或多次。 | `^1234*$`：空路径，或仅包含 AS 1234 的路径。 | `1234`、`1234 1234 1234`、空路径 | `1234 5678` |
| `+` | AS 号出现一次或多次。 | `1234+`：AS 1234 至少出现一次。 | `1234`、`3 1234 6` | `12345 678` |
| `?` | AS 号出现零次或一次。 | `^1234? 5678`：路径以 5678 开头，或以一个 1234 后接 5678 开头。 | `5678`、`1234 5678` | `1234 1234 5678`、`12345 5678` |
| `.` | 任意一个 AS 号。 | `^.$`：长度为 1 的路径。 | `12345`、`45678` | `1234 5678` |
| `\|` | 多个备选项之一。 | `^(1234\|5678)`：路径以 AS 1234 或 5678 开头。 | `1234`、`5678`、`1234 5678` | `91011` |
| `[ ]`, `[^ ]` | 集合中的一个 AS 号；若方括号后带 `^`，则为不在集合中的一个 AS 号。集合可包含 AS 号、范围和编号列表：`[[:list_name:]]`。 | `^[1234 5678 1-100]`：路径以 1234、5678 或 1 到 100 的 AS 号开头。 | `1234`、`99`、`5678` | `101` |
| `()` | 项的组合。 | `^(1234$\|5678)`：路径仅为 AS 1234，或以 AS 5678 开头。 | `1234`、`5678 9999` | `1234 5678` |

不支持 `{2}` 之类的重复范围。请改为多次写入 AS 号：`^1234 1234$`。

### 社区列表和数字列表 {#community-and-number-lists}

[`/routing/filter/num-list`](/docs/cli-reference/routing/filter/num-list) 菜单中的数字列表保存数字和范围。AS path 正则表达式将其用作 `[[:list_name:]]`，数字匹配器将其用作 `in list_name`，例如 `if (bgp-input-remote-as in list_name)`。

社区列表保存 BGP 社区，用于匹配、追加和设置。每种社区类型都有各自的菜单：[`community-list`](/docs/cli-reference/routing/filter/community-list)、[`community-ext-list`](/docs/cli-reference/routing/filter/community-ext-list) 和 [`community-large-list`](/docs/cli-reference/routing/filter/community-large-list)。

例如，匹配携带某列表中全部社区的路由，并删除其所有社区：

```ros
/routing/filter/community-list
add communities=65002:100 list=myCommunityList

/routing/filter/rule
add chain=myChain \
    rule="if (bgp-communities equal-list myCommunityList) {delete bgp-communities wk,other; accept;}"
```

社区列表中的每一项要么保存社区值（`communities` 参数），要么保存正则表达式（`regexp` 参数），不能同时保存两者。一个列表可以混合包含这两种类型的项：

```ros
/routing/filter/community-list/add list=myList communities=65002:100
/routing/filter/community-list/add list=myList regexp="^65002:.*"
```

### 社区正则表达式匹配 {#community-regexp-matching}

社区正则表达式匹配针对每个社区的文本形式进行，而 AS 路径正则表达式匹配则针对 AS 号进行。正则表达式会分别应用于该属性的每个社区，其形式与 `/routing/route/print detail` 显示的相同：

| Community type | Text form | Examples |
| :-- | :-- | :-- |
| BGP communities (RFC 1997) | `asn:value`, both fields in decimal. Well-known communities are shown by name, and some printed names differ from the names you type in a rule or list (`llgr-stale` is shown as `LLGR-stale`, `no-peer` as `nopeer`, `route-filter-4` as `filter-4`). A regexp must use the printed name, because matching is case-sensitive. Printed names: `internet`, `graceful-shutdown`, `accept-own`, `accept-own-nh`, `filter-4`, `filter-6`, `filter-xlate-4`, `filter-xlate-6`, `LLGR-stale`, `no-LLGR`, `blackhole`, `no-export`, `no-advertise`, `local-as`, `nopeer`. | `65551:100`, `no-export` |
| BGP extended communities (RFC 4360) | The prefix `rt:` (route target) or `soo:` (site of origin), then the value in `asn:value`, `ipv4:value` or `asn4:value` form. A two-octet AS number in the four-octet field is shown with an `L` suffix. Other known types are shown as `encap:`, `es-label:`, `es-import:` or `mobility:` values. All other extended communities are shown as `raw:<hex>`. | `rt:65551:100`, `soo:1.2.3.4:5`, `rt:65000L:10`, `raw:8006000000000000` |
| BGP large communities (RFC 8092) | `global-admin:local-part-1:local-part-2`, each part a decimal 32-bit number. All three parts are always shown, including zero values. | `65551:0:100` |

该正则表达式使用与路由过滤器的 `comment regexp` 匹配器相同的引擎。其语法类似 POSIX ERE，支持 `^`、`$`、`.`、`*`、`+`、`?`、`|`、`()` 以及字符类 `[ ]` 和 `[^ ]`。不支持重复次数边界 `{n,m}`。反斜杠可转义一个字符，因此 `\d` 匹配字母 `d`。数字请使用 `[0-9]`。匹配区分大小写且不进行锚定：使用 `^` 和 `$` 匹配整个社区。脚本中的 `~` 运算符使用不同的正则表达式实现，因此同一个模式并不总是能在两者中都有效。

例如，拒绝携带管理域 7010 的大型团体属性的路由：

```ros
/routing/filter/community-large-list/add list=lcom7010 \
    regexp="^7010:[0-9]+:[0-9]+\$"

/routing/filter/rule
add chain=bgp-in \
    rule="if (bgp-large-communities any-list lcom7010) {reject;}"
```

团体列表的正则表达式条目可用于匹配（`any-list`、`includes-list`、`subset-list`、`equal-list`），也可用于 `delete` 和 `filter`，这两者会删除与列表中的正则表达式条目匹配的团体属性。`append` 和 `set` 只写入包含团体值的条目，因为正则表达式是模式，不是值。对没有团体值的列表（空列表或仅包含正则表达式的列表）使用 `set`，会从路由中删除该类型的所有团体属性。对此类列表使用 `append` 不会产生任何变化。

## 路由选择 {#route-selection}

当 BGP 向对等体发送路由时，默认会为每个前缀发送最佳路由。启用 [BGP 附加路径](/docs/cli-reference/routing/bgp/connection)（`output.add-path`）时也是如此。路由器针对 192.0.2.0/24 有两条候选路由。来自 `peer1` 的路由处于活动状态，因为前面示例中的输入过滤器为其设置了更高的本地优先级：

```ros
[admin@MikroTik] > /routing/route/print where dst-address=192.0.2.0/24
Flags: A - ACTIVE; b - BGP
Columns: DST-ADDRESS, GATEWAY, AFI, ROUTING-TABLE, DISTANCE, SCOPE,
         TARGET-SCOPE, IMMEDIATE-GW
   DST-ADDRESS   GATEWAY     AFI  ROUT  DISTANCE  SCOPE  TA  IMMEDIATE-GW
Ab 192.0.2.0/24  172.16.1.2  ip   main        20     40  10  172.16.1.2%ether2
 b 192.0.2.0/24  172.16.4.4  ip   main        20     40  10  172.16.4.4%ether3
```

在 [`/routing/filter/select-rule`](/docs/cli-reference/routing/filter/select-rule) 菜单中选择规则以选择其他路由。将 select 链设置为 BGP 连接的 `output.filter-select`。带有 `do-where` 的 select 规则会选择 `do-where` 的路由过滤链所接受的路由。当 select 链未为某个前缀选到任何路由时，BGP 不会将该前缀发送给对端。

以下 select 链执行与默认选择相同的操作，并选择活动路由：

```ros
/routing/filter/rule
add chain=get_active rule="if (active) {accept}"

/routing/filter/select-rule
add chain=my_select_chain do-where=get_active
```

要向 `peer3` 发送从 AS 65004 学到的路由而不是活动路由：

```ros
/routing/filter/rule
add chain=from-as65004 rule="if (bgp-input-remote-as == 65004) {accept}"
/routing/filter/select-rule
add chain=prefer-as65004 do-where=from-as65004
/routing/bgp/connection/set [find name=peer3] \
    output.filter-select=prefer-as65004
```

`peer3` 会获得经由 AS 65004 的路由。没有来自 AS 65004 路由的前缀不会发送给 `peer3`。会话名称为连接名称加数字，此处为 `peer3-1`：

```ros
[admin@MikroTik] > /routing/bgp/advertisements/print detail where peer=peer3-1
 peer=peer3-1 dst=192.0.2.0/24 afi=ip nexthop=172.16.0.1 origin=0
 as-path=sequence 65001 65004

 peer=peer3-1 dst=203.0.113.0/24 afi=ip nexthop=172.16.0.1 origin=0
 as-path=sequence 65001 65004
```

输出链（`output.filter-chain`）作用于 select 链选中的路由。当它拒绝选中的路由时，BGP 不会为该前缀发送其他候选路由。

使用 BGP additional paths 时，带 `do-take` 的 select 规则设置 BGP 为每个前缀发送的候选路由数量。在 RouterOS 对端上，启用 `input.add-path` 以接受额外路径。例如，为每个前缀向 `peer3` 最多发送 2 条路径：

```ros
/routing/filter/select-rule
add chain=select-for-addpath do-take=2
/routing/bgp/connection/set [find name=peer3] output.add-path=ip \
    output.filter-select=select-for-addpath
```

路由器对 203.0.113.0/24 有三条候选路由，分别来自 `peer1`、`peer2` 和一个 iBGP 对端，并发送其中两条：

```ros
[admin@MikroTik] > /routing/bgp/advertisements/print where peer=peer3-1 && dst=203.0.113.0/24
Columns: DST, PEER, AFI, NEXTHOP
DST             PEER     AFI  NEXTHOP
203.0.113.0/24  peer3-1  ip   172.16.0.1
203.0.113.0/24  peer3-1  ip   172.16.0.1
```

## 路由过滤器向导 {#routing-filter-wizard}

[`/routing/filter/filter-wizard`](/docs/cli-reference/routing/filter/filter-wizard) 命令根据参数构建过滤规则，作为编写规则语法的一种替代方式。该命令会显示其创建的规则，将规则添加到链的末尾，并为其添加注释 `added by filter-wizard`：

```ros
[admin@MikroTik] > /routing/filter/filter-wizard action=accept chain=vpn-in afi=vpnv4 set-bgp-ext-communities=rt:2:2
 Filter rule 'if (afi vpnv4) { set bgp-ext-communities rt:2:2; accept; }' added

[admin@MikroTik] > /routing/filter/rule/print where chain=vpn-in
4  ;;; added by filter-wizard
   chain=vpn-in
   rule="if (afi vpnv4) { set bgp-ext-communities rt:2:2; accept; }"
```

向导参数并不总是使用规则中的名称：`afi=ip` 会变为 `afi ipv4`，`dst=192.0.2.0/24` 会变为 `dst == 192.0.2.0/24`，这是精确匹配，而不是 `dst in`。

当向导无法添加规则时，会打印错误，并使用 `route` 和 `error` 主题记录该错误：

```ros
[admin@MikroTik] > /routing/filter/filter-wizard action=accept chain=vpn-in afi=vpnv4 match-chain=vpn-in
 Error adding 'if (chain vpn-in && afi vpnv4) { accept; }'match with 'vpn-in' creates chain loop (6)

[admin@MikroTik] > /log/print where topics~"error" && message~"vpn-in"
 2026-12-01 08:53:54 route,error Error adding 'if (chain vpn-in && afi vpnv4) { accept; }'match with 'vpn-in' creates chain loop (6)
```
