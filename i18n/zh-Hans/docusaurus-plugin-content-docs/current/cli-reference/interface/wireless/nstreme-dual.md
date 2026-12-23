---
sidebar_key: "cli-reference/interface/wireless/nstreme-dual"
title: "nstreme-dual"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wireless/nstreme-dual
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/wireless/nstreme-dual 
**软件包：** wireless-rep
**类型：** Directory

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
<ArgTableRow arg="R" typ="running"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">条目名称。</ArgTableRow>
<ArgTableRow arg="mtu" typ="num">Default: `1500`.</ArgTableRow>
<ArgTableRow arg="l2mtu" typ="num"></ArgTableRow>
<ArgTableRow arg="arp" typ="enum (disabled | enabled | proxy-arp | reply-only | local-proxy-arp) { disabled:0, enabled:1, proxy-arp:2, reply-only:3, local-proxy-arp:4 }">ARP。默认值：`enabled`。</ArgTableRow>
<ArgTableRow arg="arp-timeout" typ="alt { arp-timeout: enum (auto) { auto:0 }
, arp-timeout: time
 }"></ArgTableRow>
<ArgTableRow arg="disable-running-check" typ="bool">即使与远程对端没有连接，是否也始终将该接口视为运行中。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="tx-radio" typ="iface_enum">用于发送的接口名称。</ArgTableRow>
<ArgTableRow arg="rx-radio" typ="iface_enum">用于接收的接口名称。</ArgTableRow>
<ArgTableRow arg="remote-mac" typ="macAddr">要连接的 MAC 地址（即远程接收网卡的 MAC 地址）。默认值：`00:00:00:00:00:00`。</ArgTableRow>
<ArgTableRow arg="tx-band" typ="enum (2ghz-b | 2ghz-onlyg | 2ghz-b/g | 5ghz-a | 5ghz-onlyn | 5ghz-a/n | 2ghz-onlyn | 2ghz-b/g/n | 2ghz-g/n)">发射射频的工作频段。</ArgTableRow>
<ArgTableRow arg="tx-channel-width" typ="enum (20mhz | 40mhz | 10mhz | 5mhz)">Default: `20mhz`.</ArgTableRow>
<ArgTableRow arg="tx-frequency" typ="num">TX 网卡的工作频率，单位为 MHz。</ArgTableRow>
<ArgTableRow arg="rx-band" typ="enum (2ghz-b | 2ghz-onlyg | 2ghz-b/g | 5ghz-a | 5ghz-onlyn | 5ghz-a/n | 2ghz-onlyn | 2ghz-b/g/n | 2ghz-g/n)">接收无线模块的工作频段。</ArgTableRow>
<ArgTableRow arg="rx-channel-width" typ="enum (20mhz | 40mhz | 10mhz | 5mhz)">Default: `20mhz`.</ArgTableRow>
<ArgTableRow arg="rx-frequency" typ="num">接收卡的工作频率，单位为 MHz。</ArgTableRow>
<ArgTableRow arg="disable-csma" typ="bool">禁用 CSMA/CA（性能更佳）。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="rates-b" typ="ubit (1Mbps, 2Mbps, 5.5Mbps, 11Mbps)">802.11b 标准下支持的速率。默认值：`1Mbps,2Mbps,5.5Mbps,11Mbps`。</ArgTableRow>
<ArgTableRow arg="rates-a/g" typ="ubit (6Mbps, 9Mbps, 12Mbps, 18Mbps, 24Mbps, 36Mbps, 48Mbps, 54Mbps)">802.11a 或 802.11g 标准中支持的速率。默认值：`6Mbps,9Mbps,12Mbps,18Mbps,24Mbps,36Mbps,48Mbps,54Mbps`。</ArgTableRow>
<ArgTableRow arg="ht-rates" typ="ubit (1, 2, 3, 4, 5, 6, 7, 8)">Default: `1,2,3,4,5,6,7,8`.</ArgTableRow>
<ArgTableRow arg="ht-guard-interval" typ="enum (long | short | both) { long:1, short:2, both:3 }">Default: `long`.</ArgTableRow>
<ArgTableRow arg="ht-channel-width" typ="enum (20mhz | 40mhz | 2040mhz) { 20mhz:1, 40mhz:2, 2040mhz:3 }">Default: `20mhz`.</ArgTableRow>
<ArgTableRow arg="ht-streams" typ="enum (single | double | both) { single:1, double:2, both:3 }">Default: `single`.</ArgTableRow>
<ArgTableRow arg="framer-policy" typ="enum (none | best-fit | exact-size) { none:0, best-fit:1, exact-size:2 }">
合并帧的方法。可以将多个帧合并为一个更大的帧，以减少协议开销（从而提高速度）。网卡不会等待帧，但如果有多个数据包排队等待发送，则可以将它们合并。有多种成帧方法：
- `none`（默认）— 不做特殊处理，不合并数据包。
- `best-fit` — 尽可能多地将数据包放入一个帧中，直到达到 framer-limit 限制，但不对数据包进行分片。
- `exact-size` — 尽可能多地将数据包放入一个帧中，直到达到 framer-limit 限制，即使需要进行分片（性能最佳）。
</ArgTableRow>
<ArgTableRow arg="framer-limit" typ="num">最大帧大小。默认值：`2560`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="mac-address" typ="macAddr"></ArgTableRow>
</ArgTable>
