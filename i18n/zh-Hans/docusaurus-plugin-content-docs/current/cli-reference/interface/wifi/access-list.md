---
sidebar_key: "cli-reference/interface/wifi/access-list"
sidebar_position: 2
title: "access-list"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/access-list
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-18T02:19:01.268Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## interface/wifi/access-list
**类型：** 目录

访问列表规则：允许哪些客户端连接，以及使用哪些设置。RouterOS 按列表顺序检查每个新连接是否匹配规则，并应用第一条匹配规则的动作。已接受的连接会随时间再次检查，当不再符合规则的 `time`、`days` 或 `signal-range` 时会被断开。请参阅 [WiFi](/docs/cli-reference/interface/wireless)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">The rule is disabled.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="mac-address" typ="macAddr" unset="1">Matches clients with this MAC address. Default: none.</ArgTableRow>
<ArgTableRow arg="mac-address-mask" typ="macAddr" unset="1">Mask for `mac-address`: a client matches when its MAC address ANDed with the mask equals `mac-address`. Default: `FF:FF:FF:FF:FF:FF` (exact match).</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum { any:0 }" unset="1">Matches connections on this interface or on an interface of this interface list. Default: any.</ArgTableRow>
<ArgTableRow arg="signal-range" typ="composite { min: num [-120 .. 120]
, max: num [-120 .. 120]
 }" unset="1">Matches when the client signal is in this range, `min..max` within -120..120.</ArgTableRow>
<ArgTableRow arg="allow-signal-out-of-range" typ="alt { signal-out-of-range-always: enum (always) { always:0 }
, signal-out-of-range-time: time
 }" unset="1">How long the signal of a connected client can stay outside `signal-range` before the AP disconnects it. With `always`, the AP checks the signal only at association. Default: 0s.</ArgTableRow>
<ArgTableRow arg="ssid-regexp" typ="string" unset="1">Matches when this regular expression matches the SSID.</ArgTableRow>
<ArgTableRow arg="time" typ="super { start: time [0 .. 86400]
, [end] -time [0 .. 86400]
 }" unset="1">Matches during this time of day, `start-end` within 0s..1d. The AP disconnects accepted clients when the time is over.</ArgTableRow>
<ArgTableRow arg="days" typ="ubit (sun, mon, tue, wed, thu, fri, sat)" unset="1">Days of the week on which `time` matches.</ArgTableRow>
<ArgTableRow arg="action" typ="enum (accept | reject | query-radius)" unset="1">
Whether the client may connect.
- `accept` (default) - Allow the connection.
- `reject` - Refuse the connection. A client that an AP rejects repeatedly can start to avoid that AP.
- `query-radius` - Allow the connection when MAC address authentication with the RADIUS server succeeds.
</ArgTableRow>
<ArgTableRow arg="passphrase" typ="string" unset="1">Passphrase for the matched clients instead of the one of the interface. Default: none.</ArgTableRow>
<ArgTableRow arg="multi-passphrase-group" typ="enum" unset="1">[Multi-passphrase](/docs/cli-reference/interface/wifi/security/multi-passphrase) group for the matched clients. A rule takes one group.</ArgTableRow>
<ArgTableRow arg="radius-accounting" typ="bool" unset="1">RADIUS accounting for the matched clients instead of the default policy. Default: none.</ArgTableRow>
<ArgTableRow arg="client-isolation" typ="bool" unset="1">Whether the matched clients are isolated from other clients of the AP, instead of the `client-isolation` of the [datapath](/docs/cli-reference/interface/wifi/datapath). Default: none.</ArgTableRow>
<ArgTableRow arg="vlan-id" typ="num" unset="1">VLAN ID for the matched clients, 1..4095 or `none`. wifi-qcom-ac interfaces need a `pvid` on their bridge port before the access list can set it. Default: none.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="last-logged-in" typ="date" unset="1"></ArgTableRow>
<ArgTableRow arg="last-logged-out" typ="date" unset="1"></ArgTableRow>
<ArgTableRow arg="match-count" typ="num" unset="1"></ArgTableRow>
</ArgTable>
