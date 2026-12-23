---
sidebar_key: "cli-reference/interface/macsec/profile"
sidebar_position: 2
title: "profile"
source: https://manual.mikrotik.com/docs/cli-reference/interface/macsec/profile
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/macsec/profile 
**Conditions:** !smips
**类型：** Directory

使用有序加密套件列表和密钥服务器选举优先级配置 MACsec 配置文件，然后将该配置文件分配给 MACsec 接口。有关密钥配置、加密算法选择和选举行为，请参阅 [MACsec](/docs/bridging-and-switching)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default">标记内置的默认 MACsec 配置文件。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">MACsec 配置文件的名称。</ArgTableRow>
<ArgTableRow arg="ciphers" typ="multi { cipher: enum (aes-gcm-128 | aes-gcm-256 | aes-gcm-xpn-128 | aes-gcm-xpn-256)
 }" mandatory="1">
MACsec 协商允许的密码套件有序列表。自定义配置文件必须指定此列表；内置默认配置文件使用 `aes-gcm-128`。密钥服务器按自身配置文件中的顺序选择第一个双方共有的套件。如果对等方没有共有的套件，转发不会启动；请检查双方，因为双方的状态值可能不同。
- `aes-gcm-128` - 使用 128 位密钥的 AES-GCM。
- `aes-gcm-xpn-128` - 使用 128 位密钥和扩展数据包编号（XPN）的 AES-GCM。XPN 扩展了数据包编号空间，从而推迟了需要替换安全关联的时间；它并不会让安全关联无限期存在。
</ArgTableRow>

<ArgTableRow arg="server-priority" typ="num">用于在点对点连接中选举密钥服务器的优先级。数值越小优先级越高。如果两个对等方的优先级相同，则 MAC 地址较小的对等方成为密钥服务器。可接受范围：`0..255`。默认值：`10`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="default-name" typ="string">当接口未显式选择其他配置文件时使用的默认 MACsec 配置文件的名称。</ArgTableRow>
</ArgTable>
