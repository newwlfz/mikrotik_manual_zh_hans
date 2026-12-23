---
sidebar_key: "cli-reference/interface/wifi/access-list"
sidebar_position: 2
title: "access-list"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/access-list
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/wifi/access-list 
**类型：** Directory

访问列表规则：允许哪些客户端连接，以及使用哪些设置。RouterOS 按列表顺序检查每个新连接是否匹配规则，并应用第一条匹配规则的动作。已接受的连接会随时间再次检查，当不再符合规则的 `time`、`days` 或 `signal-range` 时会被断开。请参阅 [WiFi](/docs/cli-reference/interface/wireless)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该规则已禁用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="mac-address" typ="macAddr" unset="1">匹配具有该 MAC 地址的客户端。默认值：none。</ArgTableRow>
<ArgTableRow arg="mac-address-mask" typ="macAddr" unset="1">`mac-address` 的掩码：当客户端的 MAC 地址与掩码按位与后等于 `mac-address` 时，该客户端即匹配。默认值：`FF:FF:FF:FF:FF:FF`（精确匹配）。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum { any:0 }" unset="1">匹配此接口或此接口列表中的接口上的连接。默认值：any。</ArgTableRow>
<ArgTableRow arg="signal-range" typ="composite { min: num [-120 .. 120]
, max: num [-120 .. 120]
 }" unset="1">当客户端信号强度处于此范围内时匹配，`min..max` 取值范围为 -120..120。</ArgTableRow>
<ArgTableRow arg="allow-signal-out-of-range" typ="alt { signal-out-of-range-always: enum (always) { always:0 }
, signal-out-of-range-time: time
 }" unset="1">已连接客户端的信号可停留在 `signal-range` 之外多长时间，超过后 AP 会断开该客户端。使用 `always` 时，AP 仅在关联时检查信号。默认：0s。</ArgTableRow>
<ArgTableRow arg="ssid-regexp" typ="string" unset="1">当此正则表达式与 SSID 匹配时匹配。</ArgTableRow>
<ArgTableRow arg="time" typ="super { start: time [0 .. 86400]
, [end] -time [0 .. 86400]
 }" unset="1">在一天中的此时间段内匹配，`start-end` 范围为 0s..1d。时间结束后，AP 会断开已接受的客户端。</ArgTableRow>
<ArgTableRow arg="days" typ="ubit (sun, mon, tue, wed, thu, fri, sat)" unset="1">`time` 匹配的星期几。</ArgTableRow>
<ArgTableRow arg="action" typ="enum (accept | reject | query-radius)" unset="1">
客户端是否可以连接。
- `accept`（默认）- 允许连接。
- `reject` - 拒绝连接。被 AP 反复拒绝的客户端可能会开始避开该 AP。
- `query-radius` - 当通过 RADIUS 服务器进行 MAC 地址认证成功时，允许连接。
</ArgTableRow>
<ArgTableRow arg="passphrase" typ="string" unset="1">为匹配的客户端使用的密码短语，替代接口自身的密码短语。默认：无。</ArgTableRow>
<ArgTableRow arg="multi-passphrase-group" typ="enum" unset="1">为匹配的客户端指定的 [Multi-passphrase](/docs/cli-reference/interface/wifi/security/multi-passphrase) 组。每条规则只能指定一个组。</ArgTableRow>
<ArgTableRow arg="radius-accounting" typ="bool" unset="1">为匹配的客户端使用 RADIUS 计费，替代默认策略。默认：无。</ArgTableRow>
<ArgTableRow arg="client-isolation" typ="bool" unset="1">匹配的客户端是否与 AP 的其他客户端隔离，而非采用 [datapath](/docs/cli-reference/interface/wifi/datapath) 的 `client-isolation`。默认：none。</ArgTableRow>
<ArgTableRow arg="vlan-id" typ="num" unset="1">匹配客户端的 VLAN ID，取值为 1..4095 或 `none`。wifi-qcom-ac 接口需要在其网桥端口上配置 `pvid`，访问列表才能设置该项。默认：none。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="last-logged-in" typ="date" unset="1"></ArgTableRow>
<ArgTableRow arg="last-logged-out" typ="date" unset="1"></ArgTableRow>
<ArgTableRow arg="match-count" typ="num" unset="1"></ArgTableRow>
</ArgTable>
