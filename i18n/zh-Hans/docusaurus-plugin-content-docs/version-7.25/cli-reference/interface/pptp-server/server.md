---
title: "server"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/interface/pptp-server/server
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/pptp-server/server 
**类型：** 设置目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="bool">定义 PPTP 服务器是否启用。</ArgTableRow>
<ArgTableRow arg="max-mtu" typ="num">最大传输单元。PPTP 接口在不进行数据包分片的情况下可发送的最大数据包大小。</ArgTableRow>
<ArgTableRow arg="max-mru" typ="num">最大接收单元。PPTP 接口在不进行数据包分片的情况下可接收的最大数据包大小。</ArgTableRow>
<ArgTableRow arg="mrru" typ="num">链路上可接收的最大数据包大小。如果数据包大于隧道 MTU，则会将其拆分为多个数据包，从而允许通过隧道发送全尺寸的 IP 或 Ethernet 数据包。</ArgTableRow>
<ArgTableRow arg="authentication" typ="ubit (pap, chap, mschap1, mschap2)">服务器接受的认证方式。</ArgTableRow>
<ArgTableRow arg="keepalive-timeout" typ="enum (disabled) { disabled:0 }">如果服务器在 keepalive 期间未收到任何数据包，则每秒发送一次 keepalive 数据包，共发送 5 次。如果服务器未收到客户端的响应，则连接在 5 秒后断开。</ArgTableRow>
<ArgTableRow arg="default-profile" typ="enum">指定建立隧道时使用的 PPP 配置文件。</ArgTableRow>
</ArgTable>
