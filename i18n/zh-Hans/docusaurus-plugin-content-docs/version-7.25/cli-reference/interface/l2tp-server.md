---
title: "l2tp-server"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/interface/l2tp-server
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T02:27:47.223Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

-----------

## interface/l2tp-server {#interfacel2tp-server}
**类型：** 目录

为与指定服务器建立的每个隧道创建一个接口。L2TP 服务器配置中有两种接口类型：
- 如果需要引用为特定用户创建的特定接口名称（在防火墙规则中或其他位置引用），则由管理员添加静态接口。
- 当用户连接且其用户名与任何现有静态条目不匹配时，动态接口会自动添加到此列表中（或者该条目已处于活动状态，因为不能有两个单独的隧道接口使用同一名称引用）。

用户在连接时会创建动态接口，断开连接后接口随即消失，因此无法在路由器配置（例如防火墙）中引用为该用户创建的隧道。如果需要为该用户保留持久规则，请为其创建静态条目。否则，使用动态配置是安全的。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">Whether an item is disabled.</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">Whether the server interface was created dynamically.</ArgTableRow>
<ArgTableRow arg="R" typ="running">Whether the interface is running.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">Interface name.</ArgTableRow>
<ArgTableRow arg="user" typ="string" mandatory="1">User name used for authentication.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="mtu" typ="num">Current MTU of the connection.</ArgTableRow>
<ArgTableRow arg="mru" typ="num">Current MRU of the connection.</ArgTableRow>
<ArgTableRow arg="client-address" typ="string">IP address of the connected client.</ArgTableRow>
<ArgTableRow arg="uptime" typ="time">Connection uptime.</ArgTableRow>
<ArgTableRow arg="encoding" typ="string">Encryption encoding used.</ArgTableRow>
</ArgTable>
