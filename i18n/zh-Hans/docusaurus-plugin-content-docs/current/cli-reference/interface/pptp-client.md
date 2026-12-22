---
sidebar_key: "cli-reference/interface/pptp-client"
title: "pptp-client"
source: https://manual.mikrotik.com/docs/cli-reference/interface/pptp-client
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/pptp-client 
**类型：** 目录

[PPTP](../../virtual-private-networks/pptp.md) 客户端接口用于连接到远程 PPTP 服务器。客户端条目默认处于禁用状态；启用后才会拨号。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">条目是否处于禁用状态。新建的客户端条目默认处于禁用状态；设置 `disabled=no` 以启动连接。</ArgTableRow>
<ArgTableRow arg="R" typ="running">接口是否正在运行，即隧道已连接。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">接口名称。</ArgTableRow>
<ArgTableRow arg="max-mtu" typ="num">最大传输单元：客户端通过 PPTP 隧道发送的最大数据包。隧道建立时采用客户端和服务器值中较小的一个。默认值：`1450`。</ArgTableRow>
<ArgTableRow arg="max-mru" typ="num">最大接收单元：客户端通过 PPTP 隧道接收的最大数据包。默认值：`1450`。</ArgTableRow>
<ArgTableRow arg="mrru" typ="num">链路上可接收的最大数据包大小。如果数据包大于隧道 MTU，则会被拆分为多个数据包，从而允许通过隧道发送全尺寸 IP 或 Ethernet 数据包。默认值：`disabled`。</ArgTableRow>
<ArgTableRow arg="connect-to" typ="alt { address: ipAddr
, name: string
 }" mandatory="1">PPTP 服务器的 IPv4 地址或 DNS 名称。</ArgTableRow>
<ArgTableRow arg="user" typ="string" mandatory="1">用于认证的用户名。必须与服务器上配置的账户匹配（RouterOS 服务器上的 `/ppp/secret` 或 RADIUS）。</ArgTableRow>
<ArgTableRow arg="password" typ="string">用于认证的密码。该密码保存在配置中。</ArgTableRow>
<ArgTableRow arg="profile" typ="enum">建立隧道时使用的 PPP 配置文件。默认值：`default-encryption`。</ArgTableRow>
<ArgTableRow arg="keepalive-timeout" typ="enum (disabled) { disabled:0 }">keepalive 超时时间，单位为秒。`disabled` 关闭 keepalive。默认：`60`。</ArgTableRow>
<ArgTableRow arg="use-peer-dns" typ="enum (no | yes | exclusively) { no:0, yes:1, exclusively:2 }">是否使用对端的 DNS 设置。默认：`no`。</ArgTableRow>
<ArgTableRow arg="add-default-route" typ="bool">是否通过隧道添加默认路由。默认：`no`。</ArgTableRow>
<ArgTableRow arg="default-route-distance" typ="num">启用 `add-default-route` 时，应用于自动创建的默认路由的距离值。</ArgTableRow>
<ArgTableRow arg="dial-on-demand" typ="bool">仅在有出站流量产生时才连接到 PPTP 服务器。如果启用，在连接尚未建立时会添加一条网关地址来自 10.112.112.0/24 网络的路由。默认：`no`。</ArgTableRow>
<ArgTableRow arg="allow" typ="ubit (pap, chap, mschap1, mschap2)">允许的认证方法。默认：`pap,chap,mschap1,mschap2`。</ArgTableRow>
</ArgTable>
