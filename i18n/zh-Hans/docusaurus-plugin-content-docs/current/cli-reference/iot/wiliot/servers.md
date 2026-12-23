---
sidebar_key: "cli-reference/iot/wiliot/servers"
title: "servers"
source: https://manual.mikrotik.com/docs/cli-reference/iot/wiliot/servers
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## iot/wiliot/servers 
**软件包：** iot
**类型：** 目录

Wiliot 网关可连接的 MQTT 服务器。请参阅 [Wiliot](../../../internet-of-things.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">服务器名称。</ArgTableRow>
<ArgTableRow arg="address" typ="string" mandatory="1">MQTT 服务器的 IP 地址或域名。</ArgTableRow>
<ArgTableRow arg="port" typ="num">MQTT 服务器的 TCP 端口。</ArgTableRow>
<ArgTableRow arg="ssl" typ="bool">是否使用 SSL 连接服务器。</ArgTableRow>
<ArgTableRow arg="certificate" typ="enum (none)">用于 SSL 连接的证书存储中的证书（如果服务器需要）。</ArgTableRow>
</ArgTable>
