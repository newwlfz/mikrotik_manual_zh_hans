---
sidebar_key: "cli-reference/interface/dot1x/client"
sidebar_position: 1
title: "client"
source: https://manual.mikrotik.com/docs/cli-reference/interface/dot1x/client
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/dot1x/client 
**Conditions:** !smips
**类型：** Directory

路由器作为 802.1X 请求方并向网络进行身份验证的端口。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">客户端的以太网接口。</ArgTableRow>
<ArgTableRow arg="eap-methods" typ="multi { method: enum (eap-tls | eap-ttls | eap-peap | eap-mschapv2) { eap-tls:13, eap-ttls:21, eap-peap:25, eap-mschapv2:26 }
 }" mandatory="1">客户端的 EAP 方法：`eap-mschapv2`、`eap-peap`、`eap-ttls`、`eap-tls`。可以列出多个方法。</ArgTableRow>
<ArgTableRow arg="identity" typ="string" mandatory="1">客户端的用户名。</ArgTableRow>
<ArgTableRow arg="password" typ="string">客户端的密码。与 `eap-tls` 一起使用时不需要。</ArgTableRow>
<ArgTableRow arg="anon-identity" typ="string">用于 `eap-peap` 和 `eap-ttls` 外部认证的名称。为空时使用 `identity`。</ArgTableRow>
<ArgTableRow arg="certificate" typ="enum (none)">带有私钥的客户端证书，用于 `eap-tls`。默认：`none`。</ArgTableRow>
<ArgTableRow arg="check-certificate" typ="enum (no | yes | yes-without-crl)">
当使用 `eap-peap`、`eap-ttls` 和 `eap-tls` 时，客户端是否验证 RADIUS 服务器的证书。`eap-mschapv2` 从不使用该功能。默认值：`yes`。
- `no` - 接受任意服务器证书。即使客户端不信任该颁发机构，认证仍可正常工作。
- `yes` - 证书必须由 `/certificate` 中受信任的颁发机构签署；当 `/certificate/settings` 中 `crl-use=yes` 时，客户端会拒绝已吊销的证书。
- `yes-without-crl` - 验证签发者，但即使 `crl-use=yes` 也会跳过吊销列表。
</ArgTableRow>

</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="status" typ="string">
- `authenticated` - 身份验证成功。
- `authenticating` - 已连接到认证器，身份验证正在进行中。
- `rejected` - 服务器拒绝了客户端。
- `disabled` - 客户端已禁用。
- `interface is down` - 接口未运行。
- `error` - 内部错误。
</ArgTableRow>
</ArgTable>
