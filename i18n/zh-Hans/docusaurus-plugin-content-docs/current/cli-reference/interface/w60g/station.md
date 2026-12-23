---
sidebar_key: "cli-reference/interface/w60g/station"
title: "station"
source: https://manual.mikrotik.com/docs/cli-reference/interface/w60g/station
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## interface/w60g/station
**系统能力：** 60ghz
**软件包：** wireless-rep
**类型：** 目录

以 `bridge` 或 `ap-bridge` 模式连接到此设备的站点所对应的接口。站点首次连接时，RouterOS 会添加一个接口，并在站点断开连接后保留该接口。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">接口已禁用。</ArgTableRow>
<ArgTableRow arg="R" typ="running">站点已连接。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">接口名称，第一个站点为 `wlan60-station-1`。</ArgTableRow>
<ArgTableRow arg="parent" typ="iface_enum">站点所连接的 60 GHz 接口。</ArgTableRow>
<ArgTableRow arg="remote-address" typ="macAddr">站点 60 GHz 接口的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="mtu" typ="num">三层最大传输单元。默认值：1500。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">接口的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="arp" typ="enum (disabled | enabled | proxy-arp | reply-only | local-proxy-arp) { disabled:0, enabled:1, proxy-arp:2, reply-only:3, local-proxy-arp:4 }">
地址解析协议模式。
- `enabled`（默认）- 接口使用 ARP。
- `disabled` - 接口不使用 ARP。
- `local-proxy-arp` - 路由器在接口上执行代理 ARP，并将响应发送到同一接口。
- `proxy-arp` - 路由器在接口上执行代理 ARP，并将响应发送到其他接口。
- `reply-only` - 接口仅回复来自 [ARP 表](../../ip/arp.md) 中静态条目的 IP 和 MAC 地址对的请求。不会存储动态条目，因此必须存在静态条目，通信才能正常工作。
</ArgTableRow>
<ArgTableRow arg="arp-timeout" typ="alt { arp-timeout: enum (auto) { auto:0 }
, arp-timeout: time
 }">在收到来自其 IP 地址的最后一个数据包后，ARP 表项会保留多长时间。`auto` 使用 `/ip/settings` 的 `arp-timeout` 值。默认：auto。</ArgTableRow>
<ArgTableRow arg="put-in-bridge" typ="iface_enum { none:0, parent:0xffffffff }">
此接口所添加到的网桥。
- `parent`（默认）- 使用父接口的 `put-stations-in-bridge` 设置。
- `none` - 不将接口添加到网桥。
- 网桥名称 - 将接口添加到此网桥。
</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="default-name" typ="string"></ArgTableRow>
<ArgTableRow arg="beamforming-event" typ="num"></ArgTableRow>
</ArgTable>
