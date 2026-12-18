---
sidebar_key: "cli-reference/interface/ovpn-server"
title: "ovpn-server"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ovpn-server
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-18T00:33:01.901Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/ovpn-server 
**类型：** 目录

每建立一条到指定服务器的隧道，就会创建一个接口。OVPN 服务器配置中的接口分为两类：

- 当需要引用为特定用户创建的指定接口名称时（例如在防火墙规则或其他配置中），由管理员添加静态接口。
- 当用户连接且其用户名与任何现有静态条目均不匹配，或匹配的静态条目已处于活动状态时，系统会自动将动态接口添加到此列表，因为两个独立的隧道接口不能使用相同名称。

用户连接时会出现动态接口，用户断开时则会消失。因此，无法在路由器配置中引用为该用户创建的隧道（例如在防火墙规则中）。如需为用户设置持久规则，请创建静态条目。否则使用动态配置即可。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">Whether an item is disabled.</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">Whether the server interface was created dynamically.</ArgTableRow>
<ArgTableRow arg="R" typ="running">Whether the interface is running.</ArgTableRow>
<ArgTableRow arg="H" typ="hw-crypto">Whether hardware encryption is active.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">Interface name.</ArgTableRow>
<ArgTableRow arg="user" typ="string" mandatory="1">User name used for authentication.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="mtu" typ="num">Current MTU of the connection.</ArgTableRow>
<ArgTableRow arg="client-address" typ="string">IP address of the connected client.</ArgTableRow>
<ArgTableRow arg="uptime" typ="time">Connection uptime.</ArgTableRow>
<ArgTableRow arg="encoding" typ="string">Encryption encoding used.</ArgTableRow>
</ArgTable>
