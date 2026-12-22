---
sidebar_key: "cli-reference/interface/l2tp-ether"
title: "l2tp-ether"
source: https://manual.mikrotik.com/docs/cli-reference/interface/l2tp-ether
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## interface/l2tp-ether 
**类型：** 目录

第 2 层隧道协议版本 3（L2TPv3）

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">项目是否已禁用。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">接口是否为动态创建。</ArgTableRow>
<ArgTableRow arg="R" typ="running">接口是否正在运行。</ArgTableRow>
<ArgTableRow arg="u" typ="unmanaged">接口是否为非受管接口。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">接口名称。</ArgTableRow>
<ArgTableRow arg="mtu" typ="num"></ArgTableRow>
<ArgTableRow arg="connect-to" typ="address (flags=D46v)">远程服务器地址。传入连接时设置为 0.0.0.0。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">L2TP 接口的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="use-ipsec" typ="bool">对于被动（入站）连接，此设置会被忽略。入站连接请使用 `l2tp-server` 设置。</ArgTableRow>
<ArgTableRow arg="ipsec-secret" typ="string">对于被动（入站）连接，此设置会被忽略。入站连接请使用 `l2tp-server` 设置。</ArgTableRow>
<ArgTableRow arg="allow-fast-path" typ="bool">是否允许 FastPath 处理。</ArgTableRow>
<ArgTableRow arg="l2tp-proto-version" typ="enum (l2tpv3-ip | l2tpv3-udp) { l2tpv3-ip:1, l2tpv3-udp:2 }">L2TPv3 封装模式（IP 或 UDP）。</ArgTableRow>
<ArgTableRow arg="circuit-id" typ="string">L2TPv3 远端标识符（虚电路 ID）。</ArgTableRow>
<ArgTableRow arg="cookie-length" typ="enum (0 | 4-bytes | 8-bytes) { 0:0, 4-bytes:4, 8-bytes:8 }">对于被动（入站）连接，此设置会被忽略。入站连接请使用 `l2tp-server` 设置。</ArgTableRow>
<ArgTableRow arg="digest-hash" typ="enum (none | md5 | sha1) { none:99, md5:0, sha1:1 }">对于被动（入站）连接，此设置会被忽略。入站连接请使用 `l2tp-server` 设置。</ArgTableRow>
<ArgTableRow arg="use-l2-specific-sublayer" typ="bool">启用 L2TPv3 Ethernet 伪线第 2 层默认子层。</ArgTableRow>
<ArgTableRow arg="local-address" typ="alt { local-ipv4-address: ipAddr
, local-ipv6-address: ip6Addr
 }">非托管 L2TP 连接的本地 IPv4 或 IPv6 地址。</ArgTableRow>
<ArgTableRow arg="local-tunnel-id" typ="num">非托管 L2TP 连接的本地隧道 ID。</ArgTableRow>
<ArgTableRow arg="local-session-id" typ="num">未管理 L2TP 连接的本地会话 ID。</ArgTableRow>
<ArgTableRow arg="remote-tunnel-id" typ="num">未管理 L2TP 连接的远端隧道 ID。</ArgTableRow>
<ArgTableRow arg="remote-session-id" typ="num">未管理 L2TP 连接的远端会话 ID。</ArgTableRow>
<ArgTableRow arg="peer-cookie" typ="string">未管理 L2TP 连接所接收数据包的 Cookie 十六进制值（8 或 16 个字符，或为空）。</ArgTableRow>
<ArgTableRow arg="send-cookie" typ="string">用于非托管 L2TP 连接的发送数据包的 Cookie 十六进制值（8 或 16 个字符或为空）。</ArgTableRow>
<ArgTableRow arg="unmanaged-mode" typ="bool">启用或禁用非托管（静态）隧道模式。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="actual-mtu" typ="num">隧道的实际最大传输单元。</ArgTableRow>
</ArgTable>
