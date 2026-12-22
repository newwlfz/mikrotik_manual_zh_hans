---
sidebar_key: "cli-reference/interface/sstp-client"
title: "sstp-client"
source: https://manual.mikrotik.com/docs/cli-reference/interface/sstp-client
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## interface/sstp-client
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">项目是否已禁用。</ArgTableRow>
<ArgTableRow arg="R" typ="running">接口是否正在运行。</ArgTableRow>
<ArgTableRow arg="H" typ="hw-crypto">硬件加密是否已启用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">接口的描述性名称。</ArgTableRow>
<ArgTableRow arg="max-mtu" typ="num">最大传输单元。</ArgTableRow>
<ArgTableRow arg="max-mru" typ="num">最大接收单元。</ArgTableRow>
<ArgTableRow arg="mrru" typ="num">链路上可接收的最大数据包大小。如果数据包大于隧道 MTU，则会将其拆分为多个数据包，从而支持通过隧道发送全尺寸 IP 或以太网数据包。</ArgTableRow>
<ArgTableRow arg="connect-to" typ="address (flags=D46v)" mandatory="1">SSTP 服务器的远程地址。</ArgTableRow>
<ArgTableRow arg="port" typ="num">要连接的端口。</ArgTableRow>
<ArgTableRow arg="http-proxy" typ="alt { address: ipAddr
, ipv6-address: ip6Addr
, name: string
 }">代理地址。</ArgTableRow>
<ArgTableRow arg="proxy-port" typ="num">代理端口。</ArgTableRow>
<ArgTableRow arg="certificate" typ="enum (none) { none:0 }">证书存储区中的客户端证书。</ArgTableRow>
<ArgTableRow arg="verify-server-certificate" typ="bool">根据路由器的证书存储区验证服务器证书。</ArgTableRow>
<ArgTableRow arg="verify-server-address-from-certificate" typ="bool">从证书验证服务器地址。</ArgTableRow>
<ArgTableRow arg="user" typ="string" mandatory="1">用于认证的用户名。</ArgTableRow>
<ArgTableRow arg="password" typ="string">用于认证的密码。</ArgTableRow>
<ArgTableRow arg="profile" typ="enum">指定建立隧道时使用的 PPP 配置文件。</ArgTableRow>
<ArgTableRow arg="keepalive-timeout" typ="enum (disabled) { disabled:0 }">Keepalive 超时时间，单位为秒。</ArgTableRow>
<ArgTableRow arg="add-default-route" typ="bool">是否将 SSTP 远端地址添加为默认路由。</ArgTableRow>
<ArgTableRow arg="default-route-distance" typ="num">启用 add-default-route 时，应用于自动创建的默认路由的距离值。</ArgTableRow>
<ArgTableRow arg="dial-on-demand" typ="bool">仅在产生出站流量时连接。如果启用，则在连接未建立期间添加一条网关地址来自 10.112.112.0/24 网络的路由。</ArgTableRow>
<ArgTableRow arg="authentication" typ="ubit (pap, chap, mschap1, mschap2)">允许的身份验证方法。默认允许所有方法。</ArgTableRow>
<ArgTableRow arg="pfs" typ="enum (no | yes | required) { no:0, yes:1, required:2 }">指定要使用的 TLS 身份验证。`yes` - TLS 使用 ECDHE-RSA 和 DHE-RSA。`required` - 仅使用 ECDHE。</ArgTableRow>
<ArgTableRow arg="tls-version" typ="enum (any | only-1.2 | only-1.3 | min-1.2 | min-1.3) { any:0, only-1.2:2 }">指定允许的 TLS 版本。</ArgTableRow>
<ArgTableRow arg="ciphers" typ="ubit (aes256-sha, aes256-gcm-sha384)">允许的加密套件。</ArgTableRow>
<ArgTableRow arg="add-sni" typ="bool">向 client hello 数据包添加 TLS SNI 扩展。从 RouterOS 7.15 版本起可用。</ArgTableRow>
</ArgTable>
