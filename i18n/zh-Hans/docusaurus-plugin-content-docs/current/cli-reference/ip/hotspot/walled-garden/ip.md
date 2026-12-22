---
sidebar_key: "cli-reference/ip/hotspot/walled-garden/ip"
sidebar_position: 1
title: "ip"
source: https://manual.mikrotik.com/docs/cli-reference/ip/hotspot/walled-garden/ip
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/hotspot/walled-garden/ip 
**类型：** 目录

`/ip/hotspot/walled-garden/ip` 菜单按地址、协议和端口列出设备在登录前可发送的数据包。每条规则都会作为动态规则添加到防火墙中。请参阅 [HotSpot](../../../../authentication-authorization-accounting/hotspot-captive-portal.md) 指南。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该规则已禁用。</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">该规则无效。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="server" typ="super { !
, server: enum
 }">规则适用的 HotSpot 服务器。</ArgTableRow>
<ArgTableRow arg="src-address" typ="super { !
, range: ipRange
 }">客户端的 IP 地址。</ArgTableRow>
<ArgTableRow arg="dst-address" typ="super { !
, range: ipRange
 }">目标 IP 地址。</ArgTableRow>
<ArgTableRow arg="dst-host" typ="string">目标主机名。路由器会添加一条动态规则，其中包含该名称解析得到的地址。</ArgTableRow>
<ArgTableRow arg="protocol" typ="super { !
, protocol: enum ()
 }">IP 协议。</ArgTableRow>
<ArgTableRow arg="dst-port" typ="super { !
, min: num [0 .. 65535]
, [max] -num [0 .. 65535]
 }">目标端口或端口范围。</ArgTableRow>
<ArgTableRow arg="src-address-list" typ="super { !
, address-list: enum
 }">包含客户端地址的防火墙地址列表。</ArgTableRow>
<ArgTableRow arg="dst-address-list" typ="super { !
, address-list: enum
 }">包含目标地址的防火墙地址列表。</ArgTableRow>
<ArgTableRow arg="action" typ="enum (accept | drop | reject) { accept:0, drop:10, reject:11 }">`accept` - 数据包无需登录即可通过。`drop` - 数据包被丢弃。`reject` - 数据包被丢弃，并向客户端发送 ICMP 报文。</ArgTableRow>
</ArgTable>
