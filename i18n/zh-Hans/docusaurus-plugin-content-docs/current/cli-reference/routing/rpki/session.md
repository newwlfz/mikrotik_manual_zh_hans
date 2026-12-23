---
sidebar_key: "cli-reference/routing/rpki/session"
sidebar_position: 3
title: "session"
source: https://manual.mikrotik.com/docs/cli-reference/routing/rpki/session
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## routing/rpki/session 
**类型：** Directory

RPKI 组的 RTR 会话状态：每个已启用的 `/routing/rpki` 条目各占一行。请参阅 [RPKI](/docs/user-guides/routing-and-networking-protocols/unicast)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="group" typ="enum">RPKI 会话组。</ArgTableRow>
<ArgTableRow arg="address" typ="address (flags=46i)">验证器的地址。</ArgTableRow>
<ArgTableRow arg="port" typ="num">验证器的 TCP 端口。</ArgTableRow>
<ArgTableRow arg="state" typ="enum (idle | connecting | prepare | loading | sync | error)">
会话状态：
- `idle` - 未连接，例如因为该组中的另一个条目正在使用。
- `connecting` - 路由器发起 TCP 连接。
- `prepare` - 路由器发送 Reset Query 或 Serial Query，并等待 Cache Response。
- `loading` - 路由器正在接收数据。
- `sync` - 数据完整。
- `error` - 连接失败。尚未同步的会话会在几秒后重试；已同步的会话在查询失败后，路由器会在 `retry-interval` 之后重新连接。
</ArgTableRow>
<ArgTableRow arg="version" typ="num">协商的 RTR 协议版本。RouterOS 从版本 2 开始。当验证器拒绝版本 2 时，RouterOS 会使用更早的版本（1 或 0）重新连接。ASPA 数据仅可通过版本 2 获取。该字段在会话同步后显示。</ArgTableRow>
<ArgTableRow arg="session" typ="num">验证器发送的会话 ID。该字段在会话同步后显示。</ArgTableRow>
<ArgTableRow arg="serial" typ="num">路由器所持有数据的序列号。当验证器数据发生变化时，该序列号会增加。</ArgTableRow>
<ArgTableRow arg="expires" typ="time">距离数据过期的剩余时间，从 `expire-interval` 开始计算。成功查询会重新开始计时。</ArgTableRow>
</ArgTable>
