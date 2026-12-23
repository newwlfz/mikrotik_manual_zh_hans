---
sidebar_key: "cli-reference/tool/speed-test"
sidebar_position: 23
title: "speed-test"
source: https://manual.mikrotik.com/docs/cli-reference/tool/speed-test
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## tool/speed-test 
**类型：** Command

一次运行即可测量到另一台 MikroTik 路由器的链路：Ping 往返时间、抖动和丢包，随后通过远程路由器的带宽测试服务器（`/tool/bandwidth-server`）测量 TCP 和 UDP 双向吞吐量。测试分五个部分执行，每部分时长为 `test-duration`，各部分之间间隔约一秒，并在吞吐量结果旁显示路由器的 CPU 负载。远程路由器须启用该服务器、包含一个属于具有 `test` 和 `winbox` 策略的用户组的用户，并配置允许 TCP 端口 2000 和该服务器 UDP 端口的防火墙。须启用 Device-mode 功能 `bandwidth-test`。示例请参阅 [速度测试](/docs/cli-reference/tool/speed-test)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="address (flags=46viD)">运行带宽测试服务器的远程路由器的 IPv4 或 IPv6 地址。使用要测量的路径上的地址，例如测试 VPN 时使用其隧道地址。</ArgTableRow>
<ArgTableRow arg="connection-count" typ="num">测试中 TCP 部分使用的 TCP 连接数，`1..255`。远程服务器的会话列表将其显示为 `tcp-connection-count`。默认值：20；如果运行测试的路由器具有超过 20 个 CPU 核心，则默认值为其 CPU 核心数（例如 64 核路由器上为 64）。</ArgTableRow>
<ArgTableRow arg="test-duration" typ="time">测试的五个部分各自的持续时间，至少为 5 秒。路由器在各部分之间暂停约 1 秒，因此默认测试耗时约 55 秒。默认值：10s。</ArgTableRow>
<ArgTableRow arg="user" typ="string">远程路由器上的用户名。其所属用户组需要 `test` 和 `winbox` 策略，默认的 `read` 和 `full` 组即包含这些策略。如果不指定 `user`，命令不会发送用户名，并且每条吞吐量行都会显示 `authentication failed`，除非服务器设置了 `authenticate=no`。用户的 `address` 设置不会限制带宽测试登录；服务器的 `allowed-addresses4` 和 `allowed-addresses6` 会限制哪些路由器可以连接。</ArgTableRow>
<ArgTableRow arg="password" typ="string">远程路由器上 `user` 的密码。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="status" typ="string">
正在运行的测试部分：
- `ping` - 通过 Ping 测量延迟、抖动和丢包。
- `tcp download` - 从远程路由器到本路由器的 TCP 测试。
- `tcp upload` - 从本路由器到远程路由器的 TCP 测试。
- `udp download` - 从远程路由器到本路由器的 UDP 测试。
- `udp upload` - 从本路由器到远程路由器的 UDP 测试。
- `done` - 测试已结束。
</ArgTableRow>
<ArgTableRow arg="time-remaining" typ="time">距离测试结束剩余的时间。</ArgTableRow>
<ArgTableRow arg="ping-min-avg-max" typ="string">Ping 的最短、平均和最长往返时间。Ping 部分每秒发送 20 个 ICMP echo 请求。</ArgTableRow>
<ArgTableRow arg="jitter-min-avg-max" typ="string">Ping 之间往返时间的变化：最小值、平均值和最大值。</ArgTableRow>
<ArgTableRow arg="loss" typ="string">丢失 Ping 的百分比，后跟丢失和发送的 Ping 数量，例如 `0% (0/100)`。</ArgTableRow>
<ArgTableRow arg="tcp-download" typ="string">从远程路由器到本路由器的 TCP 吞吐量，并显示 `local-cpu-load`，即本路由器的 CPU 负载。当远程服务器拒绝该用户时，显示 `authentication failed`。</ArgTableRow>
<ArgTableRow arg="tcp-upload" typ="string">从本路由器到远程路由器的 TCP 吞吐量，并显示 `local-cpu-load` 和 `remote-cpu-load`，分别为本路由器和远程路由器的 CPU 负载。当远程服务器拒绝该用户时，显示 `authentication failed`。</ArgTableRow>
<ArgTableRow arg="udp-download" typ="string">从远程路由器到此路由器的 UDP 吞吐量，包含 `local-cpu-load` 和 `remote-cpu-load`。当远程服务器拒绝该用户时，显示 `authentication failed`。</ArgTableRow>
<ArgTableRow arg="udp-upload" typ="string">从此路由器到远程路由器的 UDP 吞吐量，包含 `local-cpu-load` 和 `remote-cpu-load`。当远程服务器拒绝该用户时，显示 `authentication failed`。</ArgTableRow>
</ArgTable>
