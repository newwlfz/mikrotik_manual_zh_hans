---
sidebar_key: "user-guides/routing-and-networking-protocols/route-selection-and-filtering"
sidebar_position: 10
title: "Route Selection and Filtering"
description: 'Routing filters in RouterOS accept, reject and change the routes that routing protocols receive and send, with script-like rules grouped in chains. Select rules choose which candidate routes BGP sends to a peer.'
tags:
  - 'routing-filtering'
  - 'route-selection'
  - 'bgp'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T11:12:45.709Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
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

#### String operators

| Operator | Description | Example |
| :-- | :-- | :-- |
| `find` | True when the value contains the substring. | `if (comment find c12)` |
| `regexp` | True when the value matches the regexp. | `if (comment regexp ^abc[0-9]+)` |

### Delete BGP communities

The `delete` command removes communities from a route. Besides community values and list names, it accepts keywords for each type of community:

- `bgp-communities`:
  - `wk` - Remove the well-known communities.
  - `other` - Remove the communities that are not well-known.
  - `regexp "<pattern>"` - Remove the communities that match the regexp.
  - `<community-list name>` - Remove the communities of the list, including the communities that match `regexp` entries of the list.
- `bgp-ext-communities`:
  - `rt` - Remove the route targets.
  - `soo` - Remove the site of origin values.
  - `other` - Remove the extended communities that are not route targets or site of origin values.
  - `regexp "<pattern>"` - Remove the extended communities that match the regexp.
  - `<community-ext-list name>` - Remove the extended communities of the list, including the ones that match `regexp` entries of the list.
- `bgp-large-communities`:
  - `all` - Remove all large communities.
  - `regexp "<pattern>"` - Remove the large communities that match the regexp.
  - `<community-large-list name>` - Remove the large communities of the list, including the ones that match `regexp` entries of the list.

You can give several values separated by commas. For example, delete all site of origin values, the other types of extended communities, and the route targets from a `community-ext-list`:

```ros
/routing/filter/community-ext-list
add list=myRTList communities="rt:1.1.1.1:222"
/routing/filter/rule
add chain=myChain rule="delete bgp-ext-communities soo,other,myRTList;"
```

Delete all large communities of the administrative domain 65551, whatever the other two parts are:

```ros
/routing/filter/rule
add chain=myChain \
    rule="delete bgp-large-communities regexp \"^65551:[0-9]+:[0-9]+\$\""
```

### AS path regexp matching

An AS path is a sequence of autonomous system numbers (ASNs). For example, the AS path `123 456 789` means that the route originated in AS 789 and passed AS 456 before it reached AS 123. To match AS numbers or sets of AS numbers in the AS path, use a regular expression (regexp) with the `bgp-as-path` matcher.

A regexp can work on the AS path in two ways:

- On the whole AS path converted to a string. The regexp matches characters. Cisco routers and the deprecated `bgp-as-path-slow-legacy` matcher work this way.
- On each AS number of the path as a number. The regexp matches AS numbers. Juniper routers and the `bgp-as-path` matcher work this way.

Matching per AS number is faster and uses fewer resources than string matching. Patterns written for string matching cannot be copied as they are: they can give syntax errors or match other paths.

Take this rule:

```ros
/routing/filter/rule
add chain=myChain rule="if (bgp-as-path .1234.) {accept}"
```

The pattern matches the AS number 1234 anywhere in the middle of the AS path, for example `1 1234 2`. With string matching, `.` matches any character, including the space between AS numbers, so the same pattern also matches paths that do not contain AS 1234, such as `112345`.

The string pattern `1234[5-9]` matches the text 12345 through 12349 anywhere in the path, for example `12345 3434` and `11 9123467 22`. Matched per AS number, the same pattern matches the AS number 1234 followed by an AS number from 5 to 9, for example `1234 7 111` or `111 1234 5 222`. It does not match `12345 3434`.

:::warning
Do not copy regexp patterns from string-matching configurations, such as Cisco configurations. They can match other paths than intended, which can lead to dangerous configurations.
:::

`^$` matches a BGP route with an empty AS path, such as a route an iBGP peer originated. A route without an AS path, such as a connected route in a BGP output chain, does not match any regexp, not even `^$`. To match both, use `bgp-path-len == 0`. In an output chain, the AS path does not include the local AS number.

#### Test a regexp

The `/routing/filter/test-as-path-regexp` command checks a regexp against an AS path before you use it in a filter. It also takes number lists from [`/routing/filter/num-list`](/docs/cli-reference/routing/filter/num-list). Create a list:

```ros
/routing/filter/num-list/add list=test range=100-1500
```

Test a regexp that uses the list:

```ros
[admin@MikroTik] > /routing/filter/test-as-path-regexp regexp="[[:test:]] 5678\$" as-path="1234,5678"
 match
```

In a command, write `$` inside a quoted string as `\$`. The command prints `match` or `no match`.

#### Supported operators

| Operator | Description | Example | Matches | Does not match |
| :-- | :-- | :-- | :-- | :-- |
| `^` | Start of the path. | `^1234`: the path starts with AS 1234. | `1234 5678` | `5678 1234` |
| `$` | End of the path. | `1234$`: the route originated in AS 1234. | `5678 1234` | `1234 5678` |
| `*` | Zero or more occurrences of the AS number. | `^1234*$`: an empty path, or a path of AS 1234 only. | `1234`, `1234 1234 1234`, empty path | `1234 5678` |
| `+` | One or more occurrences of the AS number. | `1234+`: AS 1234 appears at least once. | `1234`, `3 1234 6` | `12345 678` |
| `?` | Zero or one occurrence of the AS number. | `^1234? 5678`: the path starts with 5678, or with one 1234 and then 5678. | `5678`, `1234 5678` | `1234 1234 5678`, `12345 5678` |
| `.` | Any one AS number. | `^.$`: a path of length one. | `12345`, `45678` | `1234 5678` |
| `\|` | One of the alternatives. | `^(1234\|5678)`: the path starts with AS 1234 or 5678. | `1234`, `5678`, `1234 5678` | `91011` |
| `[ ]`, `[^ ]` | One AS number from the set, or with `^` after the bracket, one AS number not in the set. A set can hold AS numbers, ranges and number lists: `[[:list_name:]]`. | `^[1234 5678 1-100]`: the path starts with 1234, 5678 or an AS number from 1 to 100. | `1234`, `99`, `5678` | `101` |
| `()` | Group of terms. | `^(1234$\|5678)`: the path is only AS 1234, or starts with AS 5678. | `1234`, `5678 9999` | `1234 5678` |

Repetition ranges such as `{2}` are not supported. Write the AS number several times instead: `^1234 1234$`.

### Community and number lists

Number lists in the [`/routing/filter/num-list`](/docs/cli-reference/routing/filter/num-list) menu hold numbers and ranges. AS path regexps use them as `[[:list_name:]]`, and numeric matchers as `in list_name`, for example `if (bgp-input-remote-as in list_name)`.

Community lists hold BGP communities for matching, appending and setting. Each type of community has its own menu: [`community-list`](/docs/cli-reference/routing/filter/community-list), [`community-ext-list`](/docs/cli-reference/routing/filter/community-ext-list) and [`community-large-list`](/docs/cli-reference/routing/filter/community-large-list).

For example, match a route that carries exactly the communities of a list, and remove all its communities:

```ros
/routing/filter/community-list
add communities=65002:100 list=myCommunityList

/routing/filter/rule
add chain=myChain \
    rule="if (bgp-communities equal-list myCommunityList) {delete bgp-communities wk,other; accept;}"
```

Each entry of a community list holds either community values (the `communities` parameter) or a regexp (the `regexp` parameter), not both. A list can mix both kinds of entries:

```ros
/routing/filter/community-list/add list=myList communities=65002:100
/routing/filter/community-list/add list=myList regexp="^65002:.*"
```

### Community regexp matching

Community regexp matching works on the text form of each community, unlike AS path regexp matching, which works on AS numbers. The regexp is applied to each community of the attribute separately, in the form that `/routing/route/print detail` shows:

| Community type | Text form | Examples |
| :-- | :-- | :-- |
| BGP communities (RFC 1997) | `asn:value`, both fields in decimal. Well-known communities are shown by name, and some printed names differ from the names you type in a rule or list (`llgr-stale` is shown as `LLGR-stale`, `no-peer` as `nopeer`, `route-filter-4` as `filter-4`). A regexp must use the printed name, because matching is case-sensitive. Printed names: `internet`, `graceful-shutdown`, `accept-own`, `accept-own-nh`, `filter-4`, `filter-6`, `filter-xlate-4`, `filter-xlate-6`, `LLGR-stale`, `no-LLGR`, `blackhole`, `no-export`, `no-advertise`, `local-as`, `nopeer`. | `65551:100`, `no-export` |
| BGP extended communities (RFC 4360) | The prefix `rt:` (route target) or `soo:` (site of origin), then the value in `asn:value`, `ipv4:value` or `asn4:value` form. A two-octet AS number in the four-octet field is shown with an `L` suffix. Other known types are shown as `encap:`, `es-label:`, `es-import:` or `mobility:` values. All other extended communities are shown as `raw:<hex>`. | `rt:65551:100`, `soo:1.2.3.4:5`, `rt:65000L:10`, `raw:8006000000000000` |
| BGP large communities (RFC 8092) | `global-admin:local-part-1:local-part-2`, each part a decimal 32-bit number. All three parts are always shown, including zero values. | `65551:0:100` |

The regexp uses the same engine as the `comment regexp` matcher of routing filters. Its syntax is like POSIX ERE and supports `^`, `$`, `.`, `*`, `+`, `?`, `|`, `()` and the character classes `[ ]` and `[^ ]`. Repetition bounds `{n,m}` are not supported. A backslash escapes one literal character, so `\d` matches the letter `d`. Use `[0-9]` for digits. Matching is case-sensitive and not anchored: use `^` and `$` to match the whole community. The scripting `~` operator uses a different regexp implementation, so a pattern does not always work in both.

For example, reject the routes that carry a large community of the administrative domain 7010:

```ros
/routing/filter/community-large-list/add list=lcom7010 \
    regexp="^7010:[0-9]+:[0-9]+\$"

/routing/filter/rule
add chain=bgp-in \
    rule="if (bgp-large-communities any-list lcom7010) {reject;}"
```

Regexp entries of community lists work for matching (`any-list`, `includes-list`, `subset-list`, `equal-list`) and with `delete` and `filter`, which remove the communities that match a regexp entry of the list. `append` and `set` write only the entries with community values, because a regexp is a pattern, not a value. `set` with a list that has no community values (an empty list or a list of regexps only) removes all communities of that type from the route. `append` with such a list changes nothing.

## Route selection

When BGP sends routes to a peer, it sends the best route for each prefix by default. This also holds when [BGP additional paths](/docs/cli-reference/routing/bgp/connection) (`output.add-path`) are enabled. The router has two candidate routes for 192.0.2.0/24. The route from `peer1` is active, because the input filter of the earlier example gave it a higher local preference:

```ros
[admin@MikroTik] > /routing/route/print where dst-address=192.0.2.0/24
Flags: A - ACTIVE; b - BGP
Columns: DST-ADDRESS, GATEWAY, AFI, ROUTING-TABLE, DISTANCE, SCOPE,
         TARGET-SCOPE, IMMEDIATE-GW
   DST-ADDRESS   GATEWAY     AFI  ROUT  DISTANCE  SCOPE  TA  IMMEDIATE-GW
Ab 192.0.2.0/24  172.16.1.2  ip   main        20     40  10  172.16.1.2%ether2
 b 192.0.2.0/24  172.16.4.4  ip   main        20     40  10  172.16.4.4%ether3
```

Select rules in the [`/routing/filter/select-rule`](/docs/cli-reference/routing/filter/select-rule) menu choose other routes. Set the select chain as `output.filter-select` of the BGP connection. A select rule with `do-where` selects the routes that the routing filter chain of `do-where` accepts. When the select chain selects no route for a prefix, BGP does not send that prefix to the peer.

The following select chain does the same as the default selection, and chooses the active route:

```ros
/routing/filter/rule
add chain=get_active rule="if (active) {accept}"

/routing/filter/select-rule
add chain=my_select_chain do-where=get_active
```

To send `peer3` the routes learned from AS 65004 instead of the active routes:

```ros
/routing/filter/rule
add chain=from-as65004 rule="if (bgp-input-remote-as == 65004) {accept}"
/routing/filter/select-rule
add chain=prefer-as65004 do-where=from-as65004
/routing/bgp/connection/set [find name=peer3] \
    output.filter-select=prefer-as65004
```

`peer3` gets the routes through AS 65004. The prefixes that have no route from AS 65004 are not sent to `peer3`. The session name is the connection name with a number, here `peer3-1`:

```ros
[admin@MikroTik] > /routing/bgp/advertisements/print detail where peer=peer3-1
 peer=peer3-1 dst=192.0.2.0/24 afi=ip nexthop=172.16.0.1 origin=0
 as-path=sequence 65001 65004

 peer=peer3-1 dst=203.0.113.0/24 afi=ip nexthop=172.16.0.1 origin=0
 as-path=sequence 65001 65004
```

The output chain (`output.filter-chain`) works on the routes the select chain selected. When it rejects the selected route, BGP does not send another candidate route for that prefix.

With BGP additional paths, a select rule with `do-take` sets how many candidate routes BGP sends for each prefix. On a RouterOS peer, enable `input.add-path` to accept the additional paths. For example, send up to 2 paths for each prefix to `peer3`:

```ros
/routing/filter/select-rule
add chain=select-for-addpath do-take=2
/routing/bgp/connection/set [find name=peer3] output.add-path=ip \
    output.filter-select=select-for-addpath
```

The router has three candidate routes for 203.0.113.0/24, from `peer1`, `peer2` and an iBGP peer, and sends two of them:

```ros
[admin@MikroTik] > /routing/bgp/advertisements/print where peer=peer3-1 && dst=203.0.113.0/24
Columns: DST, PEER, AFI, NEXTHOP
DST             PEER     AFI  NEXTHOP
203.0.113.0/24  peer3-1  ip   172.16.0.1
203.0.113.0/24  peer3-1  ip   172.16.0.1
```

## Routing filter wizard

The [`/routing/filter/filter-wizard`](/docs/cli-reference/routing/filter/filter-wizard) command builds a filter rule from parameters, as an alternative to writing the rule syntax. It shows the rule it creates, adds the rule at the end of the chain and gives it the comment `added by filter-wizard`:

```ros
[admin@MikroTik] > /routing/filter/filter-wizard action=accept chain=vpn-in afi=vpnv4 set-bgp-ext-communities=rt:2:2
 Filter rule 'if (afi vpnv4) { set bgp-ext-communities rt:2:2; accept; }' added

[admin@MikroTik] > /routing/filter/rule/print where chain=vpn-in
4  ;;; added by filter-wizard
   chain=vpn-in
   rule="if (afi vpnv4) { set bgp-ext-communities rt:2:2; accept; }"
```

The wizard parameters do not always use the rule names: `afi=ip` becomes `afi ipv4`, and `dst=192.0.2.0/24` becomes `dst == 192.0.2.0/24`, an exact match, not `dst in`.

When the wizard cannot add a rule, it prints the error and logs it with the `route` and `error` topics:

```ros
[admin@MikroTik] > /routing/filter/filter-wizard action=accept chain=vpn-in afi=vpnv4 match-chain=vpn-in
 Error adding 'if (chain vpn-in && afi vpnv4) { accept; }'match with 'vpn-in' creates chain loop (6)

[admin@MikroTik] > /log/print where topics~"error" && message~"vpn-in"
 2026-12-01 08:53:54 route,error Error adding 'if (chain vpn-in && afi vpnv4) { accept; }'match with 'vpn-in' creates chain loop (6)
```
