---
sidebar_key: "cli-reference/interface/pppoe-client"
title: "pppoe-client"
source: https://manual.mikrotik.com/docs/cli-reference/interface/pppoe-client
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/pppoe-client 
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">项目是否已禁用。</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">接口是否无效。</ArgTableRow>
<ArgTableRow arg="R" typ="running">接口是否正在运行。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">PPPoE 接口的名称；如果未指定，则由 RouterOS 生成。</ArgTableRow>
<ArgTableRow arg="max-mtu" typ="num">最大传输单元：客户端通过 PPPoE 链路发送的最大数据包大小，单位为字节。使用 `auto`（默认值）时，在 1500 字节的以太网链路上为 1492，若服务器接受的值更小则取更小值。详情请参阅 [MTU](../../virtual-private-networks/pppoe.md)。</ArgTableRow>
<ArgTableRow arg="max-mru" typ="num">最大接收单元：客户端通过 PPPoE 链路接收的最大数据包大小，单位为字节。使用 `auto`（默认值）时，在 1500 字节的以太网链路上为 1492。</ArgTableRow>
<ArgTableRow arg="mrru" typ="num">链路上可接收的最大数据包大小。如果数据包大于隧道 MTU，则会被拆分为多个数据包，从而允许通过隧道发送完整大小的 IP 或以太网数据包。</ArgTableRow>
<ArgTableRow arg="interface" typ="multi { array-id, interface: iface_enum
 }">客户端运行所在的接口名称。</ArgTableRow>
<ArgTableRow arg="user" typ="string">用于身份验证的用户名。</ArgTableRow>
<ArgTableRow arg="password" typ="string">用于身份验证的密码。</ArgTableRow>
<ArgTableRow arg="profile" typ="enum">指定建立隧道时使用的 PPP 配置文件。</ArgTableRow>
<ArgTableRow arg="keepalive-timeout" typ="enum (disabled) { disabled:0 }">Keepalive 超时时间，单位为秒。</ArgTableRow>
<ArgTableRow arg="service-name" typ="string">指定接入集中器上设置的服务名称。可留空以连接到任意 PPPoE 服务器。</ArgTableRow>
<ArgTableRow arg="ac-name" typ="string">Access Concentrator 名称。可留空，此时客户端将连接到广播域中的任意访问集中器。</ArgTableRow>
<ArgTableRow arg="add-default-route" typ="bool">是否自动添加默认路由。</ArgTableRow>
<ArgTableRow arg="default-route-distance" typ="num">应用于自动创建的默认路由的距离值，前提是同时启用了 add-default-route。</ArgTableRow>
<ArgTableRow arg="dial-on-demand" typ="bool">仅在产生出站流量时才连接到 AC。选中后，在连接尚未建立期间会添加一条网关地址属于 10.112.112.0/24 网络的路由。</ArgTableRow>
<ArgTableRow arg="use-peer-dns" typ="bool">是否从对端获取 DNS 设置。</ArgTableRow>
<ArgTableRow arg="allow" typ="ubit (pap, chap, mschap1, mschap2)">允许的身份验证方法。默认情况下，允许所有方法。</ArgTableRow>
<ArgTableRow arg="host-uniq" typ="string">以十六进制格式表示的 host-uniq 值。</ArgTableRow>
</ArgTable>
