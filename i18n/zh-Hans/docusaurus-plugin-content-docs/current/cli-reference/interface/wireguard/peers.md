---
sidebar_key: "cli-reference/interface/wireguard/peers"
title: "peers"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wireguard/peers
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## interface/wireguard/peers 
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">项目是否已禁用。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">对等端是否为动态创建。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">该对等端所属的 WireGuard 接口的名称。</ArgTableRow>
<ArgTableRow arg="name" typ="string">为对等端添加一个名称，该名称在 WireGuard 日志中用作引用。自 RouterOS 7.15 版本起可用。</ArgTableRow>
<ArgTableRow arg="public-key" typ="string">由私钥计算得出的 base64 公钥。对等端使用公钥相互认证。</ArgTableRow>
<ArgTableRow arg="private-key" typ="alt { private-key: num
, private-key: string
 }">一个 base64 私钥。`auto` 会自动生成密钥，`none` 则禁用该功能。</ArgTableRow>
<ArgTableRow arg="endpoint-address" typ="address (flags=46D)">WireGuard 用于在两个对等端之间建立安全连接的 IP 地址或主机名。</ArgTableRow>
<ArgTableRow arg="endpoint-port" typ="num">WireGuard 对等端用于监听传入流量的 UDP 端口。</ArgTableRow>
<ArgTableRow arg="allowed-address" typ="multi { allowed-address: address (flags=46/)
 }" mandatory="1">允许传入该对等端流量以及定向到该对等端传出流量的 IP（v4 或 v6）地址列表（带 CIDR 掩码）。同一接口上的允许地址范围不能重叠。</ArgTableRow>
<ArgTableRow arg="preshared-key" typ="alt { preshared-key: num
, preshared-key: string
 }">一个 base64 预共享密钥。用于增加一层对称密钥加密，以抵御后量子攻击。`auto` 会自动生成该密钥。</ArgTableRow>
<ArgTableRow arg="persistent-keepalive" typ="time">发送经过认证的空数据包到对端的时间间隔（秒），用于保持有状态防火墙或 NAT 映射有效。值为 0 表示禁用保活。</ArgTableRow>
<ArgTableRow arg="client-address" typ="multi { client-address: address (flags=46/)
 }">客户端通过二维码导入时，会在该设备上设置此 WireGuard 接口地址。</ArgTableRow>
<ArgTableRow arg="client-dns" typ="multi { client-dns: address (flags=46D)
 }">生成的客户端配置中包含的 DNS 服务器。这不会更改本路由器上的 DNS 配置。</ArgTableRow>
<ArgTableRow arg="client-endpoint" typ="address (flags=46D)">生成的客户端配置中作为端点包含的 IP 地址或主机名。WireGuard 接口的监听端口会附加到其后。</ArgTableRow>
<ArgTableRow arg="client-keepalive" typ="time">与 persistent-keepalive 相同，但来自对端一侧。</ArgTableRow>
<ArgTableRow arg="client-listen-port" typ="num">WireGuard 隧道用于监听来自对端的传入流量以及作为传出数据包源端口的本地端口。</ArgTableRow>
<ArgTableRow arg="client-allowed-address" typ="multi { client-allowed-address: address (flags=46/)
 }">为客户端配置的 Allowed IPs。自 RouterOS 7.21 版本起可用。</ArgTableRow>
<ArgTableRow arg="client-mtu" typ="num">导入配置时为客户端设置的 MTU 值。</ArgTableRow>
<ArgTableRow arg="responder" typ="bool">指定对等端是连接的发起方还是仅作为响应方。用于作为客户端设备服务器的 WireGuard 设备。否则，路由器会反复尝试连接 endpoint-address 或 current-endpoint-address。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="current-endpoint-address" typ="address (flags=46)">来自对等端的已正确通过身份验证的数据包的最新源 IP 地址。</ArgTableRow>
<ArgTableRow arg="current-endpoint-port" typ="num">来自对等端的已正确通过身份验证的数据包的最新源 IP 端口。</ArgTableRow>
<ArgTableRow arg="rx" typ="num">从对端接收的总字节数。</ArgTableRow>
<ArgTableRow arg="tx" typ="num">向对端发送的总字节数。</ArgTableRow>
<ArgTableRow arg="last-handshake" typ="time">自上次成功握手后经过的时间，单位为秒。</ArgTableRow>
</ArgTable>
