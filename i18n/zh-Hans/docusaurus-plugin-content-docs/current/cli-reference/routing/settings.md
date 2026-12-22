---
sidebar_key: "cli-reference/routing/settings"
sidebar_position: 17
title: "settings"
source: https://manual.mikrotik.com/docs/cli-reference/routing/settings
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/settings
**类型：** 设置目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="single-process" typ="bool">启用后，所有路由相关进程会合并为一个路由进程，以减少 RAM 占用。使用默认 `input.affinity` 和 `output.affinity` 的 BGP 会话仍拥有各自的进程。禁用时，路由相关进程会单独运行，在某些环境中可提高性能和稳定性。默认情况下，仅 RAM 不超过 64 MB 的设备启用 single-process。此更改需要重启才能生效。</ArgTableRow>
<ArgTableRow arg="dynamic-in-chain" typ="enum" unset="1">用于处理所有动态添加路由的链名称。</ArgTableRow>
<ArgTableRow arg="connected-in-chain" typ="enum" unset="1">用于处理 `connected` 路由的链名称。</ArgTableRow>
<ArgTableRow arg="check-gateway-ping-interval" typ="time">对于使用 `check-gateway=ping` 的路由，两次网关检查 Ping 之间的时间间隔。范围：100ms..10m。默认值：10s。</ArgTableRow>
<ArgTableRow arg="check-gateway-ping-timeout" typ="time">路由器在网关检查 Ping 判定为失败前等待回复的时间。范围：1ms..1s。默认值：1s。</ArgTableRow>
<ArgTableRow arg="check-gateway-ping-count" typ="num">在将网关标记为不可达之前，路由器允许错过的网关检查 Ping 次数。收到回复会重置计数。当连续错过的 Ping 次数比该值多 1 次时，网关即变为不可达；因此在默认值下，连续错过 3 次 Ping 后网关不可达。范围：0..65535。默认值：2。</ArgTableRow>
<ArgTableRow arg="policy-rules" typ="object { chain: enum
 }">定义路由决策规则的顺序。默认情况下，`user` 是添加用户定义的 `/routing/rule` 条目的链。可以在列表中的任意位置添加自定义链。</ArgTableRow>
</ArgTable>
