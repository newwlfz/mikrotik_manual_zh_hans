---
title: "socksify"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/ip/socksify
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/socksify 
**类型：** 目录

该服务通过上游 SOCKS5 服务器转发经防火墙 NAT 规则（`action=socksify`，通常位于 `dstnat` 链中）重定向至此服务的流量。禁用并重新启用该记录后，记录属性的更改才会生效。

完整文档请参阅 [Socksify](../../network-management/socks/socksify.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled（默认设置）</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">socksify 服务记录的名称。</ArgTableRow>
<ArgTableRow arg="connection-timeout" typ="num">在连接建立期间等待 SOCKS 服务器和目的地的时间（秒，0 至 3000），超时后将中止并报错。设置为 0 可禁用超时。默认：`60`。</ArgTableRow>
<ArgTableRow arg="port" typ="num">服务监听的本地 TCP 端口；`socksify` NAT 动作会将拦截的连接重定向到此端口。默认：`952`。</ArgTableRow>
<ArgTableRow arg="socks5-server" typ="ipAddr">上游 SOCKS5 服务器的 IPv4 地址。不接受 IPv6 地址。默认：`0.0.0.0`。</ArgTableRow>
<ArgTableRow arg="socks5-port" typ="num">SOCKS5 服务器的监听端口。默认值：`1080`。</ArgTableRow>
<ArgTableRow arg="socks5-user" typ="string">上游 SOCKS5 服务器的用户名。在 `print detail` 输出中以明文显示。默认值：空。</ArgTableRow>
<ArgTableRow arg="socks5-password" typ="string">上游 SOCKS5 服务器的密码。在 `print detail` 输出中以明文显示。默认值：空。</ArgTableRow>
</ArgTable>
