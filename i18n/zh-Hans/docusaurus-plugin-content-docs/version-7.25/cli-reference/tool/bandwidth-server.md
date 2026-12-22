---
title: "bandwidth-server"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/tool/bandwidth-server
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## tool/bandwidth-server
**类型：** 设置目录

带宽测试服务器的设置，该服务器响应其他 RouterOS 设备使用 [`/tool/bandwidth-test`](./bandwidth-test.md) 和 [`/tool/speed-test`](./speed-test.md) 发起的测试。该服务器在 TCP 端口 2000 上监听（`/ip/service` 中的 `btest` 条目），并在从 `allocate-udp-ports-from` 起的 UDP 端口上发送和接收测试数据。正在运行的测试列在 [`session`](./bandwidth-server/session.md) 中。仅当 `bandwidth-test` 设备模式启用时，该服务器才工作（请参阅 [设备模式](../../system-information-and-utilities/device-mode.md)）。请参阅 [带宽测试](../../diagnostics-monitoring-and-troubleshooting/bandwidth-test.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="bool">服务器是否响应测试。默认：yes。</ArgTableRow>
<ArgTableRow arg="authenticate" typ="bool">客户端是否必须使用其用户组拥有 `test` 和 `winbox` 策略的用户登录（请参阅 [`/user/group`](/docs/user/group)）。设为 `no` 时，任何能访问 TCP 端口 2000 的用户都可以运行会加重路由器及其链路负载的测试；不要让可从互联网访问的路由器关闭此选项。默认：yes。</ArgTableRow>
<ArgTableRow arg="allocate-udp-ports-from" typ="num">UDP 端口范围的起始端口。服务器和客户端从该端口向上分配用于测试数据的 UDP 端口，例如：服务器使用 2192，客户端的 20 个流使用 2448 到 2467；防火墙必须在两个方向上允许 UDP 访问这些端口。范围 `1000..64000`。默认：2000。</ArgTableRow>
<ArgTableRow arg="max-sessions" typ="num">最大同时测试数。计数的是测试数，而不是其连接数。当运行的测试达到此数量时，新测试将得到 `can not connect`。单个测试使用的连接数也不能超过此值：当 `max-sessions=1` 时，只能运行 `connection-count=1` 的测试。范围 `1..1000`。默认：100。</ArgTableRow>
<ArgTableRow arg="allowed-addresses4" typ="object { address: ipPrefix
 }">允许运行测试的客户端的 IPv4 地址或前缀。留空则允许所有客户端。不在列表中的客户端会收到 `can not connect`。使用此列表限制客户端：用户自身的 `address` 设置不会限制带宽测试登录。默认：空。</ArgTableRow>
<ArgTableRow arg="allowed-addresses6" typ="object { address: ip6Prefix
 }">允许运行测试的客户端的 IPv6 地址或前缀，与 `allowed-addresses4` 相同。默认：空。</ArgTableRow>
</ArgTable>
