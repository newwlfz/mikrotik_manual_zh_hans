---
sidebar_key: "cli-reference/interface/wireless/access-list"
sidebar_position: 1
title: "access-list"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wireless/access-list
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/wireless/access-list 
**软件包：** wireless-rep
**类型：** Directory

接入点在客户端连接时检查的规则：接受或拒绝该客户端，并设置其连接参数。请参阅 [Access list](/docs/wireless/abgn/wireless-interface)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="mac-address" typ="macAddr">规则匹配具有指定 MAC 地址的客户端。值 *00:00:00:00:00:00* 始终匹配。默认值：`00:00:00:00:00:00`。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum { any:0 }">规则适用的无线接口。`any` 匹配所有无线接口。默认值：`any`。</ArgTableRow>
<ArgTableRow arg="signal-range" typ="composite { min: num [-120 .. 120]
, max: num [-120 .. 120]
 }">如果客户端的信号强度处于该范围内，则规则匹配。默认值：`-120..120`。</ArgTableRow>
<ArgTableRow arg="allow-signal-out-of-range" typ="alt { signal-out-of-range-always: enum (always) { always:0 }
, signal-out-of-range-time: time
 }">允许客户端信号始终超出范围或在一段时间内超出范围。默认值：`10s`。</ArgTableRow>
<ArgTableRow arg="authentication" typ="bool">
- `no` - 客户端关联将始终失败。
- `yes`（默认）- 使用接口的 **security-profile** 中指定的认证过程。
</ArgTableRow>
<ArgTableRow arg="forwarding" typ="bool">
- `no` - 客户端无法向连接到同一接入点的其他站点发送帧。
- `yes`（默认）- 客户端可以向同一接入点上的其他站点发送帧。
</ArgTableRow>
<ArgTableRow arg="ap-tx-limit" typ="num">限制向该客户端传输数据的速率。值 *0* 表示不限制。值的单位为比特每秒。默认值：`0`。</ArgTableRow>
<ArgTableRow arg="client-tx-limit" typ="num">要求客户端限制数据传输速率。值 *0* 表示不限制。这是由 RouterOS 客户端支持的专有扩展。值的单位为比特每秒。默认值：`0`。</ArgTableRow>
<ArgTableRow arg="private-algo" typ="enum (none | 40bit-wep | 104bit-wep | aes-ccm | tkip) { none:0, 40bit-wep:1, 104bit-wep:2, aes-ccm:3, tkip:4 }">仅适用于 WEP 模式。默认值：`none`。</ArgTableRow>
<ArgTableRow arg="private-key" typ="string">仅适用于 WEP 模式。</ArgTableRow>
<ArgTableRow arg="private-pre-shared-key" typ="string">用于 WPA PSK 模式。</ArgTableRow>
<ArgTableRow arg="time" typ="super { start: time [0 .. 86400]
, [end] -time [0 .. 86400]
, [day] ,ubit (sun, mon, tue, wed, thu, fri, sat)
 }">规则仅在指定的时间内匹配。到达指定的结束时间后，Station 将被断开连接。开始时间和结束时间均表示为从午夜 00:00 起经过的时间。规则仅在指定的星期几内匹配。</ArgTableRow>
<ArgTableRow arg="management-protection-key" typ="string"></ArgTableRow>
<ArgTableRow arg="vlan-mode" typ="enum (default | no-tag | use-tag | use-service-tag)">对此客户端流量进行 VLAN 标记。使用 `use-tag` 时，客户端流量将使用 `vlan-id` 进行标记，而不是使用接口的 VLAN。默认值：`default`。</ArgTableRow>
<ArgTableRow arg="vlan-id" typ="num">当 `vlan-mode` 为 `use-tag` 时，客户端流量的 VLAN ID。默认值：`1`。</ArgTableRow>
</ArgTable>
