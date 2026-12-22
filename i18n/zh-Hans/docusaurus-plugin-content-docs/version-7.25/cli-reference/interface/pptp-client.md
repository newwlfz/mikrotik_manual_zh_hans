---
title: "pptp-client"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/interface/pptp-client
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/pptp-client 
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">项目是否已禁用。</ArgTableRow>
<ArgTableRow arg="R" typ="running">接口是否正在运行。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">接口的描述性名称。</ArgTableRow>
<ArgTableRow arg="max-mtu" typ="num">最大传输单元。PPTP 接口在不进行数据包分片的情况下可以发送的最大数据包大小。</ArgTableRow>
<ArgTableRow arg="max-mru" typ="num">最大接收单元。PPTP 接口在不进行数据包分片的情况下可以接收的最大数据包大小。</ArgTableRow>
<ArgTableRow arg="mrru" typ="num">链路上可接收的最大数据包大小。如果数据包大于隧道 MTU，则会被拆分为多个数据包，从而允许通过隧道发送全尺寸的 IP 或以太网数据包。</ArgTableRow>
<ArgTableRow arg="connect-to" typ="alt { address: ipAddr
, name: string
 }" mandatory="1">PPTP 服务器的远程地址。</ArgTableRow>
<ArgTableRow arg="user" typ="string" mandatory="1">用于身份验证的用户名。</ArgTableRow>
<ArgTableRow arg="password" typ="string">用于身份验证的密码。</ArgTableRow>
<ArgTableRow arg="profile" typ="enum">指定建立隧道时使用的 PPP 配置文件。</ArgTableRow>
<ArgTableRow arg="keepalive-timeout" typ="enum (disabled) { disabled:0 }">Keepalive 超时时间，单位为秒。</ArgTableRow>
<ArgTableRow arg="use-peer-dns" typ="enum (no | yes | exclusively) { no:0, yes:1, exclusively:2 }">是否使用对端的 DNS 设置。</ArgTableRow>
<ArgTableRow arg="add-default-route" typ="bool">是否将 PPTP 远端地址添加为默认路由。</ArgTableRow>
<ArgTableRow arg="default-route-distance" typ="num">启用 add-default-route 时，应用于自动创建的默认路由的距离值。</ArgTableRow>
<ArgTableRow arg="dial-on-demand" typ="bool">仅在产生出站流量时才连接到 PPTP 服务器。启用后，在连接尚未建立时会添加一条网关地址属于 10.112.112.0/24 网络的路由。</ArgTableRow>
<ArgTableRow arg="allow" typ="ubit (pap, chap, mschap1, mschap2)">允许的认证方法。</ArgTableRow>
</ArgTable>
