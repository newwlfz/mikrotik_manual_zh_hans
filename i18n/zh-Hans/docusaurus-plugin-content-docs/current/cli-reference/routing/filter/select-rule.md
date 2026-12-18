---
sidebar_key: "cli-reference/routing/filter/select-rule"
sidebar_position: 8
title: "select-rule"
source: https://manual.mikrotik.com/docs/cli-reference/routing/filter/select-rule
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T16:16:28.598Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## routing/filter/select-rule
**类型：** 目录

选择规则决定 BGP 向对等体发送哪些候选路由。将 BGP 连接的选择链设置为 `output.filter-select`。若未设置选择链，BGP 会为每个前缀发送最优路由。请参阅[路由选择与过滤](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">invalid</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="chain" typ="enum" unset="1" mandatory="1">Name of the select chain.</ArgTableRow>
<ArgTableRow arg="do-where" typ="enum" unset="1">Routing filter chain. The rule selects the routes that this chain accepts. When the select chain selects no route for a prefix, BGP does not send the prefix to the peer.</ArgTableRow>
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
<ArgTableRow arg="do-take" typ="num">Maximum number of routes selected for each prefix. With BGP additional paths (`output.add-path`), BGP sends up to this number of candidate routes for each prefix. Without a select chain, it sends only the best route.</ArgTableRow>
<ArgTableRow arg="do-jump" typ="enum"></ArgTableRow>
</ArgTable>
