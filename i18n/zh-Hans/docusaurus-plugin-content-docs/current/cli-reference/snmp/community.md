---
sidebar_key: "cli-reference/snmp/community"
sidebar_position: 1
title: "community"
source: https://manual.mikrotik.com/docs/cli-reference/snmp/community
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T19:20:21.960Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## snmp/community
**类型：** 目录

`/snmp/community` 菜单用于定义 SNMP 团体（community）：每个团体可读写哪些内容、允许来自哪些地址，以及处于哪个安全级别。团体名称在 SNMPv1 和 v2c 中用作密码，在 SNMPv3 中用作安全名称。与任何团体都不匹配的请求（名称错误或源地址错误）不会收到任何应答。代理设置请参阅 [`/snmp`](/docs/cli-reference/snmp/docs/cli-reference/snmp) 参考文档，示例请参阅 [SNMP 指南](/docs/diagnostics-monitoring-and-troubleshooting)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default">Default community. The router is created with one community, `public`, with read access from any address, until you change or remove it.</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">Disabled community. A disabled community does not answer requests; new communities are created enabled.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">Name of the community. For SNMPv1 and v2c it travels in clear text with every packet and works as the password; for SNMPv3 it is the security name. Default: `public`.</ArgTableRow>
<ArgTableRow arg="addresses" typ="object { address: alt { ipv6: ip6Prefix
, ip: ipPrefix
 }
 }">Source addresses or prefixes allowed to use this community. A request from any other address gets no reply. Default: `::/0` (any address).</ArgTableRow>
<ArgTableRow arg="security" typ="enum (none | authorized | private) { none:0, authorized:1, private:2 }">
Security level the community requires.
- `none` (default) - No authentication and no encryption (noAuthNoPriv); the community name alone grants access.
- `authorized` - SNMPv3 authentication required (authNoPriv); v1 and v2c requests are not answered.
- `private` - SNMPv3 authentication and encryption required (authPriv); v1 and v2c requests are not answered.
</ArgTableRow>
<ArgTableRow arg="read-access" typ="bool">Whether requests may read MIB values. Default: yes.</ArgTableRow>
<ArgTableRow arg="write-access" typ="bool">Whether requests may change the router: set the system identity, run scripts and reboot. A write community is a powerful credential, so keep its name hard to guess and its `addresses` narrow. Default: no.</ArgTableRow>
<ArgTableRow arg="denied-oids" typ="multi { array-id, oid: string
 }">OIDs or subtrees that this community cannot read. A direct GET of a blacklisted OID returns no-such-object and a walk skips the blocked subtree, so a monitoring tool's poll does not fail. Several OIDs can be given as a comma-separated list. The setting is per community. Default: empty (everything the agent implements is readable).</ArgTableRow>
<ArgTableRow arg="authentication-protocol" typ="enum (MD5 | SHA1 | SHA256 | SHA384 | SHA512) { MD5:0, SHA1:1, SHA256:2, SHA384:3, SHA512:4 }">
Authentication protocol for SNMPv3 with `security=authorized` or `private`; all clients of the community must use it.
- `MD5` (default)
- `SHA1`
- `SHA256`
- `SHA384`
- `SHA512`
</ArgTableRow>
<ArgTableRow arg="encryption-protocol" typ="enum (DES | AES | AES256)">
Encryption protocol for SNMPv3 with `security=private`.
- `DES` (default)
- `AES` - AES-128, defined in RFC 3826.
- `AES256` - AES-256.
</ArgTableRow>
<ArgTableRow arg="authentication-password" typ="string">Password for SNMPv3 authentication, at least 8 characters. Sensitive; see the [list of menus with sensitive parameters](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters).</ArgTableRow>
<ArgTableRow arg="encryption-password" typ="string">Password for SNMPv3 encryption, at least 8 characters. Sensitive; see the [list of menus with sensitive parameters](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters).</ArgTableRow>
</ArgTable>
