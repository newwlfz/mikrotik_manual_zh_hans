---
sidebar_key: "cli-reference/ip/firewall/connection"
title: "connection"
source: https://manual.mikrotik.com/docs/cli-reference/ip/firewall/connection
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/firewall/connection 
**类型：** 目录

列出连接跟踪保留的 IPv4 连接。所有属性均为只读。详情请参阅[连接跟踪](../../../firewall-and-quality-of-service/connection-tracking.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="E" typ="expected">连接由连接助手（`/ip/firewall/service-port`）预期，例如 FTP 会话的数据连接。</ArgTableRow>
<ArgTableRow arg="S" typ="seen-reply">目标已回复：该连接已在两个方向上看到数据包。</ArgTableRow>
<ArgTableRow arg="A" typ="assured">连接已确保：当连接列表已满时，该连接不会被提前移除。</ArgTableRow>
<ArgTableRow arg="C" typ="confirmed">连接已确认：其首个数据包已离开路由器。</ArgTableRow>
<ArgTableRow arg="D" typ="dying">连接因超时时间已到而被移除。</ArgTableRow>
<ArgTableRow arg="F" typ="fasttrack">该连接为 FastTracked。</ArgTableRow>
<ArgTableRow arg="H" typ="hw-offload">连接已卸载到硬件。</ArgTableRow>
<ArgTableRow arg="s" typ="srcnat">连接应用了源 NAT，包括 masquerade。</ArgTableRow>
<ArgTableRow arg="d" typ="dstnat">目的地址 NAT 应用于连接，例如端口转发。</ArgTableRow>
<ArgTableRow arg="h" typ="uses-helper">连接由 `/ip/firewall/service-port` 的连接助手处理。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="protocol" typ="enum ()">连接协议。</ArgTableRow>
<ArgTableRow arg="src-address" typ="ipAddr">连接的源 IP 地址。</ArgTableRow>
<ArgTableRow arg="src-port" typ="num">连接的源端口。</ArgTableRow>
<ArgTableRow arg="dst-address" typ="ipAddr">连接的目标 IP 地址。</ArgTableRow>
<ArgTableRow arg="dst-port" typ="num">连接的目标端口。</ArgTableRow>
<ArgTableRow arg="reply-src-address" typ="ipAddr">回复数据包所具有的源 IP 地址。使用目的 NAT 时，该地址与 `dst-address` 不同。</ArgTableRow>
<ArgTableRow arg="reply-src-port" typ="num">回复数据包所具有的源端口。</ArgTableRow>
<ArgTableRow arg="reply-dst-address" typ="ipAddr">回复数据包所具有的目的 IP 地址。使用源 NAT 时，该地址与 `src-address` 不同。</ArgTableRow>
<ArgTableRow arg="reply-dst-port" typ="num">回复数据包所具有的目的端口。</ArgTableRow>
<ArgTableRow arg="tcp-state" typ="enum (none | syn-sent | syn-recv | established | fin-wait | close-wait | last-ack | time-wait | close | listen) { none:0, syn-sent:1, syn-recv:2, established:3, fin-wait:4, close-wait:5, last-ack:6, time-wait:7, close:8, listen:9 }">TCP 连接的状态，例如 `syn-sent`、`established` 或 `time-wait`。该状态决定条目的超时时间。</ArgTableRow>
<ArgTableRow arg="icmp-type" typ="num">ICMP 类型。</ArgTableRow>
<ArgTableRow arg="icmp-code" typ="num">ICMP 代码。</ArgTableRow>
<ArgTableRow arg="icmp-id" typ="num">ICMP ID.</ArgTableRow>
<ArgTableRow arg="gre-protocol" typ="num">GRE 载荷所承载的协议。</ArgTableRow>
<ArgTableRow arg="gre-version" typ="num">GRE 协议的版本。</ArgTableRow>
<ArgTableRow arg="gre-key" typ="num">GRE 键字段的内容。</ArgTableRow>
<ArgTableRow arg="connection-type" typ="string">连接跟踪辅助程序所设置的类型，例如 `ftp`、`tftp` 或 `pptp`。当连接跟踪无法确定类型时为空，例如由辅助程序创建的相关连接。</ArgTableRow>
<ArgTableRow arg="timeout" typ="time">如果路由器在一段时间内未再看到该连接的更多数据包，则会将该连接从列表中移除。</ArgTableRow>
<ArgTableRow arg="connection-mark" typ="string">Mangle 规则设置的连接标记。</ArgTableRow>
<ArgTableRow arg="orig-packets" typ="num">从该连接的源地址发送的数据包数量。</ArgTableRow>
<ArgTableRow arg="orig-bytes" typ="num">从该连接的源地址发送的字节数。</ArgTableRow>
<ArgTableRow arg="orig-fasttrack-packets" typ="num">从连接的源地址发送的 FastTracked 数据包数量。</ArgTableRow>
<ArgTableRow arg="orig-fasttrack-bytes" typ="num">从连接的源地址发送的 FastTracked 字节数。</ArgTableRow>
<ArgTableRow arg="repl-packets" typ="num">从连接的目的地址发送的数据包数量。</ArgTableRow>
<ArgTableRow arg="repl-bytes" typ="num">从连接的目的地址发送的字节数。</ArgTableRow>
<ArgTableRow arg="repl-fasttrack-packets" typ="num">从连接的目标地址发送的 FastTracked 数据包数量。</ArgTableRow>
<ArgTableRow arg="repl-fasttrack-bytes" typ="num">从连接的目标地址发送的 FastTracked 字节数。</ArgTableRow>
<ArgTableRow arg="orig-rate" typ="num">从连接的源地址发送的当前数据速率。</ArgTableRow>
<ArgTableRow arg="repl-rate" typ="num">从连接的目标地址发送的当前数据速率。</ArgTableRow>
</ArgTable>
