---
sidebar_key: "cli-reference/openflow"
title: "openflow"
source: https://manual.mikrotik.com/docs/cli-reference/openflow
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## openflow 
**软件包：** openflow
**类型：** Directory

此菜单列出 OpenFlow 客户端的配置。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该条目已禁用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">条目的参考名称</ArgTableRow>
<ArgTableRow arg="datapath-id" typ="super { number: num [0 .. 65535]
, [mac-address] /macAddr
 }">Datapath ID 由两部分组成（整数编号 [0..65535] 和 MAC 地址），以斜杠分隔。</ArgTableRow>
<ArgTableRow arg="version" typ="enum (default | 1 | 1.3)">
要使用的 OpenFlow 标准版本。
- `default`（默认）- 与控制器协商；对于 Faucet 为 1.3。
- `1` - OpenFlow 1.0。
- `1.3` - OpenFlow 1.3。
</ArgTableRow>
<ArgTableRow arg="passive-port" typ="num">OpenFlow 代理监听控制器连接的端口。默认值：`disabled`。</ArgTableRow>
<ArgTableRow arg="controllers" typ="object { contr: super { controler-protocol: enum (tcp | tls)
, [controller-address] /ip6Addr
, [controller-port] /num [1 .. 65535]
 }
 }">连接到控制器的配置。支持的协议为 **tcp** 和 **tls**。示例：`tcp/1.2.3.4/6654`。</ArgTableRow>
<ArgTableRow arg="certificate" typ="enum (none)" unset="1">[证书存储中的证书](/docs/authentication-authorization-accounting/certificates)。与 `verify-peer` 参数配合使用。</ArgTableRow>
<ArgTableRow arg="verify-peer" typ="enum (required | none | if-cert-present)" unset="1">根据路由器的[证书存储](/docs/authentication-authorization-accounting/certificates)验证对端身份。</ArgTableRow>
<ArgTableRow arg="isolate-controllers" typ="bool" unset="1">是否将已配置的控制器彼此隔离。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="openflow-fast-path-packets" typ="num">发送到快速路径的数据包数量。</ArgTableRow>
<ArgTableRow arg="openflow-fast-path-bytes" typ="num">发送到快速路径的字节数。</ArgTableRow>
</ArgTable>
