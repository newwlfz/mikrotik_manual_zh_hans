---
sidebar_key: "cli-reference/tool/torch"
sidebar_position: 24
title: "torch"
source: https://manual.mikrotik.com/docs/cli-reference/tool/torch
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## tool/torch
**类型：** 命令

显示当前通过单个接口的流量，按地址、协议、端口和 DSCP 分组为流，并显示每个流双向的速率。Torch 在防火墙之前查看数据包，并在运行期间关闭 IP fast path。持续运行，直至使用 Ctrl-C 停止或 `duration` 结束。示例和输出解读请参阅 [Torch](./torch.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum">要监视的接口。可以省略 `interface=` 直接给出名称，例如 `/tool/torch bridge`。</ArgTableRow>
<ArgTableRow arg="src-address" typ="super { !
, src-address: ipPrefix
 }">仅显示 `src-address` 位于该 IPv4 前缀内的流量。流的 `src-address` 是指接口远端一侧的地址，接口从该侧接收流量。默认值：任意。</ArgTableRow>
<ArgTableRow arg="dst-address" typ="super { !
, dst-address: ipPrefix
 }">仅显示 `dst-address`（流的另一端）位于该 IPv4 前缀内的流量。默认值：任意。</ArgTableRow>
<ArgTableRow arg="src-address6" typ="super { !
, src-address6: ip6Prefix
 }">用于 `src-address`（接口远端一侧）的 IPv6 前缀。默认值：任意。</ArgTableRow>
<ArgTableRow arg="dst-address6" typ="super { !
, dst-address6: ip6Prefix
 }">用于 `dst-address` 的 IPv6 前缀，即流的另一端。默认值：any。</ArgTableRow>
<ArgTableRow arg="mac-protocol" typ="enum (any) { any:3 }">仅显示该 MAC 协议的流，例如 `ip`。默认值：any。</ArgTableRow>
<ArgTableRow arg="ip-protocol" typ="enum (any) { any:256 }">仅显示该 IP 协议的流，例如 `tcp`。默认值：any。</ArgTableRow>
<ArgTableRow arg="port" typ="enum (any) { any:0 }">仅显示以此端口作为 `src-port` 或 `dst-port` 的流，可为一个端口或 `any`。该过滤器仅适用于带端口的流：不带端口的流（例如 ICMP）仍会显示。默认值：any。</ArgTableRow>
<ArgTableRow arg="vlan-id" typ="alt { number: num [ .. 4095]
, enum: enum (any) { any:0xffff }
 }">仅显示具有此 VLAN ID（`0..4095`）或 `any` 的帧。即使未启用此过滤条件，父接口上带标签的帧也会获得 `VLAN-ID` 列。默认值：any。</ArgTableRow>
<ArgTableRow arg="dscp" typ="num">仅显示具有此 DSCP 值（`0..63`）的流，例如 `46` 对应 Expedited Forwarding。默认值：any。</ArgTableRow>
<ArgTableRow arg="cpu" typ="num">使用 `any` 时，添加 `CPU` 列：每个处理过该流数据包的 CPU 各占一行。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="cpu" typ="num">处理该行数据包的 CPU。在 `cpu=any` 时显示。</ArgTableRow>
<ArgTableRow arg="vlan-id" typ="num">流的 VLAN ID。父接口上的标记帧会显示该值；在 VLAN 接口本身上，帧不带标签，因此不显示该列。</ArgTableRow>
<ArgTableRow arg="mac-protocol" typ="enum ()">流的 MAC 协议，例如 `ip`。</ArgTableRow>
<ArgTableRow arg="ip-protocol" typ="enum ()">流的 IP 协议，例如 `tcp`、`udp` 或 `icmp`。</ArgTableRow>
<ArgTableRow arg="dscp" typ="num">流的 DSCP 值。</ArgTableRow>
<ArgTableRow arg="src-address" typ="alt { ip: ipAddr
, ipv6: ip6Addr
 }">接口远端地址：即接口接收其流量的那一侧，即使会话由路由器发起也是如此。</ArgTableRow>
<ArgTableRow arg="src-port" typ="enum ()">`src-address` 侧的端口，用于 TCP 和 UDP 流，显示其服务名称。</ArgTableRow>
<ArgTableRow arg="dst-address" typ="alt { ip: ipAddr
, ipv6: ip6Addr
 }">流的另一端。</ArgTableRow>
<ArgTableRow arg="dst-port" typ="enum ()">`dst-address` 侧的端口，用于 TCP 和 UDP 流，显示其服务名称，例如 `2000 (btserv)`。</ArgTableRow>
<ArgTableRow arg="tx" typ="num">接口向 `src-address` 发送流量的速率，单位为比特每秒。</ArgTableRow>
<ArgTableRow arg="rx" typ="num">接口从 `src-address` 接收流量的速率，单位为比特每秒。</ArgTableRow>
<ArgTableRow arg="tx-packets" typ="num">接口向 `src-address` 每秒发送的数据包数。</ArgTableRow>
<ArgTableRow arg="rx-packets" typ="num">接口从 `src-address` 每秒接收的数据包数。</ArgTableRow>
</ArgTable>
