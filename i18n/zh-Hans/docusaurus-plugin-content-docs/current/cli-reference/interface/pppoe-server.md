---
sidebar_key: "cli-reference/interface/pppoe-server"
title: "pppoe-server"
source: https://manual.mikrotik.com/docs/cli-reference/interface/pppoe-server
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-18T01:17:30.633Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/pppoe-server
**类型：** 目录

PPPoE 服务器配置中有两种接口（隧道）项：静态用户和动态连接。针对每个与给定服务器建立的隧道，都会创建一个接口。如果需要引用为特定用户创建的特定接口名称（在防火墙规则或其他位置），则以管理方式添加静态接口。每当用户连接且用户名不匹配任何现有静态条目时，动态接口会自动添加到此列表（或者在该条目已经处于活动状态时，因为同一名称不能引用两个独立的隧道接口——如果这会造成问题，请设置 *one-session-per-host* 值）。动态接口在用户连接时出现，并在用户断开连接后消失，因此无法在路由器配置中（例如在防火墙中）引用为该用户创建的隧道。因此，如果需要为该用户设置持久规则，请为其创建静态条目。否则，使用动态配置是安全的。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">Whether an item is disabled.</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">Whether the server interface was created dynamically.</ArgTableRow>
<ArgTableRow arg="R" typ="running">Whether the interface is running.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">Interface name.</ArgTableRow>
<ArgTableRow arg="user" typ="string" mandatory="1">Username used for authentication.</ArgTableRow>
<ArgTableRow arg="service" typ="string" mandatory="1">PPPoE service name.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="mtu" typ="num">Current MTU of the connection.</ArgTableRow>
<ArgTableRow arg="mru" typ="num">Current MRU of the connection.</ArgTableRow>
<ArgTableRow arg="remote-address" typ="string">Remote IP address of the connection.</ArgTableRow>
<ArgTableRow arg="encoding" typ="string">Encryption encoding used.</ArgTableRow>
<ArgTableRow arg="uptime" typ="time">Connection uptime.</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum">Interface the client is connected through.</ArgTableRow>
<ArgTableRow arg="vid" typ="num">VLAN ID of the connection.</ArgTableRow>
</ArgTable>
