---
sidebar_key: "cli-reference/tool/dns-update"
sidebar_position: 5
title: "dns-update"
source: https://manual.mikrotik.com/docs/cli-reference/tool/dns-update
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## tool/dns-update
**类型：** 命令

向区域的权威 DNS 服务器发送一次动态 DNS 更新（RFC 2136），该更新使用 TSIG hmac-md5 密钥签名，并将该区域中的名称指向一个 IPv4 地址。该更新替换该名称的 A 记录。服务器接受更新时，该命令不输出任何内容。请参阅 [DNS 更新](../../diagnostics-monitoring-and-troubleshooting/dynamic-dns.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="dns-server" typ="ipAddr">`zone` 的权威 DNS 服务器的 IPv4 地址。更新通过其 TCP 端口 53 进行。</ArgTableRow>
<ArgTableRow arg="zone" typ="string">保存该名称的 DNS 区域，例如 `example.com`。</ArgTableRow>
<ArgTableRow arg="name" typ="string">要更新的名称，相对于 `zone`：`name=office` 与 `zone=example.com` 搭配可更新 `office.example.com`。如果再次添加完整名称到该区域，而名称带有结尾的点，则会失败并报错 `failure: bad name`。</ArgTableRow>
<ArgTableRow arg="address" typ="multi { addr: ipAddr
 }">该名称的 A 记录所用的 IPv4 地址。必填。仅接受一个地址（`failure: only one address allowed`），IPv6 地址会被拒绝。</ArgTableRow>
<ArgTableRow arg="key-name" typ="string">TSIG 密钥的名称，与 DNS 服务器上配置的一致。若未配置 `key-name` 和 `key`，则更新以未签名方式发送。</ArgTableRow>
<ArgTableRow arg="key" typ="string">TSIG 密钥的密钥，采用 base64 编码，与 DNS 服务器上配置的一致。算法为 hmac-md5。请将该值放在引号中，因为 base64 值可能以 `=` 结尾。</ArgTableRow>
<ArgTableRow arg="ttl" typ="num">记录的生存时间，单位为秒。对于会变化的地址，请使用较短的值，例如 `300`。默认值：86400。</ArgTableRow>
</ArgTable>
