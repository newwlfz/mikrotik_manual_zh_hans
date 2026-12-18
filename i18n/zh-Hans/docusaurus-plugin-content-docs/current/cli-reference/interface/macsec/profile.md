---
sidebar_key: "cli-reference/interface/macsec/profile"
sidebar_position: 2
title: "profile"
source: https://manual.mikrotik.com/docs/cli-reference/interface/macsec/profile
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-18T00:04:46.611Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## interface/macsec/profile
**条件：** !smips
**类型：** 目录

使用有序加密套件列表和密钥服务器选举优先级配置 MACsec 配置文件，然后将该配置文件分配给 MACsec 接口。有关密钥配置、加密算法选择和选举行为，请参阅 [MACsec](/docs/bridging-and-switching)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default">Marks the built-in default MACsec profile.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">Name of the MACsec profile.</ArgTableRow>
<ArgTableRow arg="ciphers" typ="multi { cipher: enum (aes-gcm-128 | aes-gcm-256 | aes-gcm-xpn-128 | aes-gcm-xpn-256)
 }" mandatory="1">
Ordered list of cipher suites permitted for MACsec negotiation. Custom profiles must specify this list; the built-in default profile uses `aes-gcm-128`. The key server selects the first common suite in its own profile order. If the peers have no common suite, forwarding does not start; inspect both peers because their status values can differ.

- `aes-gcm-128` - AES-GCM with a 128-bit key.
- `aes-gcm-xpn-128` - AES-GCM with a 128-bit key and extended packet numbering (XPN). XPN extends the packet-number space before Secure Association replacement is required; it does not provide an unlimited Secure Association lifetime.
</ArgTableRow>

<ArgTableRow arg="server-priority" typ="num">Priority used to elect the key server in a point-to-point connection. A lower numeric value takes precedence. If both peers have equal priority, the peer with the lower MAC address becomes key server. Accepted range: `0..255`. Default: `10`.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="default-name" typ="string">Name of the default MACsec profile used when an interface does not explicitly select another profile.</ArgTableRow>
</ArgTable>
