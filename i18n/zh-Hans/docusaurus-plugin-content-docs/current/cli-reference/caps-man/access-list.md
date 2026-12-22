---
sidebar_key: "cli-reference/caps-man/access-list"
sidebar_position: 2
title: "access-list"
source: https://manual.mikrotik.com/docs/cli-reference/caps-man/access-list
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## caps-man/access-list
**软件包：** wireless-rep
**类型：** 目录

决定哪些客户端可以连接到 CAPs 的规则。CAPsMAN 使用第一条匹配的规则；如果没有匹配的规则，则接受该客户端。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="mac-address" typ="macAddr" unset="1">客户端的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="mac-address-mask" typ="macAddr" unset="1">`mac-address` 的掩码，例如 `FF:FF:FF:00:00:00`，用于匹配前三个字节。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum { any:0 }" unset="1">客户端连接的接口。</ArgTableRow>
<ArgTableRow arg="signal-range" typ="composite { min: num [-120 .. 120]
, max: num [-120 .. 120]
 }" unset="1">客户端必须处于的信号范围。</ArgTableRow>
<ArgTableRow arg="allow-signal-out-of-range" typ="alt { signal-out-of-range-always: enum (always) { always:0 }
, signal-out-of-range-time: time
 }" unset="1">客户端信号可以超出 `signal-range` 的时长。</ArgTableRow>
<ArgTableRow arg="ssid-regexp" typ="string" unset="1">用于 SSID 的正则表达式。</ArgTableRow>
<ArgTableRow arg="time" typ="super { start: time [0 .. 86400]
, [end] -time [0 .. 86400]
, [day] ,ubit (sun, mon, tue, wed, thu, fri, sat)
 }" unset="1">规则匹配的时段和日期。</ArgTableRow>
<ArgTableRow arg="action" typ="enum (accept | reject | query-radius)" unset="1">对匹配的客户端执行的操作：`accept`、`reject` 或 `query-radius`（向 RADIUS 服务器查询）。</ArgTableRow>
<ArgTableRow arg="ap-tx-limit" typ="num" unset="1">面向客户端的速率限制。</ArgTableRow>
<ArgTableRow arg="client-tx-limit" typ="num" unset="1">来自客户端的速率限制（仅限 RouterOS 客户端）。</ArgTableRow>
<ArgTableRow arg="private-passphrase" typ="string" unset="1">使用 PSK 认证时该客户端的密码短语。</ArgTableRow>
<ArgTableRow arg="radius-accounting" typ="bool" unset="1">该客户端是否使用 RADIUS 计费。</ArgTableRow>
<ArgTableRow arg="client-to-client-forwarding" typ="bool" unset="1">该客户端发往同一接口其他客户端的流量是否转发。</ArgTableRow>
<ArgTableRow arg="vlan-mode" typ="enum (no-tag | use-tag | use-service-tag)" unset="1">对此客户端的流量进行 VLAN 标记。</ArgTableRow>
<ArgTableRow arg="vlan-id" typ="num" unset="1">此客户端的 VLAN。</ArgTableRow>
</ArgTable>
