---
sidebar_key: "cli-reference/port"
title: "port"
source: https://manual.mikrotik.com/docs/cli-reference/port
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## port 
**类型：** Directory

路由器的串口和 USB 串口。RouterOS 会自动维护该列表；仅当没有服务使用某个端口时，才能更改该端口的设置。详情请参阅 [Ports](/docs/hardware/ports)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="I" typ="inactive">该端口之前连接的设备已不存在。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">端口名称。</ArgTableRow>
<ArgTableRow arg="baud-rate" typ="enum (auto | 50 | 75 | 110 | 134 | 150 | 200 | 300 | 600 | 1200 | 1800 | 2400 | 4800 | 9600 | 19200 | 38400 | 57600 | 115200 | 230400 | 460800 | 500000 | 576000 | 921600 | 1000000 | 1152000 | 1500000 | 2000000 | 2500000 | 3000000 | 3500000 | 4000000) { auto:0, 50:50, 75:75, 110:110, 134:134, 150:150, 200:200, 300:300, 600:600, 1200:1200, 1800:1800, 2400:2400, 4800:4800, 9600:9600, 19200:19200, 38400:38400, 57600:57600, 115200:115200, 230400:230400, 460800:460800, 500000:500000, 576000:576000, 921600:921600, 1000000:1000000, 1152000:1152000, 1500000:1500000, 2000000:2000000, 2500000:2500000, 3000000:3000000, 3500000:3500000, 4000000:4000000 }">端口的波特率（速度）。使用 `auto` 时，RouterOS 会尝试自动检测波特率。默认值：`auto`；CRS326 和 CCR2116 的内置 `serial0` 端口使用 `115200`。</ArgTableRow>
<ArgTableRow arg="data-bits" typ="enum (7 | 8) { 7:0, 8:1 }">
每个字符中的数据位数：
- `7` - 纯 ASCII。
- `8` - 任意数据（与一个字节的大小一致）。
</ArgTableRow>
<ArgTableRow arg="parity" typ="enum (none | odd | even) { none:0, odd:1, even:2 }">
错误检测方法。使用 `odd` 或 `even` 时，每个字符会额外发送一个位以检测通信错误。多数情况下校验为 `none`，错误由通信协议处理：
- `none` - 无校验位。
- `odd` - 奇校验。
- `even` - 偶校验。
</ArgTableRow>
<ArgTableRow arg="stop-bits" typ="enum (1 | 2) { 1:1, 2:2 }">每个字符之后发送的停止位。电子设备通常使用 1 个停止位。</ArgTableRow>
<ArgTableRow arg="flow-control" typ="enum (xon-xoff | hardware | none) { xon-xoff:0, hardware:1, none:2 }">
暂停和恢复数据传输的流控方法：
- `xon-xoff` - 软件流控。
- `hardware` - 硬件流控。没有硬件信号线的端口会拒绝该设置，并提示 `port does not support hardware flow control`。
- `none` - 无流控。
</ArgTableRow>
<ArgTableRow arg="latency-timer" typ="num" unset="1">USB 串口适配器的延迟计时器。仅 FTDI 适配器的端口支持该选项；其他端口会拒绝该设置，并提示 `latency-timer is only supported for FTDI ports`。</ArgTableRow>
<ArgTableRow arg="rts" typ="enum (off | on)">是否启用用于流控制的 RS-232 RTS（请求发送）信号电路。</ArgTableRow>
<ArgTableRow arg="dtr" typ="enum (off | on)">是否启用用于流控制的 RS-232 DTR（数据终端就绪）信号电路。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="used-by" typ="string">使用该端口的服务及通道（#），例如 `Serial Console(#0)` 或 `remote-access(#0)`。端口空闲时为空。默认情况下，`serial0` 由串行控制台使用。</ArgTableRow>
<ArgTableRow arg="device" typ="string">该端口所属的硬件设备。内置 `serial0` 端口为空。</ArgTableRow>
<ArgTableRow arg="channels" typ="num">端口支持的通道数量。</ArgTableRow>
<ArgTableRow arg="line-state" typ="multi { array-id, line: enum (dtr | rts | cts | dcd | ri | dsr) { dtr:1, rts:2, cts:5, dcd:6, ri:7, dsr:8 }
 }">端口报告的 RS-232 控制线（`dtr`、`rts`、`cts`、`dcd`、`ri`、`dsr`）。</ArgTableRow>
</ArgTable>
