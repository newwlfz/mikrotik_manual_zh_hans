---
sidebar_key: "cli-reference/ip/socks/access"
sidebar_position: 1
title: "access"
source: https://manual.mikrotik.com/docs/cli-reference/ip/socks/access
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/socks/access 
**类型：** Directory

服务器在连接请求的目标地址之前评估访问控制列表。按顺序检查规则，第一个匹配的规则决定结果。不匹配任何规则的请求会被允许，因此空列表允许所有请求，限制性列表需要在末尾添加一条 `deny` 规则。有关详细信息，请参阅 [SOCKS](/docs/network-management)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled。不使用该规则。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="src-address" typ="super { !
, alt-address: alt { range: ipRange
, src-ipv6: ip6Prefix
 }
 }">请求方 SOCKS 客户端的地址或子网。未设置时匹配任意。</ArgTableRow>
<ArgTableRow arg="src-port" typ="super { !
, min: num [0 .. 65535]
, [max] -num [0 .. 65535]
 }">客户端连接的源 TCP 端口。未设置时匹配任意。</ArgTableRow>
<ArgTableRow arg="dst-address" typ="super { !
, alt-address: alt { range: ipRange
, dst-ipv6: ip6Prefix
, dst-domain: string
 }
 }">客户端请求的目标：IP 地址、地址范围或域名。域名仅匹配按名称请求该目标的客户端（SOCKS5 域名地址类型）。[`socksify`](/docs/cli-reference/ip/socksify) 客户端始终按 IP 地址请求，因此域名规则不会匹配经 socksify 处理的流量。</ArgTableRow>
<ArgTableRow arg="dst-port" typ="super { !
, min: num [0 .. 65535]
, [max] -num [0 .. 65535]
 }">请求的目标端口或端口范围，例如 `21` 或 `1024-65535`。未设置时匹配任意端口。</ArgTableRow>
<ArgTableRow arg="action" typ="enum (deny | allow) { deny:0, allow:1 }">
服务器对匹配请求的处理方式。
- `allow`（默认）- 将连接转发到目标。
- `deny` - 拒绝连接。
</ArgTableRow>
</ArgTable>
