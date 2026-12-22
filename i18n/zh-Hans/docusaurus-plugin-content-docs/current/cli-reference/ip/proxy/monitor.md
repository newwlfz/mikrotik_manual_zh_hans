---
sidebar_key: "cli-reference/ip/proxy/monitor"
sidebar_position: 9
title: "monitor"
source: https://manual.mikrotik.com/docs/cli-reference/ip/proxy/monitor
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## ip/proxy/monitor 
**类型：** 命令

显示 Web Proxy 的状态和计数器。添加 `once` 进行单次读取，例如 `/ip/proxy/monitor once`。概述请参阅 [Web Proxy](../../../network-management/proxy/web-proxy.md)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="status" typ="enum (stopped | running | invalid-address | building-cache | passthrough) { stopped:0, running:1, invalid-address:4, building-cache:5 }">
State of the proxy, for example:
- `running` - The proxy is enabled and serves requests.
- `stopped` - The proxy is disabled.
</ArgTableRow>
<ArgTableRow arg="uptime" typ="time">Time since the proxy started.</ArgTableRow>
<ArgTableRow arg="client-connections" typ="num">Open connections from clients.</ArgTableRow>
<ArgTableRow arg="server-connections" typ="num">Open connections to servers.</ArgTableRow>
<ArgTableRow arg="requests" typ="num">Number of requests the proxy received.</ArgTableRow>
<ArgTableRow arg="hits" typ="num">Number of requests answered from the cache.</ArgTableRow>
<ArgTableRow arg="cache-used" typ="num">Size of the objects in the cache, in KiB.</ArgTableRow>
<ArgTableRow arg="total-ram-used" typ="num"></ArgTableRow>
<ArgTableRow arg="received-from-servers" typ="num">Data received from servers, in KiB.</ArgTableRow>
<ArgTableRow arg="sent-to-clients" typ="num">Data sent to clients, in KiB.</ArgTableRow>
<ArgTableRow arg="hits-sent-to-clients" typ="num">Data sent to clients from the cache, in KiB.</ArgTableRow>
</ArgTable>
