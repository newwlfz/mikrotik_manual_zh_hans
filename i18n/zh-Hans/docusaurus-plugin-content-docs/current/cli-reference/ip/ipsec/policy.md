---
sidebar_key: "cli-reference/ip/ipsec/policy"
title: "policy"
source: https://manual.mikrotik.com/docs/cli-reference/ip/ipsec/policy
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/ipsec/policy 
**类型：** Directory

:::info
策略顺序很重要。其工作方式类似于防火墙过滤器：策略从上到下执行（priority 参数已被移除）。

在隧道模式下，所有数据包都会进行 IPIP 封装，其新的 IP 头中的 src-address 和 dst-address 会被设置为该策略的 sa-src-address 和 sa-dst-address 值。如果不使用隧道模式（即使用传输模式），则只有源地址和目的地址分别与 sa-src-address 和 sa-dst-address 相同的数据包才能由该策略处理。传输模式只能处理由 IPsec 对等体（即建立了安全关联的主机）发起并以其为目的地的数据包。要加密网络之间（或网络与主机之间）的流量，必须使用隧道模式。
:::

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="T" typ="template">该项是否为用于分配给动态对等体的模板。</ArgTableRow>
<ArgTableRow arg="B" typ="backup">该项是否包含在备份中。</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">该项是否已禁用。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">该项是否为动态创建。</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">策略是否无效——可能的原因是存在具有相同 src-address 和 dst-address 的重复策略。</ArgTableRow>
<ArgTableRow arg="A" typ="active">该项当前是否处于活动状态。</ArgTableRow>
<ArgTableRow arg="*" typ="default">是否为默认项。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="peer" typ="multi { array-id, peer: enum
 }">应用策略的对等体名称。</ArgTableRow>
<ArgTableRow arg="tunnel" typ="bool">是否使用隧道模式。</ArgTableRow>
<ArgTableRow arg="group" typ="enum">策略组名称。</ArgTableRow>
<ArgTableRow arg="src-address" typ="alt { prefix6: ip6Prefix
, prefix4: ipPrefix
 }">数据包中要匹配的源地址或网络。使用隧道模式（`tunnel=yes`）或模板（`template=yes`）时适用。</ArgTableRow>
<ArgTableRow arg="src-port" typ="num">源端口。</ArgTableRow>
<ArgTableRow arg="dst-address" typ="alt { prefix6: ip6Prefix
, prefix4: ipPrefix
 }">数据包中要匹配的目标地址或网络。使用隧道模式（`tunnel=yes`）或模板（`template=yes`）时适用。</ArgTableRow>
<ArgTableRow arg="dst-port" typ="num">目标端口。</ArgTableRow>
<ArgTableRow arg="protocol" typ="enum (all) { all:255 }">IP 协议号或协议名称。</ArgTableRow>
<ArgTableRow arg="action" typ="enum (encrypt | discard | none) { encrypt:2, discard:0, none:1 }">
对匹配流量执行的操作。
- `none` - 原样转发数据包。
- `discard` - 丢弃数据包。
- `encrypt` - 应用此策略及其 SA 中指定的转换。
</ArgTableRow>
<ArgTableRow arg="level" typ="enum (require | use | unique) { require:2, use:1, unique:3 }">
指定当找不到此策略的某些 SA 时执行的操作：
- `use` - 跳过此转换，不丢弃数据包，也不从 IKE 守护进程获取 SA；
- `require` - 丢弃数据包并获取 SA；
- `unique` - 丢弃数据包并获取仅与此特定策略配合使用的唯一 SA。该选项用于多个客户端可位于同一公网 IP 地址之后的场景（位于 NAT 之后的客户端）。
</ArgTableRow>
<ArgTableRow arg="ipsec-protocols" typ="enum (ah | esp) { ah:1, esp:2 }">指定要对匹配流量应用的身份验证标头与封装安全载荷协议的组合。</ArgTableRow>
<ArgTableRow arg="sa-src-address" typ="alt { ipv6: ip6Addr
, ip: ipAddr
 }">端点地址</ArgTableRow>
<ArgTableRow arg="sa-dst-address" typ="alt { ipv6: ip6Addr
, ip: ipAddr
 }">端点地址</ArgTableRow>
<ArgTableRow arg="proposal" typ="enum">提议模板名称。</ArgTableRow>
<ArgTableRow arg="template" typ="bool">该策略是否为模板。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="active-interface" typ="iface_enum">用于建立 SA 的接口。</ArgTableRow>
<ArgTableRow arg="ph2-count" typ="num">阶段 2 交换的次数。</ArgTableRow>
<ArgTableRow arg="ph2-state" typ="enum (spawning | starting | ready-to-send | getspi-sent | getspi-done | msg1-sent | ready-to-establish | commiting | adding-sa | established | expired | no-phase2) { spawning:0, starting:1, ready-to-send:2, getspi-sent:3, getspi-done:4, msg1-sent:5, ready-to-establish:6, commiting:7, adding-sa:8, established:9, expired:10, no-phase2:11 }">当前阶段 2 状态。</ArgTableRow>
</ArgTable>
