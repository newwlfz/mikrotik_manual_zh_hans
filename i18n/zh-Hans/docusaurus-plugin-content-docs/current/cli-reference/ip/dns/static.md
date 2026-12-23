---
sidebar_key: "cli-reference/ip/dns/static"
sidebar_position: 4
title: "static"
source: https://manual.mikrotik.com/docs/cli-reference/ip/dns/static
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/dns/static 
**类型：** Directory

静态 DNS 条目。路由器自行应答针对这些名称的查询，无需询问上游服务器，并且这些条目也应用于上游 CNAME 应答的目标。对于带有静态条目的名称，其他记录类型的查询会发往上游服务器，路由器再转发其应答；当上游服务器没有该记录时，路由器返回 NOERROR 且不含任何记录。每个名称和记录类型使用一个条目。同名同类型的条目会被接受，其地址会一并返回，但为保证配置可预期，建议只保留一个。重叠的条目（例如 `match-subdomain=yes` 的条目与其下级名称的条目）没有先后顺序：列表顺序并不决定由哪个条目应答。由 DHCP 或邻居发现创建的动态条目，对每个名称和类型只创建一个条目，并跳过后续的重复项。请参阅 DHCP Server 和邻居发现的相关文档。示例请参阅 [DNS](/docs/network-management)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="D" typ="dynamic">该条目由另一服务添加，而非用户添加。</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">该条目已禁用，路由器会忽略它。新条目处于启用状态。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">条目的域名。路由器在匹配前会将查询名称转换为小写，因此匹配不区分大小写。</ArgTableRow>
<ArgTableRow arg="regexp" typ="string">用于匹配查询名称的正则表达式，替代 `name`。路由器会将其与小写形式的名称进行匹配，因此请使用小写编写该表达式：包含大写字母的表达式永远不会匹配。路由器不会为正则表达式条目创建 PTR 记录。不要让正则表达式与同一名称的其他条目重叠：列表顺序并不决定多个匹配条目中哪一个作出应答。在命令行中，反斜杠写为 `\\`，`$` 写为 `\$`；例如，`regexp="^host[0-9]+\\.example\\.com\$"` 存储为 `^host[0-9]+\.example\.com$`。使用 `print` 检查存储的值。</ArgTableRow>
<ArgTableRow arg="type" typ="enum (NXDOMAIN | A | NS | CNAME | MX | TXT | AAAA | SRV | FWD) { NXDOMAIN:65281, A:1, NS:2, CNAME:5, MX:15, TXT:16, AAAA:28, SRV:33, FWD:65280 }">
条目类型。
- `A`（默认）- `address` 中的 IPv4 地址。
- `AAAA` - `address` 中的 IPv6 地址。
- `CNAME` - `cname` 中名称的别名。路由器会返回 CNAME 记录以及目标记录，这些记录来自静态条目或上游。
- `FWD` - 将名称查询转发到 `forward-to` 中的服务器，而不是转发到上游服务器。
- `MX` - `mx-exchange` 中的邮件服务器，并配合 `mx-preference` 使用。
- `NS` - `ns` 中的名称服务器。
- `NXDOMAIN` - 对所有记录类型都返回 NXDOMAIN（名称不存在）。
- `SRV` - `srv-target`、`srv-port`、`srv-priority` 和 `srv-weight` 中的服务位置。
- `TXT` - `text` 中的文本。
</ArgTableRow>
<ArgTableRow arg="forward-to" typ="alt { forwarder: enum
, ip: ipAddr
, ipv6: ip6Addr
, host: string
 }">路由器将 `FWD` 条目的查询转发到哪里：可以填服务器的 IPv4 或 IPv6 地址，也可以填服务器的 DNS 名称，或 [`/ip/dns/forwarders`](/docs/cli-reference/ip/dns/forwarders) 中某个转发器的名称。如果未指定 `forward-to`，查询会转发到常规服务器（`servers`、`dynamic-servers` 或 DoH 服务器），且该名称不受 adlists 影响。如果服务器在 `query-total-timeout` 内没有应答，客户端会收到 SERVFAIL 应答。</ArgTableRow>
<ArgTableRow arg="address" typ="alt { ip: ipAddr
, ipv6: ip6Addr
 }">`A` 条目的 IPv4 地址，或 `AAAA` 条目的 IPv6 地址。对于带有 `name` 的条目，路由器还会应答该地址的反向（PTR）查询。</ArgTableRow>
<ArgTableRow arg="mx-preference" typ="num">`MX` 条目中邮件服务器的优先级；值越小，优先级越高。</ArgTableRow>
<ArgTableRow arg="mx-exchange" typ="string">`MX` 条目的邮件服务器主机名。</ArgTableRow>
<ArgTableRow arg="cname" typ="string">`CNAME` 条目的目标名称。</ArgTableRow>
<ArgTableRow arg="text" typ="string">`TXT` 条目的文本。</ArgTableRow>
<ArgTableRow arg="ns" typ="string">`NS` 条目的名称服务器主机名。</ArgTableRow>
<ArgTableRow arg="srv-priority" typ="num">`SRV` 条目的优先级；值越小越优先。</ArgTableRow>
<ArgTableRow arg="srv-weight" typ="num">`SRV` 条目在具有相同优先级的条目中的权重。</ArgTableRow>
<ArgTableRow arg="srv-port" typ="num">`SRV` 条目的服务的 TCP 或 UDP 端口。</ArgTableRow>
<ArgTableRow arg="srv-target" typ="string">提供 `SRV` 条目所对应服务的主机名。</ArgTableRow>
<ArgTableRow arg="ttl" typ="time">该条目的应答中的生存时间。 [`/ip/dns`](/docs/cli-reference/ip/dns/docs/cli-reference/ip/dns) 中的 `cache-max-ttl` 不会缩短该时间。默认值：1d。</ArgTableRow>
<ArgTableRow arg="match-subdomain" typ="bool">该条目是否还匹配 `name` 下任意深度的所有名称。使用 `yes` 时，针对 `example.com` 的条目也会应答 `www.example.com` 和 `a.b.example.com`。默认值：no。</ArgTableRow>
<ArgTableRow arg="address-list" typ="string">防火墙地址列表，路由器将应答的地址作为动态条目添加到此列表中，注释为 `created for <name>.`。对于 `FWD` 条目，这些是上游应答中的地址。当应答的 TTL 和 [`/ip/dns`](/docs/cli-reference/ip/dns/docs/cli-reference/ip/dns) 中的 `address-list-extra-time` 均到期后，路由器会移除该条目。</ArgTableRow>
</ArgTable>
