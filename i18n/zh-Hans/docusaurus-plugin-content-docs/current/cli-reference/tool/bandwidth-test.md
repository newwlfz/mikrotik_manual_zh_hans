---
sidebar_key: "cli-reference/tool/bandwidth-test"
sidebar_position: 3
title: "bandwidth-test"
source: https://manual.mikrotik.com/docs/cli-reference/tool/bandwidth-test
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## tool/bandwidth-test 
**类型：** Command

对另一台 RouterOS 设备的带宽测试服务器运行带宽测试（[`/tool/bandwidth-server`](/docs/cli-reference/tool/bandwidth-server)），每秒打印一次结果，直到 `duration` 结束或手动停止。该测试在单向或双向发送 TCP 或 UDP 流量；服务器必须已启用，且可通过 TCP 端口 2000 和从其 `allocate-udp-ports-from` 开始的 UDP 端口访问，并必须开启 `bandwidth-test` Device mode（参见 [Device mode](/docs/cli-reference/system/device-mode)）。服务器在 [`/tool/bandwidth-server/session`](/docs/cli-reference/tool/bandwidth-server/session) 中列出正在运行的测试。如需在一次运行中测量延迟和 TCP 与 UDP 的两个方向，请使用 [`/tool/speed-test`](/docs/cli-reference/tool/speed-test)。参见 [带宽测试](/docs/cli-reference/tool/bandwidth-test)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="address (flags=46viD)">服务器的 IPv4 或 IPv6 地址。链路本地 IPv6 地址需要指定接口，例如 `fe80::1%ether1`。</ArgTableRow>
<ArgTableRow arg="protocol" typ="enum (udp | tcp) { udp:0, tcp:1 }">
发送的流量：
- `udp`（默认）- 发送 `local-udp-tx-size` 和 `remote-udp-tx-size` 字节的 UDP 数据包；接收端统计丢失的数据包。
- `tcp` - TCP 连接（`connection-count`）；TCP 根据路径自适应调整速率。
</ArgTableRow>
<ArgTableRow arg="local-udp-tx-size" typ="range">客户端发送的 UDP 数据包大小，以整个 IP 数据包的字节数计：1500 表示发送 1472 字节的 UDP 载荷。在 IPv4 上，低于 52 的值会失败并显示 `failure: size too small`。范围 `28..64000`。默认：1500。</ArgTableRow>
<ArgTableRow arg="remote-udp-tx-size" typ="range">服务器发送的 UDP 数据包大小，采用与 `local-udp-tx-size` 相同的计数方式。默认：1500。</ArgTableRow>
<ArgTableRow arg="direction" typ="enum (receive | transmit | both) { receive:0x00000100, transmit:0x00000200, both:0x00000300 }">
哪一侧发送：
- `receive`（默认）：服务器发送，客户端接收（`rx-*` 值）。
- `transmit`：客户端发送，服务器接收（`tx-*` 值）。
- `both`：双方同时发送。
</ArgTableRow>
<ArgTableRow arg="connection-count" typ="num">测试使用的 TCP 连接数，或使用各自端口的 UDP 流数量。范围 `1..255`。默认：20；在核心数超过 20 的路由器上，默认值为 CPU 核心数。</ArgTableRow>
<ArgTableRow arg="local-tx-speed" typ="num">客户端发送的最大速率，单位为比特每秒（支持 `50M` 这类后缀）。如果不设置，客户端会以尽可能快的速度发送：无限制的 UDP 测试会在最初约一秒内泛洪，随后发送量超过接收方报告的数量，因此 `lost-packets` 会保持大于零。</ArgTableRow>
<ArgTableRow arg="remote-tx-speed" typ="num">服务器发送的最大速率，单位为比特每秒（支持 `50M` 这类后缀）。如果不设置，服务器会以尽可能快的速度发送。</ArgTableRow>
<ArgTableRow arg="user" typ="string">服务器上的用户名。该用户所属的组需要同时具备 `test` 和 `winbox` 策略（参见 [`/user/group`](/docs/cli-reference/tool/docs/cli-reference/user/group)）。当服务器设置 `authenticate=no` 时不需要此项。</ArgTableRow>
<ArgTableRow arg="password" typ="string">服务器上 `user` 的密码。</ArgTableRow>
<ArgTableRow arg="duration" typ="time">测试运行时长。若未指定，测试将一直运行，直到你手动停止，例如使用 <kbd>Control</kbd>+<kbd>C</kbd>。</ArgTableRow>
<ArgTableRow arg="random-data" typ="bool">是否用随机的不可压缩数据填充载荷，以免对流量进行压缩的链路显示出高于实际承载速率的速率。这会增加两端的 CPU 开销。默认：否。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="status" typ="enum (connecting | can not start test | can not connect | remote is busy | test unsupported | running | disconnected | authentication failed | done testing) { connecting:0, can not start test:1, can not connect:2, remote is busy:3, test unsupported:4, running:5, disconnected:6, authentication failed:7, done testing:8 }">
测试状态：
- `connecting` - 客户端正在连接到服务器。
- `running` - 测试正在运行。
- `done testing` - 测试在 `duration` 之后结束。
- `authentication failed` - 服务器拒绝了用户名或密码，或服务器要求认证但未提供用户名。
- `can not connect` - 服务器已禁用或不可达，客户端不在其 `allowed-addresses4`/`allowed-addresses6` 中，或已达到 `max-sessions`。
- `disconnected` - 测试期间与服务器的连接中断，测试使用的连接数超过服务器的 `max-sessions` 时也会出现此状态。
其他值表示服务器拒绝了测试或无法启动测试。
</ArgTableRow>
<ArgTableRow arg="duration" typ="time">测试已运行的时间。</ArgTableRow>
<ArgTableRow arg="tx-current" typ="num">客户端在最后一秒内发送的速率。UDP 统计完整的 IP 数据包（包括 IP 和 UDP 报头），TCP 仅统计 TCP 载荷。</ArgTableRow>
<ArgTableRow arg="tx-10-second-average" typ="num">客户端在过去 10 秒内发送的平均速率。</ArgTableRow>
<ArgTableRow arg="tx-total-average" typ="num">自测试开始以来客户端的平均发送速率。</ArgTableRow>
<ArgTableRow arg="rx-current" typ="num">客户端在最后一秒的接收速率。UDP 统计整个 IP 数据包（包括 IP 和 UDP 头部），TCP 仅统计 TCP 载荷。</ArgTableRow>
<ArgTableRow arg="rx-10-second-average" typ="num">客户端过去 10 秒的平均接收速率。</ArgTableRow>
<ArgTableRow arg="rx-total-average" typ="num">自测试开始以来客户端的平均接收速率。</ArgTableRow>
<ArgTableRow arg="lost-packets" typ="num">上一秒丢失的 UDP 数据包数，而非自开始以来的总数。</ArgTableRow>
<ArgTableRow arg="random-data" typ="bool">测试是否使用随机数据（`random-data`）。</ArgTableRow>
<ArgTableRow arg="direction" typ="enum (receive | transmit | both) { receive:0x00000100, transmit:0x00000200, both:0x00000300 }">测试方向（`direction`）。</ArgTableRow>
<ArgTableRow arg="tx-size" typ="range">客户端发送的 UDP 数据包大小，以整个 IP 数据包的字节数计。</ArgTableRow>
<ArgTableRow arg="rx-size" typ="range">客户端接收的 UDP 数据包大小，以整个 IP 数据包的字节数计。</ArgTableRow>
<ArgTableRow arg="connection-count" typ="num">测试使用的 TCP 连接数或 UDP 流数。</ArgTableRow>
<ArgTableRow arg="local-cpu-load" typ="num">测试期间客户端的 CPU 负载，在测试开始几秒后显示。</ArgTableRow>
<ArgTableRow arg="remote-cpu-load" typ="num">测试期间服务器的 CPU 负载，在测试开始几秒后显示。</ArgTableRow>
<ArgTableRow arg="tcp-info" typ="multi { name: string
 }"></ArgTableRow>
</ArgTable>
