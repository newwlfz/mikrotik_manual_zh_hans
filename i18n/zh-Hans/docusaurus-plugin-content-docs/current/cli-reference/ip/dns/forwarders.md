---
sidebar_key: "cli-reference/ip/dns/forwarders"
sidebar_position: 3
title: "forwarders"
source: https://manual.mikrotik.com/docs/cli-reference/ip/dns/forwarders
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## ip/dns/forwarders 
**类型：** 目录

用于静态 `FWD` 条目的上游服务器命名组：将 [`/ip/dns/static`](./static.md) 中条目的 `forward-to` 设置为转发器名称。每个查询在 `dns-servers` 和 `doh-servers` 中依次选择下一台服务器（轮询）。无响应的服务器不会被跳过：分配给它的查询在 `query-total-timeout` 后会以 SERVFAIL 失败，因此仅列出可正常工作的服务器。示例请参阅 [DNS](../../../network-management.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">转发器已禁用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">转发器的名称，在静态 `FWD` 条目中用作 `forward-to`。</ArgTableRow>
<ArgTableRow arg="dns-servers" typ="multi { address (flags=46D)
 }">转发器的 DNS 服务器，以 IP 地址或 DNS 名称表示，例如 `dns-servers=1.1.1.1,8.8.8.8`。</ArgTableRow>
<ArgTableRow arg="doh-servers" typ="multi { string
 }">转发器的 DoH 服务器 URL，例如 `doh-servers=https://dns.google/dns-query`。路由器通过 `/ip/dns` 中的 `servers` 解析其主机名。</ArgTableRow>
<ArgTableRow arg="verify-doh-cert" typ="bool">该路由器是否依据 `/certificate` 和内置信任存储来验证 DoH 服务器的证书。证书不受信任的服务器会在日志中失败，并显示 `SSL: ssl: no trusted CA certificate found (6)`。该默认值与 `/ip/dns` 中的 `verify-doh-cert` 不同。默认值：yes。</ArgTableRow>
</ArgTable>
