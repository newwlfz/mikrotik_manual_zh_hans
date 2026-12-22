---
sidebar_key: "cli-reference/ip/hotspot/setup"
sidebar_position: 8
title: "setup"
source: https://manual.mikrotik.com/docs/cli-reference/ip/hotspot/setup
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/hotspot/setup
**类型：** 命令

`/ip/hotspot/setup` 命令会询问下列问题，并创建 HotSpot 服务器、其服务器配置、第一个用户；若缺少 IP 地址、IP 池、DHCP Server 或伪装规则，也会一并创建。请参阅 [HotSpot](../../../authentication-authorization-accounting/hotspot-captive-portal.md) 指南。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="alt { interface1: iface_enum
, interface2: iface_enum
 }">问题 `hotspot interface`：客户端所在的接口。</ArgTableRow>
<ArgTableRow arg="address" typ="composite { address: ipAddr
, netmask: num
 }">问题 `local address of network`：路由器在 HotSpot 接口上的地址（含掩码）。将提供该接口已有的地址。</ArgTableRow>
<ArgTableRow arg="masq" typ="bool">问题 `masquerade network`：`yes` 会为 HotSpot 网络添加一条 `action=masquerade` 的源 NAT 规则。</ArgTableRow>
<ArgTableRow arg="pool" typ="multi { range: composite { min: ipAddr
, max: ipAddr
 }
 }">问题 `address pool of network`：客户端的地址范围。</ArgTableRow>
<ArgTableRow arg="ssl-cert" typ="enum (import-other-certificate | none) { import-other-certificate:0, none:0xffffffff }">问题 `select certificate`：用于 `https` 登录方法的证书。`none` - 不使用 HTTPS 登录。</ArgTableRow>
<ArgTableRow arg="passphrase" typ="string">导入证书时，私钥的密码短语。</ArgTableRow>
<ArgTableRow arg="smtp-server" typ="ipAddr">问题 `ip address of smtp server`：客户端的 SMTP 连接所重定向到的服务器。`0.0.0.0` - 不重定向。</ArgTableRow>
<ArgTableRow arg="use-dnscache" typ="bool">是否使用路由器的 DNS 缓存。</ArgTableRow>
<ArgTableRow arg="dns-server" typ="multi { address: ipAddr
 }">问题 `dns servers`：路由器的 DNS 服务器。该值写入 `/ip/dns`。</ArgTableRow>
<ArgTableRow arg="dns-name" typ="string">问题 `dns name`：登录页面的 DNS 名称。留空则使用 IP 地址。</ArgTableRow>
<ArgTableRow arg="username" typ="string">问题 `name of local hotspot user`：第一个用户的名称。</ArgTableRow>
<ArgTableRow arg="password" typ="string">问题 `password for the user`：第一个用户的密码。</ArgTableRow>
</ArgTable>
