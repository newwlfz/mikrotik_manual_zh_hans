---
sidebar_key: "cli-reference/system/ssh"
sidebar_position: 32
title: "ssh"
source: https://manual.mikrotik.com/docs/cli-reference/system/ssh
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/ssh 
**类型：** 命令

[SSH 客户端](./ssh.md#ssh-client) 用于连接远程主机。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="alt { ip: ipAddr
, ipv6-address: composite { ip6: ip6Addr
, interface: [ iface_enum]
 }
 }">远程主机的 IPv4 或 IPv6 地址。</ArgTableRow>
<ArgTableRow arg="command" typ="string">要执行的远程命令。</ArgTableRow>
<ArgTableRow arg="user" typ="string">远程主机的用户名。默认为当前登录用户。</ArgTableRow>
<ArgTableRow arg="port" typ="num">SSH 服务器监听的 TCP 端口。默认：22。</ArgTableRow>
<ArgTableRow arg="src-address" typ="alt { ip: ipAddr
, ip6: ip6Addr
 }">连接时使用的源地址。同时支持 IPv4 和 IPv6。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">用于建立连接的 VRF。仅在该路由表内匹配远程主机。</ArgTableRow>
<ArgTableRow arg="output-to-file" typ="string">将输出写入文件而不是终端。不接受密码输入，请使用密钥认证。</ArgTableRow>
</ArgTable>
