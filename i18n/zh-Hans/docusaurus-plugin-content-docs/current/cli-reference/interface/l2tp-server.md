---
sidebar_key: "cli-reference/interface/l2tp-server"
title: "l2tp-server"
source: https://manual.mikrotik.com/docs/cli-reference/interface/l2tp-server
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## interface/l2tp-server {#interfacel2tp-server}
**类型：** 目录

为每个连接到给定服务器而建立的隧道创建一个接口。L2TP 服务器配置中有两类接口：

- 静态接口由管理员手动添加，适用于需要引用为特定用户创建的特定接口名称（在防火墙规则或其他位置）的场景。
- 动态接口会在用户连接且其用户名不匹配任何现有静态条目时自动添加到该列表中（或者在该条目已处于活动状态的情况下，因为同一个名称无法引用两个独立的隧道接口）。

用户在连接时会创建动态接口，断开连接后接口随即消失，因此无法在路由器配置（例如防火墙）中引用为该用户创建的隧道。如果需要为该用户保留持久规则，请为其创建静态条目。否则，使用动态配置是安全的。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">项目是否已禁用。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">服务器接口是否为动态创建。</ArgTableRow>
<ArgTableRow arg="R" typ="running">接口是否正在运行。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">接口名称。</ArgTableRow>
<ArgTableRow arg="user" typ="string" mandatory="1">用于认证的用户名。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="mtu" typ="num">连接的当前 MTU。</ArgTableRow>
<ArgTableRow arg="mru" typ="num">连接的当前 MRU。</ArgTableRow>
<ArgTableRow arg="client-address" typ="string">已连接客户端的 IP 地址。</ArgTableRow>
<ArgTableRow arg="uptime" typ="time">连接持续时间。</ArgTableRow>
<ArgTableRow arg="encoding" typ="string">使用的加密编码。</ArgTableRow>
</ArgTable>
