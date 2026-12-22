---
sidebar_key: "cli-reference/ip/dhcp-server/config"
sidebar_position: 2
title: "config"
source: https://manual.mikrotik.com/docs/cli-reference/ip/dhcp-server/config
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## ip/dhcp-server/config
**类型：** 设置目录

所有 DHCP Server 共用的设置：租约保存频率和 RADIUS 计费。详情请参阅 [DHCP Server](/docs/cli-reference/ip/dhcp-server/docs/network-management/dhcp/server)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="store-leases-disk" typ="alt { symbolic-names: enum (immediately | never) { immediately:0, never:0xffffffff }
, time-interval: time
 }">租约保存到磁盘的频率：时间间隔、`immediately` 或 `never`。降低保存频率可减少对闪存的写入。默认值：5m。</ArgTableRow>
<ArgTableRow arg="accounting" typ="bool">是否为使用 RADIUS 的服务器的租约发送 RADIUS 计费信息（`use-radius`）。默认值：yes。</ArgTableRow>
<ArgTableRow arg="interim-update" typ="time">RADIUS 临时计费更新的间隔。默认值：0s。</ArgTableRow>
<ArgTableRow arg="radius-password" typ="alt { user: enum (empty | same-as-user)
, password: string
 }">在 RADIUS Access-Request 报文中发送的密码：`empty`、`same-as-user`（用户名，即客户端的 MAC 地址）或固定密码。默认值：empty。</ArgTableRow>
</ArgTable>
