---
sidebar_key: "cli-reference/interface/pppoe-server"
title: "pppoe-server"
source: https://manual.mikrotik.com/docs/cli-reference/interface/pppoe-server
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## interface/pppoe-server
**类型：** 目录

PPPoE 服务器配置中有两种接口（隧道）项：静态用户和动态连接。针对每个与给定服务器建立的隧道，都会创建一个接口。如果需要引用为特定用户创建的特定接口名称（在防火墙规则或其他位置），则以管理方式添加静态接口。每当用户连接且用户名不匹配任何现有静态条目时，动态接口会自动添加到此列表（或者在该条目已经处于活动状态时，因为同一名称不能引用两个独立的隧道接口——如果这会造成问题，请设置 *one-session-per-host* 值）。动态接口在用户连接时出现，并在用户断开连接后消失，因此无法在路由器配置中（例如在防火墙中）引用为该用户创建的隧道。因此，如果需要为该用户设置持久规则，请为其创建静态条目。否则，使用动态配置是安全的。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">项目是否已禁用。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">服务器接口是否为动态创建。</ArgTableRow>
<ArgTableRow arg="R" typ="running">接口是否正在运行。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">接口名称。</ArgTableRow>
<ArgTableRow arg="user" typ="string" mandatory="1">用于身份验证的用户名。</ArgTableRow>
<ArgTableRow arg="service" typ="string" mandatory="1">PPPoE 服务名称。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="mtu" typ="num">连接的当前 MTU。</ArgTableRow>
<ArgTableRow arg="mru" typ="num">连接的当前 MRU。</ArgTableRow>
<ArgTableRow arg="remote-address" typ="string">连接的远程 IP 地址。</ArgTableRow>
<ArgTableRow arg="encoding" typ="string">使用的加密编码。</ArgTableRow>
<ArgTableRow arg="uptime" typ="time">连接持续时间。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum">客户端连接的接口。</ArgTableRow>
<ArgTableRow arg="vid" typ="num">连接的 VLAN ID。</ArgTableRow>
</ArgTable>
