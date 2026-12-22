---
sidebar_key: "cli-reference/ip/dns/cache/all"
sidebar_position: 1
title: "all"
source: https://manual.mikrotik.com/docs/cli-reference/ip/dns/cache/all
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## ip/dns/cache/all 
**类型：** 目录

DNS 缓存中的所有记录，包括路由器为静态条目创建的 PTR 记录，以及解析器内部保留的记录。概述请参阅 [DNS](../../../../network-management.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="S" typ="static">该记录来自 [`/ip/dns/static`](../static.md) 中的静态条目，例如为静态 `A` 或 `AAAA` 条目创建的 PTR 记录。</ArgTableRow>
<ArgTableRow arg="N" typ="negative">缓存的否定应答：名称或记录类型不存在。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">记录的域名。</ArgTableRow>
<ArgTableRow arg="type" typ="enum (A | NS | MD | MF | CNAME | SOA | MB | MG | MR | NULL | WKS | PTR | HINFO | MINFO | MX | TXT | AAAA | SRV) { A:1, NS:2, MD:3, MF:4, CNAME:5, SOA:6, MB:7, MG:8, MR:9, NULL:10, WKS:11, PTR:12, HINFO:13, MINFO:14, MX:15, TXT:16, AAAA:28, SRV:33 }">记录类型。</ArgTableRow>
<ArgTableRow arg="data" typ="alt { address: ipAddr
, name: string
, info: composite { rmail: string
, email: string
 }
, mx: composite { preference: num
, exchange: string
 }
, srv: composite { port: num
, target: string
 }
, soa-mname: string
, address6: ip6Addr
 }">记录的地址数据，例如 `A` 记录的地址或 `PTR` 记录的目标名称。</ArgTableRow>
<ArgTableRow arg="ttl" typ="time">缓存中记录到期前的剩余时间。</ArgTableRow>
<ArgTableRow arg="responsible" typ="string">区域管理员的电子邮件地址，来自 `SOA` 记录。</ArgTableRow>
<ArgTableRow arg="serial" typ="num">区域的序列号，来自 `SOA` 记录。</ArgTableRow>
<ArgTableRow arg="refresh" typ="num">区域的刷新间隔，单位为秒，取自 `SOA` 记录。</ArgTableRow>
<ArgTableRow arg="retry" typ="num">区域的重试间隔，单位为秒，取自 `SOA` 记录。</ArgTableRow>
<ArgTableRow arg="expire" typ="num">区域的过期时间，单位为秒，取自 `SOA` 记录。</ArgTableRow>
<ArgTableRow arg="minimum" typ="num">区域的最小 TTL，单位为秒，取自 `SOA` 记录。</ArgTableRow>
</ArgTable>
