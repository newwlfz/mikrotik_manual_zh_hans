---
sidebar_key: "cli-reference/interface/pptp-server/server"
sidebar_position: 2
title: "server"
source: https://manual.mikrotik.com/docs/cli-reference/interface/pptp-server/server
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/pptp-server/server 
**类型：** 设置目录

[PPTP](../../../virtual-private-networks/pptp.md) 服务器的全局设置。启用后，服务器监听 TCP 端口 1723。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="bool">定义 PPTP 服务器是否启用。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="max-mtu" typ="num">最大传输单元：服务器通过 PPTP 隧道发送的最大数据包。隧道建立时采用客户端与服务器两个值中的较小者。默认值：`1450`。</ArgTableRow>
<ArgTableRow arg="max-mru" typ="num">最大接收单元：服务器通过 PPTP 隧道接收的最大数据包。默认值：`1450`。</ArgTableRow>
<ArgTableRow arg="mrru" typ="num">链路上可接收的最大数据包大小。如果数据包大于隧道 MTU，则会被拆分为多个数据包，从而允许通过隧道发送全尺寸 IP 或 Ethernet 数据包。默认值：`disabled`。</ArgTableRow>
<ArgTableRow arg="authentication" typ="ubit (pap, chap, mschap1, mschap2)">服务器接受的身份验证方法。默认值：`mschap1,mschap2`。</ArgTableRow>
<ArgTableRow arg="keepalive-timeout" typ="enum (disabled) { disabled:0 }">如果在 keepalive 期间内服务器未收到任何数据包，则每秒发送一次 keepalive 数据包，最多发送五次；如果均无应答，则断开客户端连接。默认值：`30`。</ArgTableRow>
<ArgTableRow arg="default-profile" typ="enum">建立隧道时使用的 PPP 配置文件，除非 secret 指定了其他配置文件。默认值：`default-encryption`。</ArgTableRow>
</ArgTable>
