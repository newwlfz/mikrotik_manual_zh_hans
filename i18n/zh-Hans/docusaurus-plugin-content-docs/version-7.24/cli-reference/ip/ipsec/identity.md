---
title: "identity"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/ip/ipsec/identity
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/ipsec/identity
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="peer" typ="enum" mandatory="1"></ArgTableRow>
<ArgTableRow arg="auth-method" typ="enum (pre-shared-key | digital-signature | eap | eap-radius | pre-shared-key-xauth | rsa-key | rsa-signature-hybrid)"></ArgTableRow>
<ArgTableRow arg="eap-methods" typ="multi { array-id, method: enum (eap-tls | eap-ttls | eap-peap | eap-mschapv2)
 }">EAP 方法</ArgTableRow>
<ArgTableRow arg="mode-config" typ="enum (none)"></ArgTableRow>
<ArgTableRow arg="notrack-chain" typ="string">为动态策略添加动态 raw notrack 规则</ArgTableRow>
<ArgTableRow arg="my-id" typ="alt { string: composite { type: enum (fqdn | user-fqdn | key-id)
, data: string
 }
, address: composite { type: enum (address)
, data: alt { ipv6: ip6Addr
, ip: ipAddr
 }
 }
, other: enum (auto | dn)
 }"></ArgTableRow>
<ArgTableRow arg="remote-id" typ="alt { string: composite { type: enum (fqdn | user-fqdn | key-id)
, data: string
 }
, address: composite { type: enum (address)
, data: alt { ipv6: ip6Addr
, ip: ipAddr
 }
 }
, auto: enum (auto | ignore | dn)
 }"></ArgTableRow>
<ArgTableRow arg="match-by" typ="enum (remote-id | certificate)">响应方的身份查找方法</ArgTableRow>
<ArgTableRow arg="key" typ="enum ()">用于 raw RSA 认证的密钥（仅 ike1）</ArgTableRow>
<ArgTableRow arg="remote-key" typ="enum ()">用于原始 RSA 认证的远程密钥（仅 ike1）</ArgTableRow>
<ArgTableRow arg="secret" typ="string">预共享密钥密文</ArgTableRow>
<ArgTableRow arg="certificate" typ="multi { array-id, certificate: enum
 }">本地证书</ArgTableRow>
<ArgTableRow arg="remote-certificate" typ="enum (none) { none:-1 }">对端未发送证书时使用此证书</ArgTableRow>
<ArgTableRow arg="username" typ="string">EAP 或 XAuth 用户</ArgTableRow>
<ArgTableRow arg="password" typ="string">EAP 或 XAuth 密码</ArgTableRow>
<ArgTableRow arg="generate-policy" typ="enum (no | port-override | port-strict)"></ArgTableRow>
<ArgTableRow arg="policy-template-group" typ="enum"></ArgTableRow>
</ArgTable>
