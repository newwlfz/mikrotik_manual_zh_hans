---
sidebar_key: "cli-reference/routing/ospf/static-neighbor"
sidebar_position: 7
title: "static-neighbor"
source: https://manual.mikrotik.com/docs/cli-reference/routing/ospf/static-neighbor
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/ospf/static-neighbor 
**类型：** 目录

OSPF 邻居的静态配置。在非广播多路访问网络中为必需项。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="area" typ="enum" mandatory="1">邻居所属区域的名称。</ArgTableRow>
<ArgTableRow arg="address" typ="address (flags=46i)" mandatory="1">单播 IP 地址以及可用于到达邻居 IP 的接口。例如，`address=1.2.3.4%ether1` 表示 IP 为 `1.2.3.4` 的邻居可通过 `ether1` 接口到达。</ArgTableRow>
<ArgTableRow arg="instance-id" typ="num"></ArgTableRow>
<ArgTableRow arg="poll-interval" typ="time">向处于 `down` 状态（即没有来自它们的流量）的邻居发送 hello 消息的时间间隔。默认值：2m。</ArgTableRow>
</ArgTable>
