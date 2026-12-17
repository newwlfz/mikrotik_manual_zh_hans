---
title: "路由选择与过滤"
description: "在 MikroTik RouterOS 中，路由过滤使用类似脚本的语法来匹配前缀，并根据条件修改路由距离；对于匹配器和动作，属性分为可读或可读/可写。"
tags:
  - 'routing-filtering'
  - 'route-selection'
  - 'bgp'
source: https://manual.mikrotik.com/docs/7.25/user-guides/routing-and-networking-protocols/route-selection-and-filtering
captured_at: '2026-12-12T06:33:11.813Z'
sidebar_label: "路由选择与过滤"
translated_at: "2026-12-17T09:42:25.048Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

## 路由过滤 {#route-filtering}

### 过滤语法 {#filter-syntax}

路由过滤规则使用类似脚本的语法。以下示例匹配子网 192.168.1.0/24 中前缀长度大于 24 的前缀，并将默认距离加 1。如果没有匹配项，则将默认距离减 1。

```ros
/routing/filter/rule
  add chain=myChain \
  rule="if (dst in 192.168.1.0/24 && dst-len>24) {set distance +1; accept} else {set distance -1; accept}"
```

一条过滤规则可以由多个匹配器和动作组成：

```text
if ( [matchers] ) { [actions] } else { [actions] }
```

属性有两种类型：

- 仅可读——属性值为只读，无法改写。这类属性只能由匹配器使用。
- 可读/可写——属性值既可读取也可写入。这类属性可供过滤动作和匹配器使用。

仅对于数值属性，可读属性可通过其他可读属性或带布尔运算符的常量值进行匹配。

```text
[matchers]:
[prop readable] [bool operator] [prop readable]

[actions]:
[action] [prop writeable] [value]
```

如果匹配器只有一种可能的操作，则无需使用布尔运算符。

不带布尔运算符的示例：

```text
if ( protocol connected ) { accept }
```

带布尔运算符的示例：

```text
if ( bgp-med < 30 ) { accept }
```

对于可读的标志属性，匹配器不需要布尔运算符或值。

```text
if ( ospf-dn ) { reject }
```

:::info
路由过滤链的默认操作是 `reject`。
:::

#### 只读属性 {#only-readable-properties}

| 属性 | 类型 | 描述 |
| :-- | :-- | :-- |
| ***数值属性*** |  |  |
| `dst-len` |  | 目标前缀长度 |
| `bgp-path-len` |  | BGP AS-PATH 的当前长度 |
| `bgp-input-local-as` |  | 该前缀所发送到的本地对等体的 AS 号 |
| `bgp-input-remote-as` |  | 接收该前缀的远端对等体的 AS 号 |
| `bgp-output-local-as` |  | 将要通告该前缀的对等体的 AS 号 |
| `bgp-output-remote-as` |  | 该前缀将要通告到的对等体的 AS 号 |
| `ospf-metric` |  | 当前 OSPF 度量值 |
| `ospf-tag` |  | 当前 OSPF 标记 |
| `rip-metric` |  | 当前 RIP 度量值 |
| `rip-tag` |  | 当前 RIP 标记 |
| ***标志属性*** |  |  |
| `active` |  | 指示该路由是否为活动状态 |
| `bgp-atomic-aggregate` |  |  |
| `bgp-communities-empty` |  | 指示 BGP Communities 属性是否为空 |
| `bgp-ext-communities-empty` |  | 指示 BGP Extended Communities 属性是否为空 |
| `bgp-large-communities-empty` |  | 指示 BGP Large Communities 属性是否为空 |
| `bgp-network` |  | 指示该前缀是否源自 BGP 网络 |
| `ospf-dn` |  | 指示该 OSPF 路由是否设置了 DN 位。 |
| ***前缀属性*** |  |  |
| `dst` |  | 目标 |
| `ospf-fwd` |  | 当前 OSPF 转发地址 |
| `bgp-input-local-addr` |  | 该前缀所发送到的本地对等体的 IP 地址 |
| `bgp-input-remote-addr` |  | 接收该前缀的远端对等体的 IP 地址 |
| `bgp-output-local-addr` |  | 将要通告该前缀的对等体的 IP 地址 |
| `bgp-output-remote-addr` |  | 该前缀将要通告到的对等体的 IP 地址 |
| 其他属性 |  |  |
| `afi` | `ipv4 \| ipv6 \| l2vpn \| l2vpn-cisco \| vpnv4 \| vpnv6` | 路由的地址族。 |
| `bgp-as-path` | `numeric_regexp` | AS 路径 [正则表达式匹配](#as-path-regexp-matching) |
| `bgp-as-path-slow-legacy` | `string_regexp` | **已弃用**。极慢的旧式 AS 路径匹配。该参数仅应在从旧版 ROS v6 配置迁移时作为临时匹配器使用。[了解更多>>](#as-path-regexp-matching) |
| `chain` | `chain_name` |  |
| `origin` | `string` | 匹配路由的来源实例，例如，它可以匹配从特定 OSPF 实例导入的路由：`if (origin <instance_name>) {}` |
| `ospf-type` | `ext1 \| ext2 \| inter \| intra \| nssa1 \| nssa2` | OSPF 路由的类型：<br/><ul><li>ext1 - 外部路由（Type 5 LSA），使用 type1 度量值</li><li>ext2 - 外部路由（Type 5 LSA），使用 type2 度量值</li><li>inter - 区域间路由（Type 3 LSA）</li><li>intra - 区域内路由（Type 1/2 LSA）</li><li>nssa1 - Type 7 LSA，使用 type1 度量值</li><li>nssa2 - Type 7 LSA，使用 type2 度量值</li></ul> |
| `protocol` | `bgp \| connected \| dhcp \| fantasy \| modem \| ospf \| rip \| static \| slaac \| vpn` | 导入该路由的协议类型。 |
| `rpki` | `invalid \| unknown \| valid \| unverified` | 该前缀的 [RPKI](/docs/user-guides/routing-and-networking-protocols/unicast/rpki) 验证状态 |
| `rtab` | `routing_table_name` | 导入该路由的路由表的名称 |
| `vrf` | `vrf_name` | 导入该路由的 VRF 的名称 |

#### 可写属性 {#writeable-properties}

| 属性 | 类型 | 描述 |
| :-- | :-- | :-- |
| ***数值属性*** |  |  |
| `distance` |  | 路由距离 |
| `scope` |  |  |
| `scope-target` |  | 目标作用域 |
| `bgp-weight` |  | BGP WEIGHT 属性 |
| `bgp-med` |  | BGP MED 属性仅在本路由器本地有效，同时也用于 iBGP 对等体的输出。 |
| `bgp-out-med` |  | 要发送给远端对等体的 BGP MED 属性。应在 eBGP 对等体的输出链中使用。 |
| `bgp-local-pref` |  | BGP LOCALPREF 属性 |
| `bgp-igp-metric` |  | BGP IGP METRIC |
| `bgp-path-peer-prepend` |  | 前置最后收到的远端对等体的 ASN。如果该前缀源自本路由器，则该参数在路由器的输出中不会产生任何效果，因为此时 ASN 尚不存在。<br/><br/> 如果在 BGP 输入中用作匹配器，可以过滤掉前置次数超过一定数量的前缀。例如，如果远端对等体将其 ASN 前置了 5 次，而我们希望最多允许前置 4 次，则可以使用：<code>if (bgp-path-peer-prepend &gt; 4) &#123;reject&#125;</code><br/><br/> 该参数还会覆盖从远端对等体收到的任何前置，例如，如果远端对等体将其 AS 前置了 3 次，我们可以在 BGP 输入中设置 <code>bgp-path-peer-prepend 1</code> 来移除此前置 |
| `bgp-path-prepend` |  | 前置本路由器的 ASN，应在 BGP 输出中使用。 |
| `ospf-ext-metric` |  | OSPF 外部路由度量值 |
| `ospf-ext-tag` |  | OSPF 外部路由标记 |
| `rip-ext-metric` |  | RIP 外部路由度量值 |
| `rip-ext-tag` |  | RIP 外部路由标记 |
| ***标志属性*** |  |  |
| `ospf-ext-dn` |  | 外部 OSPF 路由的 DN 位 |
| `blackhole` |  | 黑洞路由 |
| `suppress-hw-offload` |  | 是否[抑制 L3 硬件卸载](/docs/bridging-and-switching/l3-hardware-offloading#suppressing-hw-offload) |
| `use-te-nexthop` |  |  |
| ***其他属性*** |  |  |
| `gw` | `ipv4/6 address` | IPv4/IPv6 地址或接口名称。在 BGP 输出的情况下，网关可在以下情形中被调整：<br/><ul><li>是 BGP 反射器</li><li>nexthop-choice 设置为 propagate</li><li>不是 eBGP 且未设置 nexthop-choice=force-self。</li></ul> |
| `gw-ll` | `ipv6 address` | IPv6 链路本地下一跳属性。在 BGP 输出的情况下，网关可在以下情形中被调整：<br/><ul><li>是 BGP 反射器</li><li>nexthop-choice 设置为 propagate</li><li>不是 eBGP 且未设置 <code>nexthop-choice=force-self</code>。</li></ul> |
| `gw-interface` | `interface_name` | 网关的接口部分。当需要为下一跳绑定特定接口时应使用，例如（`1.2.3.4%ether1`） |
| `gw-check` | `none \| arp \| icmp \| bfd \| bfd-mh` |  |
| `pref-src` | `ipv4/6 address` |  |
| `bgp-origin` | `igp \| egp \| incomplete` |  |
| `ospf-ext-fwd` | `ipv4/6 address` | 外部 OSPF 路由的转发地址 |
| `ospf-ext-type` | `type1 \| type2` | OSPF 外部路由类型 |
| `comment` | `string` |  |
| `bgp-communities` | `inline_community_set \| community_list_name` | BGP Communities 属性定义于 [RFC 1997](https://tools.ietf.org/html/rfc1997)。每个 community 的长度为 32 位。 |
| `bgp-ext-communities` | `inline_ext_community_set \| ext_community_list_name` | BGP Extended Communities 属性定义于 <a href="https://tools.ietf.org/html/rfc4360" target="_blank" rel="noopener noreferrer">RFC 4360</a>。RouterOS 会解析 <code>site-of-origin</code>（以 <code>soo:</code> 为前缀）和 <code>route-target</code>（以 <code>rt:</code> 为前缀）扩展 community。<br/> 例如，<br/><code>set bgp-ext-communities rt:1111:2.3.4.5;</code><br/> 也可以以 64 位十六进制设置/匹配 RAW 扩展 community 值，例如，<br/><code>set bgp-ext-communities 0x.........;</code> |
| `bgp-large-communities` | `inline_large_community_set \| large_community_list_name` | BGP Large Communities 属性定义于 [RFC 8092](https://datatracker.ietf.org/doc/html/rfc8092)。适用于所有 ASN，包括 32 位 ASN。每个 community 长度为 12 字节，由 3 部分组成：`global_admin:local_part_1:local_part_2`。 |

#### 命令 {#commands}

| 命令 | 参数 | 说明 |
| :-- | :-- | :-- |
| `accept` |  | 接受匹配的前缀并停止处理该链。 |
| `reject` |  | 拒绝匹配的前缀并停止处理该链，该前缀将在内存中存储为“filtered”，并且不会成为最佳路径的候选。 |
| `return` |  | 返回父链。 |
| `jump` | `jump chain_name` | 跳转到指定链。 |
| `unset` | `unset prop_name` | 用于取消设置以下属性的值：`pref-src, bgp-med, bgp-out-med, bgp-local-pref`。 |
| `append` |  | 追加到列表或字符串的末尾。可追加以下属性值：`bgp-communities, bgp-ext-communities, bgp-large-communities, comment`。 |
| `filter` |  | 删除操作的逆操作（删除除指定值以外的所有内容）。可过滤以下属性的值：`bgp-communities, bgp-ext-communities, bgp-large-communities`。 |
| `delete` |  | 删除指定属性的值。可删除以下属性的值：`bgp-communities, bgp-ext-communities, bgp-large-communities`。 |
| `set` | `prop_writeable value` | 该命令用于为可写属性设置新值。值可来自类型匹配的其他可读属性。对于数值属性，可以在值前添加 +/-，从而按给定数量递增或递减当前属性值。例如，`set bgp-local-pref +1` 会将当前 LOCAL\_PREF 递增 1，或使用 `set distance +ospf-ext-metric` 从另一个可读的数值属性中提取值。 |
| `rpki-verify` | `rpki_group_name` | 在当前链中启用来自指定 RPKI 组的 [RPKI](/docs/user-guides/routing-and-networking-protocols/unicast/rpki) 验证。 |

#### Operators

##### 匹配运算符 {#matcher-operators}

| Operator | Description | Example |
| :-- | :-- | :-- |
| `&&` | Logical AND operator | `if (dst in 192.168.0.0/16 && dst-len in 16-32) {reject;}` |
| `\|\|` | Logical OR operator | `if (dst in 192.168.0.0/16 \|\| dst-len in 16-32) {reject;}` |
| `not` | Logical NOT operator | `if (not bgp-network) {reject; }` |

##### 数值属性运算符 {#num-prop-operators}

| 运算符 | 说明 |
| :-- | :-- |
| `in` | 如果值位于提供的数值范围内，则返回 true。数值范围可采用以下格式：`{int..int}`、`{int-int}` |
| `==` | 如果数值相等，则返回 true |
| `!=` | 如果数值不相等，则返回 true |
| `>` | 如果左侧数值大于右侧数值，则返回 true |
| `<` | 如果左侧数值小于右侧数值，则返回 true |
| `>=` | 如果左侧数值大于或等于右侧数值，则返回 true |
| `<=` | 如果左侧数值小于或等于右侧数值，则返回 true |

##### 前缀运算符 {#prefix-operators}

| 运算符 | 说明 |
| :-- | :-- |
| `in` | 如果前缀是所提供网络的子网，则返回 true。如果使用运算符匹配地址列表中的前缀（例如 `dst in list_name`），则仅匹配完全一致的前缀。 |
| `!=` | 如果前缀不等于提供的值，则返回 true |
| `==` | 如果前缀等于提供的值，则返回 true |

:::info
地址列表按设计用于匹配主机地址，这意味着它也会匹配属于地址列表中任意范围的 /32 前缀。要排除 /32 前缀使其不被通告，变通方法是使用 dst-len `if (dst in list_name && dst-len < 32) {}`
:::

##### BGP 团体操作符 {#bgp-community-operators}

| 操作符 | 说明 | 示例 |
| :-- | :-- | :-- |
| `equal` | 如果提供的团体与路由的属性值相等，则返回 true |  |
| `equal-list` | 如果提供的 `community-list` 中的团体与路由的属性值相等，则返回 true |  |
| `any` | 如果路由的属性值包含至少一个提供的团体，则返回 true |  |
| `any-list` | 如果路由的属性值包含提供的列表中的至少一个团体，则返回 true |  |
| `includes` | 如果路由的属性值包含指定的团体，则返回 true |  |
| `includes-list` | 如果路由的属性值包含指定的 `communities-list` 中的所有团体，则返回 true |  |
| `subset` | 如果路由的团体子集与列表中的团体匹配，则返回 true | `1:1,3:3` 将匹配 `1:1,2:2,3:3` |
| `subset-list` | 与 `subset` 相同，但匹配团体列表中的团体。 |  |
| `any-regexp` | 与 `any` 相同，但按正则表达式匹配 |  |
| `subset-regexp` | 与 `subset` 相同，但按正则表达式匹配 |  |

##### 字符串操作符 {#string-operators}

| 运算符 | 说明 |
| :-- | :-- |
| `find` | 检查提供的子字符串是否为属性值的一部分 |
| `regexp` | 使用正则表达式匹配属性值 |

### 删除 BGP 团体 {#deleting-bgp-communities}

路由过滤器允许使用 `delete` 命令清除 BGP 团体。`delete` 命令根据团体类型接受多个参数：

- **communities**：
  - `wk`：将匹配并删除公认团体。
  - `other`：将匹配并删除其他非公认团体。
  - `regexp`：用于匹配应删除团体的正则表达式模式。
  - `<community-list name>`：从指定的 `community-list` 中删除团体。
- **ext-communities**：
  - `rt`：将匹配并删除 **RouteTarget**。
  - `soo`：将匹配并删除 **Site-of-Origin**。
  - `other`：将匹配并删除不属于 **RT** 或 **SOO** 的其他扩展团体。
  - `regexp`：用于匹配应删除扩展团体的正则表达式模式。
  - `<community-ext-list name>`：从指定的 `community-ext-list` 中删除团体。
- **large-communities**：
  - `all`：删除所有内容。
  - `regexp`：用于匹配应删除大型团体的正则表达式模式。
  - `<community-large-list name>`：从指定的 `community-large-list` 中删除大型团体。

可以指定多个 community 类型，例如从 community-ext 列表中删除所有 SOO、其他类型的 ext community 以及特定的 RT：

```ros
/routing/filter/community-ext-list
add list=myRTList communities="rt:1.1.1.1:222"
/routing/filter/rule
add chain=myChain rule="delete bgp-ext-communities soo,other,myRTList;"
```

### AS-PATH 正则表达式匹配 {#as-path-regexp-matching}

AS 路径是自治系统号（ASN）的序列。例如，AS 路径 `123 456 789` 表示该路由源自 AS 789，并在到达目的地之前经过了 AS 456。要应用路由策略，可使用正则表达式（regexp）匹配 AS 路径中的特定 AS 号或 AS 号集合。

处理 AS 路径数据有两种常见方式：

- 将整个 AS path 转换为字符串，让 regexp 对该字符串进行操作（ROS v6 或 Cisco 风格）。
- 让 regexp 将每个 AS path 条目作为数字进行操作（ROS v7、Juniper 风格）。

第一种方法按字符匹配。第二种方法按 AS 号匹配。第二种方法比字符串匹配方式更快，且占用资源更少。

此变更要求管理员采用新的 regexp 策略。RouterOS v6 的旧 regexp 模式不能直接复制粘贴，否则可能导致语法错误或意外结果。

以这条基本的 AS path 过滤规则为例：

```ros
/routing/filter/rule
add chain=myChain rule="if (bgp-as-path .1234.) {accept}"
```

该正则表达式模式会匹配 AS 路径中间任意位置的 ASN 1234。使用旧式字符串匹配方法时，同一模式会匹配任何这样的 AS 路径：其中包含至少六个字符的 ASN，并包含子串 `1234`。等效的旧式模式为 `._1234_.`。

例如，旧式字符串模式 `1234[5-9]` 会在字符串中的任意位置匹配 12345 到 12349。因此会得到 `12345 3434` 和 `11 9123467 22` 等匹配结果。使用新式匹配器时，同一模式会匹配这样的 AS 路径：其中包含精确的 ASN 1234，后跟一个 5 到 9 的 ASN，例如 `1234 7 111` 或 `111 1234 5 222`。它不会匹配 `12345 3434`。

:::danger
在不同实现之间复制正则表达式模式可能会产生意外或危险的结果。

请勿直接从 ROS v6 或 Cisco 配置中复制正则表达式模式，它们并不直接兼容。在某些场景下，这可能导致意外甚至危险的配置。
:::

:::info
必须存在 AS-Path 参数，才能应用正则表达式匹配器。这意味着无法用正则表达式匹配不存在（空）的 AS-Path，即 `^$`。应改用 `bgp-path-len`。
:::

#### 正则表达式测试工具 {#regex-testing-tool}

RouterOS 内置了正则表达式检查工具，可帮助管理员验证正则表达式。该工具还支持 num-list 值，因此可以在将正则表达式应用于路由过滤器之前，先针对任意 AS 路径进行测试。

```ros
/routing/filter/num-list/add list=test range=100-1500

/routing/filter/test-as-path-regexp regexp="[[:test:]]5678\$" as-path="1234,5678"
```

#### 支持的运算符 {#supported-operators}

| 运算符 | 说明 | 示例 | 示例说明 | 匹配结果 |
| :-- | :-- | :-- | :-- | :-- |
| `^` | 表示路径的开头 | `^1234` | 将匹配以 ASN 1234 开头的 AS 路径 |  |
| `$` | 表示路径的结尾 | `1234$` | 将匹配起源 ASN 为 1234 的 AS 路径 |  |
| `*` | 所列 ASN 出现零次或多次 | `^1234*$` | 将匹配空 AS 路径，或 ASN 1234 可能出现多次也可能不出现的 AS 路径 | <strong>匹配：</strong><br/> 1234 <br/> 1234 1234 1234 <br/> 空路径 <br/><strong>不匹配：</strong><br/> 1234 5678 |
| `+` | 所列 ASN 出现一次或多次 | `1234+` | 将匹配 ASN 1234 至少出现一次的 AS 路径 | <strong>匹配：</strong><br/> 1234 <br/> 3 1234 6 <br/><strong>不匹配：</strong><br/> 12345 678 |
| `?` | 所列 ASN 出现零次或一次 | `^1234? 5678` | 将匹配以 ASN 1234 开头（出现一次）或不以 ASN 1234 开头的 AS 路径 | <strong>匹配</strong>： <br/> 5678 <br/> 1234 5678 <br/><strong>不匹配：</strong><br/> 1234 1234 5678 <br/> 12345 5678 |
| `.` | 任意 ASN 出现一次 | `^.$` | 将匹配长度为 1 的任意 AS 路径。 | <strong>匹配：</strong><br/> 12345 <br/> 45678 <br/><strong>不匹配：</strong><br/> 1234 5678 |
| `\|` | 匹配两侧两个 ASN 中的任意一个 | `^(1234\|5678)` | 将匹配以 ASN 1234 或 5678 开头的 AS 路径 | <strong>匹配</strong>： <br/> 1234 <br/> 5678 <br/> 1234 5678 <br/><strong>不匹配：</strong><br/> 91011 |
| <code>[ ]</code><br/><code>[^ ]</code> | 表示 AS 编号集合，必须匹配其中的一个 AS 编号。<br/> 在左方括号后使用 ^ 可对集合取反。<br/> 还可以通过 [[:numset_name:]] 引用 <a href="#community-and-num-lists">num-list</a> 中预定义的 num-list。 | `^[1234 5678 1-100]` | 将匹配起始 ASN 为 1234、5678 或 1 到 100 范围内任意值的 AS 路径 | <strong>匹配：</strong><br/> 1234 <br/> 99 <br/> 5678 <br/><strong>不匹配：</strong><br/> 101 |
| `()` | 用于匹配的正则表达式项分组 | `^(1234$\|5678)` | 将匹配以 1234 开头并以 1234 结尾的 AS 路径，或以 5678 开头的 AS 路径 | <strong>匹配：</strong><br/> 1234 <br/> 5678 9999 <br/><strong>不匹配：</strong><br/> 1234 5678 |

:::warning
不支持重复范围 {}。
:::

### 团体与数字列表 {#community-and-num-lists}

常用数字列表可在 `/routing/filter/num-list` 菜单中配置。这些数字列表可用于过滤规则，以简化过滤器配置过程。

以类似方式，还可以定义团体、扩展团体和大团体列表。团体集合可用于匹配、追加和设置。

例如，从列表中匹配 communities 并清除该属性：

```ros
/routing/filter/community-list
add communities=111:222 list=myCommunityList

/routing/filter/rule
add chain=myChain rule="if (bgp-communities equal-list myCommunityList) {delete bgp-communities wk,other; accept;}"
```

## 路由选择 {#route-selection}

路由选择规则控制如何从可用候选路由中选择输出路由。默认情况下，如果未设置任何选择规则，输出会选择最佳路由。

下表显示了两条候选路由和一条最佳路由。默认情况下，当 BGP 选择要发送的路由时，会选择活跃路由。

```text
[admin@4] /routing/route> print where dst-address=1.0.0.0/24
Flags: A - ACTIVE; b, y - COPY
Columns: DST-ADDRESS, GATEWAY, AFI, DISTANCE, SCOPE, TARGET-SCOPE, IMMEDIATE-GW
   DST-ADDRESS  GATEWAY         AFI  DISTANCE  SCOPE  TARGET-SCOPE  IMMEDIATE-GW
 b 1.0.0.0/24   10.155.101.217  ip4        19     40            30  10.155.109.254%ether1
Ab 1.0.0.0/24   10.155.101.232  ip4        20     40            30  10.155.109.254%ether1
 b 1.0.0.0/24   10.155.101.231  ip4        20     40            30  10.155.109.254%ether1
```

如果需要为未激活的路由设置优先级，请使用选择规则。

RouterOS 中的选择规则在 `/routing/filter/select-rule` 菜单中配置。

选择规则也可以调用路由过滤器，从而按过滤器规则选择路由。例如，要模拟默认的输出选择，请使用以下规则集：

```ros
/routing/filter/rule
add chain=get_active rule="if (active) {accept}"

/routing/filter/select-rule
add chain=my_select_chain do-where=get_active
```

选择规则还可用于限制为 BGP Add-path 选择多少条额外路径，例如最多 3 条路径：

```ros
/routing/filter/select-rule add chain=select-for-addpath do-take=3
```

## 路由过滤向导 {#routing-filter-wizard}

由于使用类似脚本的语法编写过滤规则较为复杂，因此引入了路由过滤向导，用于生成采用类似 ROSv6 语法的过滤规则。

快速演示：

```routeros
[admin@CCR2004_2XS_111] /routing/filter> filter-wizard <tab>
action        dst                   ospf-type         scope-target      set-gw-check                use-te-nexthop
afi           dst-len               protocol          set-bgp-...       set-scope
bgp-...       gateway               routing-table     set-blackhole     set-scope-target
blackhole     jump-target-chain     rpki              set-comment       set-suppress-hw-offload
chain         match-chain           rpki-verify       set-distance      set-use-te-nexthop
distance      ospf-metric           scope             set-gateway       suppress-hw-offload

[admin@CCR2004_2XS_111] /routing/filter> filter-wizard action=accept chain=vpn-in afi=vpnv4 set-bgp-ext-communities=rt:2:2
  result: Filter rule 'if (afi vpnv4) { set bgp-ext-communities rt:2:2; accept; }' added

[admin@CCR2004_2XS_111] /routing/filter> /routing/filter/rule/print
Flags: X - disabled, I - inactive
 0   ;;; added by filter-wizard
     chain=vpn-in rule="if (afi vpnv4) { set bgp-ext-communities rt:2:2; accept; }"
```

过滤向导会将规则添加到列表末尾，并为其添加注释 `added by filter-wizard`。

当尝试添加含不可接受值的过滤器时，返回的错误会打印在 CLI 中，并以 `route,error` 主题记录到系统日志。

```routeros
[admin@CCR2004_2XS_111] /routing/filter> filter-wizard action=accept chain=vpn-in afi=vpnv4 match-chain=vpn-in
  result: Error adding 'if (chain vpn-in && afi vpnv4) { accept; }'match with 'vpn-in' creates chain loop (6)

[admin@CCR2004_2XS_111] /routing/filter> /log/print
 2025-05-19 13:05:15 route,error Error adding 'if (chain vpn-in && afi vpnv4) { accept; }'match with 'vpn-in' creates chain loop (6)

```
