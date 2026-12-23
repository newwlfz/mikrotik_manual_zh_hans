---
sidebar_key: "cli-reference/routing/rule"
sidebar_position: 16
title: "rule"
source: https://manual.mikrotik.com/docs/cli-reference/routing/rule
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## routing/rule 
**类型：** Directory

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
<ArgTableRow arg="*" typ="default">default</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="src-address" typ="address (flags=64iv/)" unset="1">要匹配的源地址。</ArgTableRow>
<ArgTableRow arg="dst-address" typ="address (flags=64iv/)" unset="1">要匹配的目标地址。</ArgTableRow>
<ArgTableRow arg="routing-mark" typ="enum" unset="1">匹配特定的路由标记。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum" unset="1">要匹配的入接口。</ArgTableRow>
<ArgTableRow arg="action" typ="enum (lookup | lookup-only-in-table | unreachable | drop | mangle)">
对匹配的数据包执行的操作：
- `drop` - 静默丢弃数据包。
- `lookup` - 在 `table` 指定的表中查找目标地址。如果该表中没有可用的路由，则在 **main** 表中继续查找。
- `lookup-only-in-table` - 仅在 `table` 指定的表中查找目标地址。如果该表中没有可用的路由，则目标地址不可达。
- `unreachable` - 生成 ICMP 不可达消息并发送给源地址。
- `mangle` - 按防火墙 Mangle 规则执行操作。
</ArgTableRow>
<ArgTableRow arg="table" typ="enum (local) { local:4095 }">用于查找的路由表名称。</ArgTableRow>
<ArgTableRow arg="min-prefix" typ="num" unset="1">从本路由规则处理的数据包中隐藏路由表中前缀长度为指定值的路由。这等同于 Linux IP rule 的 `suppress_prefixlength`。例如，将该值设为 0，可在路由决策中抑制默认路由。</ArgTableRow>
<ArgTableRow arg="vrf" typ="switch"></ArgTableRow>
<ArgTableRow arg="realm" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="chain" typ="enum" unset="1">路由决策规则所使用的链名称。默认情况下，未指定链时使用 `user`。如果链名称与某个内置路由决策的名称匹配，则用户创建的规则会添加在该决策之后。例如，若 `chain=mangle`，则该链中用户创建的规则位于 `mangle` 决策之后。</ArgTableRow>
</ArgTable>
