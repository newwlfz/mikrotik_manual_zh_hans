---
sidebar_key: "cli-reference/interface/ovpn-client"
title: "ovpn-client"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ovpn-client
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## interface/ovpn-client
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">项目是否已禁用。</ArgTableRow>
<ArgTableRow arg="R" typ="running">接口是否正在运行。</ArgTableRow>
<ArgTableRow arg="H" typ="hw-crypto">硬件加密是否已启用。</ArgTableRow>
<ArgTableRow arg="Ta" typ="tls-auth">TLS 认证（tls-auth）是否已启用。</ArgTableRow>
<ArgTableRow arg="Tc" typ="tls-crypt">tls-crypt 认证是否已启用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">接口的描述性名称。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">OVPN 接口的 MAC 地址。未指定时自动生成。</ArgTableRow>
<ArgTableRow arg="max-mtu" typ="num">最大传输单元。OVPN 接口在不进行数据包分片的情况下能够发送的最大数据包大小。</ArgTableRow>
<ArgTableRow arg="connect-to" typ="address (flags=D46v)" mandatory="1">OVPN 服务器的远程地址。</ArgTableRow>
<ArgTableRow arg="port" typ="num">要连接的端口。</ArgTableRow>
<ArgTableRow arg="mode" typ="enum (ip | ethernet) { ip:0, ethernet:1 }">Layer3 或 Layer2 隧道模式（或使用 tun、tap）。</ArgTableRow>
<ArgTableRow arg="protocol" typ="enum (tcp | udp)">连接远程端点时使用的传输协议。</ArgTableRow>
<ArgTableRow arg="user" typ="string" mandatory="1">用于认证的用户名。</ArgTableRow>
<ArgTableRow arg="password" typ="string">用于身份验证的密码。长度不得超过 1000 个字符。</ArgTableRow>
<ArgTableRow arg="profile" typ="enum">指定建立隧道时使用的 PPP 配置文件。</ArgTableRow>
<ArgTableRow arg="certificate" typ="enum (none) { none:0 }">证书存储区中的客户端证书。</ArgTableRow>
<ArgTableRow arg="verify-server-certificate" typ="bool">根据 connect-to 参数检查服务器证书的 CN 或 SAN，并启用针对路由器证书存储的信任链验证。IP 或主机名必须存在于服务器证书中。</ArgTableRow>
<ArgTableRow arg="tls-version" typ="enum (any | only-1.2 | only-1.3 | min-1.2 | min-1.3) { any:0, only-1.2:2, only-1.3:3, min-1.2:4, min-1.3:5 }">指定允许使用的 TLS 版本。</ArgTableRow>
<ArgTableRow arg="auth" typ="enum (sha1 | md5 | sha256 | sha384 | sha512 | null) { sha1:1, md5:2, sha256:8, sha384:32, sha512:16, null:4 }">允许的认证方法。</ArgTableRow>
<ArgTableRow arg="cipher" typ="enum (blowfish128 | aes128-cbc | aes192-cbc | aes256-cbc | aes128-gcm | aes192-gcm | aes256-gcm | null) { blowfish128:1, aes128-cbc:2, aes192-cbc:4, aes256-cbc:8, aes128-gcm:16, aes192-gcm:32, aes256-gcm:64, null:128 }">允许的加密套件。要使用 GCM 加密套件，请将 auth 设置为 null，因为 GCM 加密套件也负责身份验证。</ArgTableRow>
<ArgTableRow arg="use-peer-dns" typ="enum (no | yes | exclusively) { no:0, yes:1, exclusively:2 }">是否将由 OVPN 服务器提供的 DNS 服务器添加到 IP/DNS 配置中。</ArgTableRow>
<ArgTableRow arg="add-default-route" typ="bool">是否将 OVPN 远端地址添加为默认路由。</ArgTableRow>
<ArgTableRow arg="route-nopull" typ="bool">如果启用，客户端不使用服务器推送的路由（包括 def1）。</ArgTableRow>
<ArgTableRow arg="disconnect-notify" typ="bool">在 UDP 模式下发送显式断开连接通知。</ArgTableRow>
</ArgTable>
