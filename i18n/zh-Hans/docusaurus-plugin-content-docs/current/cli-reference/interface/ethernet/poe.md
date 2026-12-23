---
sidebar_key: "cli-reference/interface/ethernet/poe"
title: "poe"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/poe
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/ethernet/poe 
**系统能力：** (poe or poe-in)
**类型：** Directory

每个 PoE 端口的 PoE 设置。每个端口独立控制。更改后的设置会导出到 `/interface ethernet poe` 部分。详情请参阅 [PoE](/docs/hardware/poe-out)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">接口的名称。</ArgTableRow>
<ArgTableRow arg="poe-out" typ="enum (off | auto-on | forced-on) { off:0, auto-on:1, forced-on:2 }" syscap="poe">
端口的 PoE 输出模式。无论采用哪种模式，短路保护和过载保护始终开启：
- `auto-on`（默认）：先检查端口上的电阻，仅当其处于 3 kΩ 至 26.5 kΩ 范围内时才供电。
- `forced-on`：禁用电阻检测，始终在 B 线对（alt）上供电。
- `off`：关闭该端口的所有检测和供电；监视器中显示 `disabled`。
支持 802.3bt PoE 输出的 PSE 还有两种状态：`forced-on-a`（与 `forced-on` 相同，但在 A 线对（main）上供电）和 `forced-on-bt`（与 `forced-on` 相同，但在全部 4 个线对上供电；仅限 CLI，无法在 WinBox/WebFig 中选择）。其他 PSE 会拒绝这些状态。
</ArgTableRow>
<ArgTableRow arg="poe-voltage" typ="enum (auto | low | high) { auto:0, low:1, high:2 }" syscap="poe">
在 PoE out 端口的两种输出电压之间切换。仅对支持可切换电压模式的 PSE 生效（CRS112-8P-4S-IN、CRS328-24P-4S+RM、netPower 16P、CRS354-48P-4S+2Q+RM）；其他 PSE 不显示该项。取值：`auto`（默认）、`low`、`high`。
</ArgTableRow>
<ArgTableRow arg="poe-priority" typ="num" syscap="poe">PoE 输出端口的重要性。当达到 PoE 输出总限制时，优先级最低的端口会最先断电。0 为最高优先级，99 为最低优先级。当两个或多个端口具有相同优先级时，端口号较小的端口优先级更高。每隔 6 秒，系统会检查因优先级而被关闭的端口是否可以再次提供 PoE 输出。范围：`0..99`。默认值：`10`。</ArgTableRow>
<ArgTableRow arg="power-cycle-ping-enabled" typ="bool" syscap="poe">启用 Ping Watchdog：如果 `power-cycle-ping-address` 指定的主机不响应 ICMP 或 MAC-Telnet 数据包，则对该端口进行断电重启。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="power-cycle-ping-address" typ="alt { ip: ipAddr
, ipv6: ip6Addr
, mac: macAddr
 }" syscap="poe">受监控主机的地址（IPv4、IPv6 或 MAC）。使用 IP 地址时，PSE 需要有一条到达 PD 的活动路由。使用 MAC 地址时，PSE 仅从该以太网接口发送 MAC-Telnet Ping 请求。启用网桥 VLAN 过滤或其他 VLAN 交换时，请使用 PD 的 IP 地址。</ArgTableRow>
<ArgTableRow arg="power-cycle-ping-timeout" typ="time" syscap="poe">当主机超过此时间无响应时，该端口的 PoE out 会关闭 5 秒。范围：`0s..1h`。默认值：`5s`。</ArgTableRow>
<ArgTableRow arg="power-cycle-interval" typ="alt { symbolic-names: enum (none) { none:0 }
, time-interval: time
 }" syscap="poe">按此间隔定期对 PoE out 端口进行断电重启（关闭电源 5 秒后再开启）。与 Ping Watchdog 无关。默认值：`none`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="port-type" typ="enum (poe-out | poe-in | poe-in/poe-out) { poe-out:0, poe-in:1, poe-in/poe-out:2 }" syscap="(poe or poe-in)">端口支持 PoE out、PoE in 还是两者均支持（`poe-out`、`poe-in`、`poe-in/poe-out`）。</ArgTableRow>
</ArgTable>
