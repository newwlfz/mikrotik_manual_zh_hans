---
sidebar_key: "cli-reference/routing/filter/select-rule"
sidebar_position: 8
title: "select-rule"
source: https://manual.mikrotik.com/docs/cli-reference/routing/filter/select-rule
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/filter/select-rule
**类型：** 目录

选择规则决定 BGP 向对等体发送哪些候选路由。将 BGP 连接的选择链设置为 `output.filter-select`。若未设置选择链，BGP 会为每个前缀发送最优路由。请参阅[路由选择与过滤](../../../user-guides/routing-and-networking-protocols/route-selection-and-filtering.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">invalid</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="chain" typ="enum" unset="1" mandatory="1">选择链的名称。</ArgTableRow>
<ArgTableRow arg="do-where" typ="enum" unset="1">路由过滤链。规则选择该链接受的路由。当选择链未为某个前缀选择任何路由时，BGP 不会将该前缀发送给对等体。</ArgTableRow>
<ArgTableRow arg="do-group-num" typ="super { prop: enum (distance | scope | target-scope | dst-len | bgp-weight | bgp-med | bgp-out-med | bgp-local-pref | bgp-path-len | bgp-path-prepend | bgp-path-peer-prepend | bgp-input-local-as | bgp-input-remote-as | bgp-output-local-as | bgp-output-remote-as | ospf-metric | ospf-tag | ospf-ext-metric | ospf-ext-tag | rip-metric | rip-tag | rip-ext-metric | rip-ext-tag)
, [chain] >enum
 }" unset="1"></ArgTableRow>
<ArgTableRow arg="do-group-prfx" typ="super { prop: enum (dst | gw | pref-src | ospf-fwd | ospf-fwd | bgp-input-local-addr | bgp-input-remote-addr | bgp-output-local-addr | bgp-output-remote-addr)
, [chain] >enum
 }" unset="1"></ArgTableRow>
<ArgTableRow arg="do-select-num" typ="super { prop: enum (distance | scope | target-scope | dst-len | bgp-weight | bgp-med | bgp-out-med | bgp-local-pref | bgp-path-len | bgp-path-prepend | bgp-path-peer-prepend | bgp-input-local-as | bgp-input-remote-as | bgp-output-local-as | bgp-output-remote-as | ospf-metric | ospf-tag | ospf-ext-metric | ospf-ext-tag | rip-metric | rip-tag | rip-ext-metric | rip-ext-tag)
, [compare] >enum (largest-none-best | largest-none-worst | smallest-none-best | smallest-none-worst)
 }" unset="1"></ArgTableRow>
<ArgTableRow arg="do-select-prfx" typ="super { prop: enum (dst | gw | pref-src | ospf-fwd | ospf-fwd | bgp-input-local-addr | bgp-input-remote-addr | bgp-output-local-addr | bgp-output-remote-addr)
, [compare] >enum (largest-none-best | largest-none-worst | smallest-none-best | smallest-none-worst)
 }" unset="1"></ArgTableRow>
<ArgTableRow arg="do-take" typ="num">每个前缀可选择的最大路由数。使用 BGP additional paths（`output.add-path`）时，BGP 会为每个前缀最多发送该数量的候选路由。未配置选择链时，仅发送最佳路由。</ArgTableRow>
<ArgTableRow arg="do-jump" typ="enum"></ArgTableRow>
</ArgTable>
