---
title: "socksify"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/ip/socksify
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/socksify 
**类型：** 目录

完整文档请参阅 [Socksify](../../network-management/socks/socksify.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled（默认设置）</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">Socksify 服务的名称</ArgTableRow>
<ArgTableRow arg="connection-timeout" typ="num">连接建立期间等待 SOCKS 代理或目标响应的秒数，超时后中止并报错。设置为 0 可禁用超时（默认值：**60s**）</ArgTableRow>
<ArgTableRow arg="port" typ="num">Socksify 服务使用的 TCP 端口（默认值：**952**）</ArgTableRow>
<ArgTableRow arg="socks5-server" typ="ipAddr">SOCKS5 代理服务器的 IP 地址，仅 IPv4（默认值：**0.0.0.0**）</ArgTableRow>
<ArgTableRow arg="socks5-port" typ="num">SOCKS5 代理服务器的监听端口（默认值：**1080**）</ArgTableRow>
<ArgTableRow arg="socks5-user" typ="string">访问 SOCKS5 代理服务器的用户名</ArgTableRow>
<ArgTableRow arg="socks5-password" typ="string">访问 SOCKS5 代理服务器的密码</ArgTableRow>
</ArgTable>
