---
sidebar_key: "cli-reference/snmp/community"
sidebar_position: 1
title: "community"
source: https://manual.mikrotik.com/docs/cli-reference/snmp/community
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## snmp/community 
**类型：** Directory

`/snmp/community` 菜单用于定义 SNMP 团体（community）：每个团体可读写哪些内容、允许来自哪些地址，以及处于哪个安全级别。团体名称在 SNMPv1 和 v2c 中用作密码，在 SNMPv3 中用作安全名称。与任何团体都不匹配的请求（名称错误或源地址错误）不会收到任何应答。代理设置请参阅 [`/snmp`](/docs/cli-reference/snmp/docs/cli-reference/snmp) 参考文档，示例请参阅 [SNMP 指南](/docs/diagnostics-monitoring-and-troubleshooting)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default">默认团体。路由器创建时会带有一个团体 `public`，允许从任意地址进行读取访问，直到更改或删除该团体。</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">禁用的团体。禁用的团体不响应请求；新建团体默认启用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">团体的名称。对于 SNMPv1 和 v2c，它随每个数据包以明文传输，并充当密码；对于 SNMPv3，它是安全名称。默认值：`public`。</ArgTableRow>
<ArgTableRow arg="addresses" typ="object { address: alt { ipv6: ip6Prefix
, ip: ipPrefix
 }
 }">允许使用该团体的源地址或前缀。来自其他地址的请求不会得到回复。默认值：`::/0`（任意地址）。</ArgTableRow>
<ArgTableRow arg="security" typ="enum (none | authorized | private) { none:0, authorized:1, private:2 }">
该团体所需的安全级别。
- `none`（默认）- 不进行认证也不加密（noAuthNoPriv）；仅凭团体名称即可获得访问权限。
- `authorized` - 需要 SNMPv3 认证（authNoPriv）；不响应 v1 和 v2c 请求。
- `private` - 需要 SNMPv3 认证和加密（authPriv）；不响应 v1 和 v2c 请求。
</ArgTableRow>
<ArgTableRow arg="read-access" typ="bool">请求是否可以读取 MIB 值。默认：yes。</ArgTableRow>
<ArgTableRow arg="write-access" typ="bool">请求是否可以更改路由器：设置系统标识、运行脚本和重启。写团体是权限很大的凭据，因此应使其名称难以猜测，并将其 `addresses` 范围保持狭窄。默认：no。</ArgTableRow>
<ArgTableRow arg="denied-oids" typ="multi { array-id, oid: string
 }">该团体无法读取的 OID 或子树。直接 GET 被列入黑名单的 OID 会返回 no-such-object，而遍历会跳过被阻止的子树，因此监控工具的轮询不会失败。多个 OID 可以用逗号分隔的列表形式给出。该设置按团体生效。默认：empty（代理实现的所有内容均可读取）。</ArgTableRow>
<ArgTableRow arg="authentication-protocol" typ="enum (MD5 | SHA1 | SHA256 | SHA384 | SHA512) { MD5:0, SHA1:1, SHA256:2, SHA384:3, SHA512:4 }">
SNMPv3 在 `security=authorized` 或 `private` 时使用的认证协议；该团体的所有客户端都必须使用此协议。
- `MD5`（默认）
- `SHA1`
- `SHA256`
- `SHA384`
- `SHA512`
</ArgTableRow>
<ArgTableRow arg="encryption-protocol" typ="enum (DES | AES | AES256)">
SNMPv3 在 `security=private` 时使用的加密协议。
- `DES`（默认）
- `AES` - AES-128，定义于 RFC 3826。
- `AES256` - AES-256。
</ArgTableRow>
<ArgTableRow arg="authentication-password" typ="string">SNMPv3 认证密码，至少 8 个字符。敏感参数；请参阅[含敏感参数的菜单列表](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)。</ArgTableRow>
<ArgTableRow arg="encryption-password" typ="string">SNMPv3 加密密码，至少 8 个字符。敏感参数；请参阅[含敏感参数的菜单列表](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)。</ArgTableRow>
</ArgTable>
