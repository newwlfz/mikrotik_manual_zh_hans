---
sidebar_key: "cli-reference/routing/filter/filter-wizard"
sidebar_position: 5
title: "filter-wizard"
source: https://manual.mikrotik.com/docs/cli-reference/routing/filter/filter-wizard
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## routing/filter/filter-wizard 
**类型：** Command

根据参数构建路由过滤规则，并以注释 `added by filter-wizard` 将其添加到链的末尾。该命令会打印它添加的规则，或打印错误，错误还会以 `route` 和 `error` 主题记录到日志中。值前面的 `!` 会对匹配条件取反，例如 `dst=!192.0.2.0/24` 得到 `dst != 192.0.2.0/24`。请参阅[路由选择与过滤](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="chain" typ="enum">添加规则的链。</ArgTableRow>
<ArgTableRow arg="dst" typ="super { !
, dst: alt { dst-list: enum
, dst: address (flags=46/+)
 }
 }" unset="1">匹配精确的目标前缀：`dst=192.0.2.0/24` 对应 `dst == 192.0.2.0/24`。</ArgTableRow>
<ArgTableRow arg="dst-len" typ="super { !
, dst-len: range [ .. 128]
 }" unset="1">目标前缀长度或范围：`dst-len=24-32` 对应 `dst-len in 24-32`。</ArgTableRow>
<ArgTableRow arg="gateway" typ="super { !
, dst: alt { dst-list: enum
, dst: address (flags=46/+)
 }
 }" unset="1">路由的网关（`gw ==`）。</ArgTableRow>
<ArgTableRow arg="match-chain" typ="super { !
, chain: enum
 }" unset="1">将链作为匹配器运行（`chain <name>`）。当该链接受路由时，匹配器为真。</ArgTableRow>
<ArgTableRow arg="routing-table" typ="super { !
, table: enum
 }" unset="1">路由所属路由表的名称（`rtab`）。</ArgTableRow>
<ArgTableRow arg="afi" typ="super { !
, afi: ubit (ip, ipv6, l2vpn, vpnv4, vpnv6, l2vpn-cisco)
 }" unset="1">路由的地址族。`ip` 表示 `afi ipv4`。多个值以逗号分隔时，匹配其中任意一个。</ArgTableRow>
<ArgTableRow arg="protocol" typ="super { !
, protocol: ubit (connected, static, rip, ospf, isis, bgp, vpn, dhcp, fantasy, modem, slaac, bgp-mpls-vpn)
 }" unset="1">路由来自的协议，例如 `bgp` 或 `bgp-mpls-vpn`。</ArgTableRow>
<ArgTableRow arg="bgp-atomic-aggregate" typ="bool">匹配带有 BGP ATOMIC_AGGREGATE 属性的路由。</ArgTableRow>
<ArgTableRow arg="bgp-local-origin" typ="bool">匹配本路由器从 BGP `output.network` 列表（`bgp-network`）发起的路由。</ArgTableRow>
<ArgTableRow arg="suppress-hw-offload" typ="bool" syscap="crs_prestera"></ArgTableRow>
<ArgTableRow arg="use-te-nexthop" typ="bool">匹配 `use-te-nexthop` 标志。</ArgTableRow>
<ArgTableRow arg="blackhole" typ="bool">匹配 blackhole 路由。</ArgTableRow>
<ArgTableRow arg="ospf-type" typ="super { !
, ospf-type: enum (intra | inter | ext1 | ext2 | nssa1 | nssa2) { intra:0, inter:1, ext1:2, ext2:3, nssa1:7, nssa2:8 }
 }" unset="1">OSPF 路由的类型：`ext1`、`ext2`、`inter`、`intra`、`nssa1` 或 `nssa2`。</ArgTableRow>
<ArgTableRow arg="rpki" typ="super { !
, rpki-type: enum (unknown | valid | invalid)
 }" unset="1">前缀的 RPKI 验证状态：`invalid`、`unknown` 或 `valid`。</ArgTableRow>
<ArgTableRow arg="bgp-origin" typ="super { !
, bgp-origin: ubit (igp, egp, incomplete)
 }" unset="1">BGP ORIGIN 属性：`igp`、`egp` 或 `incomplete`。</ArgTableRow>
<ArgTableRow arg="bgp-as-path" typ="string">用于匹配 BGP AS 路径的正则表达式，语法与过滤规则的 `bgp-as-path` 匹配器相同。</ArgTableRow>
<ArgTableRow arg="bgp-communities-match" typ="super { !
, match: enum (any | any-list | equal | equal-list | includes | includes-list | subset | subset-list)
 }" unset="1">与 `bgp-communities` 一起使用的团体操作符，例如 `any`：`bgp-communities-match=any bgp-communities=65002:100` 会得到 `bgp-communities any 65002:100`。</ArgTableRow>
<ArgTableRow arg="bgp-communities" typ="object" unset="1">使用 `bgp-communities-match` 的操作符匹配团体。</ArgTableRow>
<ArgTableRow arg="bgp-communities-list-name" typ="enum" unset="1"></ArgTableRow>
<ArgTableRow arg="bgp-ext-communities-match" typ="super { !
, match: enum (any | any-list | equal | equal-list | includes | includes-list | subset | subset-list)
 }" unset="1">与 `bgp-ext-communities` 一起使用的团体操作符。</ArgTableRow>
<ArgTableRow arg="bgp-ext-communities" typ="object" unset="1">使用 `bgp-ext-communities-match` 的操作符匹配扩展团体。</ArgTableRow>
<ArgTableRow arg="bgp-ext-communities-list-name" typ="enum" unset="1"></ArgTableRow>
<ArgTableRow arg="bgp-large-communities-match" typ="super { !
, match: enum (any | any-list | equal | equal-list | includes | includes-list | subset | subset-list)
 }" unset="1">与 `bgp-large-communities` 一起使用的团体操作符。</ArgTableRow>
<ArgTableRow arg="bgp-large-communities" typ="object" unset="1">使用 `bgp-large-communities-match` 的操作符进行匹配的大型团体。</ArgTableRow>
<ArgTableRow arg="bgp-large-communities-list-name" typ="enum" unset="1"></ArgTableRow>
<ArgTableRow arg="distance" typ="super { !
, value: alt { num-list: enum
, range: range [ .. 255]
 }
 }" unset="1">路由距离，为一个数字或一个范围：`distance=10-20` 表示 `distance in 10-20`。</ArgTableRow>
<ArgTableRow arg="scope" typ="super { !
, value: alt { num-list: enum
, range: range [ .. 255]
 }
 }" unset="1">路由作用域。</ArgTableRow>
<ArgTableRow arg="scope-target" typ="super { !
, value: alt { num-list: enum
, range: range [ .. 255]
 }
 }" unset="1">路由的目标范围。</ArgTableRow>
<ArgTableRow arg="bgp-weight" typ="super { !
, value: alt { num-list: enum
, range: range [ .. 65535]
 }
 }" unset="1">BGP 权重。</ArgTableRow>
<ArgTableRow arg="bgp-local-pref" typ="super { !
, value: alt { num-list: enum
, range: range
 }
 }" unset="1">BGP LOCAL_PREF.</ArgTableRow>
<ArgTableRow arg="bgp-med" typ="super { !
, value: alt { num-list: enum
, range: range
 }
 }" unset="1">该路由器上路由的 BGP MED。</ArgTableRow>
<ArgTableRow arg="bgp-out-med" typ="super { !
, value: alt { num-list: enum
, range: range
 }
 }" unset="1">发送给对端的 BGP MED。</ArgTableRow>
<ArgTableRow arg="bgp-as-path-length" typ="super { !
, value: alt { num-list: enum
, range: range
 }
 }" unset="1">AS 路径的长度（`bgp-path-len`）。</ArgTableRow>
<ArgTableRow arg="ospf-metric" typ="super { !
, value: alt { num-list: enum
, range: range
 }
 }" unset="1">路由的 OSPF 度量值。</ArgTableRow>
<ArgTableRow arg="set-distance" typ="alt { num-props: enum (distance | scope | target-scope | dst-len | bgp-weight | bgp-med | bgp-out-med | bgp-local-pref | bgp-path-len | bgp-path-prepend | bgp-path-peer-prepend | bgp-input-local-as | bgp-input-remote-as | bgp-output-local-as | bgp-output-remote-as | ospf-metric | ospf-tag | ospf-ext-metric | ospf-ext-tag | rip-metric | rip-tag | rip-ext-metric | rip-ext-tag)
, val: num [1 .. 255]
, value: composite { inc: [ enum ( | add | sub)]
, val: num [1 .. 255]
 }
 }" unset="1">设置路由的距离。</ArgTableRow>
<ArgTableRow arg="set-scope" typ="alt { num-props: enum (distance | scope | target-scope | dst-len | bgp-weight | bgp-med | bgp-out-med | bgp-local-pref | bgp-path-len | bgp-path-prepend | bgp-path-peer-prepend | bgp-input-local-as | bgp-input-remote-as | bgp-output-local-as | bgp-output-remote-as | ospf-metric | ospf-tag | ospf-ext-metric | ospf-ext-tag | rip-metric | rip-tag | rip-ext-metric | rip-ext-tag)
, val: num [1 .. 255]
, value: composite { inc: enum ( | add | sub)
, val: num [1 .. 255]
 }
 }">设置路由的作用域。</ArgTableRow>
<ArgTableRow arg="set-scope-target" typ="alt { num-props: enum (distance | scope | target-scope | dst-len | bgp-weight | bgp-med | bgp-out-med | bgp-local-pref | bgp-path-len | bgp-path-prepend | bgp-path-peer-prepend | bgp-input-local-as | bgp-input-remote-as | bgp-output-local-as | bgp-output-remote-as | ospf-metric | ospf-tag | ospf-ext-metric | ospf-ext-tag | rip-metric | rip-tag | rip-ext-metric | rip-ext-tag)
, val: num [1 .. 255]
, value: composite { inc: enum ( | add | sub)
, val: num [1 .. 255]
 }
 }">设置路由的目标范围。</ArgTableRow>
<ArgTableRow arg="set-bgp-weight" typ="alt { num-props: enum (distance | scope | target-scope | dst-len | bgp-weight | bgp-med | bgp-out-med | bgp-local-pref | bgp-path-len | bgp-path-prepend | bgp-path-peer-prepend | bgp-input-local-as | bgp-input-remote-as | bgp-output-local-as | bgp-output-remote-as | ospf-metric | ospf-tag | ospf-ext-metric | ospf-ext-tag | rip-metric | rip-tag | rip-ext-metric | rip-ext-tag)
, val: num [ .. 65535]
, value: composite { inc: enum ( | add | sub)
, val: num [ .. 65535]
 }
 }">设置 BGP 权重。</ArgTableRow>
<ArgTableRow arg="set-bgp-local-pref" typ="alt { num-props: enum (distance | scope | target-scope | dst-len | bgp-weight | bgp-med | bgp-out-med | bgp-local-pref | bgp-path-len | bgp-path-prepend | bgp-path-peer-prepend | bgp-input-local-as | bgp-input-remote-as | bgp-output-local-as | bgp-output-remote-as | ospf-metric | ospf-tag | ospf-ext-metric | ospf-ext-tag | rip-metric | rip-tag | rip-ext-metric | rip-ext-tag)
, val: num
, value: composite { inc: enum ( | add | sub)
, val: num
 }
 }">设置 BGP LOCAL_PREF。</ArgTableRow>
<ArgTableRow arg="set-bgp-med" typ="alt { num-props: enum (distance | scope | target-scope | dst-len | bgp-weight | bgp-med | bgp-out-med | bgp-local-pref | bgp-path-len | bgp-path-prepend | bgp-path-peer-prepend | bgp-input-local-as | bgp-input-remote-as | bgp-output-local-as | bgp-output-remote-as | ospf-metric | ospf-tag | ospf-ext-metric | ospf-ext-tag | rip-metric | rip-tag | rip-ext-metric | rip-ext-tag)
, val: num
, value: composite { inc: enum ( | add | sub)
, val: num
 }
 }">设置此路由器上路由的 BGP MED（`set bgp-med`）。路由器将其发送给 iBGP 对等体。</ArgTableRow>
<ArgTableRow arg="set-bgp-out-med" typ="alt { num-props: enum (distance | scope | target-scope | dst-len | bgp-weight | bgp-med | bgp-out-med | bgp-local-pref | bgp-path-len | bgp-path-prepend | bgp-path-peer-prepend | bgp-input-local-as | bgp-input-remote-as | bgp-output-local-as | bgp-output-remote-as | ospf-metric | ospf-tag | ospf-ext-metric | ospf-ext-tag | rip-metric | rip-tag | rip-ext-metric | rip-ext-tag)
, val: num
, value: composite { inc: enum ( | add | sub)
, val: num
 }
 }">设置发送到 eBGP 对等体的 BGP MED（`set bgp-out-med`）。</ArgTableRow>
<ArgTableRow arg="set-suppress-hw-offload" typ="bool" syscap="crs_prestera"></ArgTableRow>
<ArgTableRow arg="set-use-te-nexthop" typ="bool">设置 `use-te-nexthop` 标志。</ArgTableRow>
<ArgTableRow arg="set-blackhole" typ="bool">将路由设为黑洞路由。</ArgTableRow>
<ArgTableRow arg="set-gw-check" typ="enum (none | arp | ping | bfd)">设置网关检查</ArgTableRow>
<ArgTableRow arg="set-gateway" typ="address (flags=46)">设置路由的网关（`set gw`）。</ArgTableRow>
<ArgTableRow arg="set-comment" typ="string">设置路由的注释。</ArgTableRow>
<ArgTableRow arg="set-bgp-communities" typ="object">设置 BGP Communities 属性。</ArgTableRow>
<ArgTableRow arg="set-bgp-communities-list" typ="enum" unset="1">将 BGP Communities 属性设置为 `community-list` 中的团体。</ArgTableRow>
<ArgTableRow arg="set-bgp-ext-communities" typ="object">设置 BGP Extended Communities 属性，例如 `rt:65002:10`。</ArgTableRow>
<ArgTableRow arg="set-bgp-large-communities" typ="object"></ArgTableRow>
<ArgTableRow arg="action" typ="enum (accept | reject | jump | return)" unset="1">
规则末尾执行的操作：
- `accept` - 接受路由。
- `reject` - 拒绝路由。
- `jump` - 运行 `jump-target-chain` 的链。
- `return` - 返回到调用链。
</ArgTableRow>
<ArgTableRow arg="jump-target-chain" typ="enum" unset="1">由 `action=jump` 运行的链。</ArgTableRow>
<ArgTableRow arg="rpki-verify" typ="enum" unset="1">在当前链中启用来自指定 RPKI 组的 RPKI 验证</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="result" typ="string">向导添加的规则，或错误。</ArgTableRow>
</ArgTable>
