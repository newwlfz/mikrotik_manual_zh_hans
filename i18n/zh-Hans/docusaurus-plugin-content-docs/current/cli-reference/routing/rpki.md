---
sidebar_key: "cli-reference/routing/rpki"
title: "rpki"
source: https://manual.mikrotik.com/docs/cli-reference/routing/rpki
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/rpki
**类型：** 目录

RTR 连接到 RPKI 验证器。每个条目对应 RPKI 组中的一个验证器。路由过滤器通过 `rpki-verify` 和 `rpki-aspa-verify` 对照组检查路由。该组每次使用一个条目。请参阅 [RPKI](./rpki.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该条目已禁用。当正在使用的条目被禁用时，该组会连接到下一个条目。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="group" typ="enum">该验证器所属的 RPKI 组名称。路由过滤器和 `rpki-check` 与 `rpki-query` 命令均通过此名称引用该组。名称相同的条目组成一个组。</ArgTableRow>
<ArgTableRow arg="address" typ="address (flags=46)">验证器（RTR 服务器）的 IP 地址。不接受主机名。</ArgTableRow>
<ArgTableRow arg="port" typ="num">验证器上 RTR 服务器的 TCP 端口。该端口没有默认值，必须设置。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum" unset="1">用于绑定连接的 VRF 表。默认：`main`。</ArgTableRow>
<ArgTableRow arg="preference" typ="num" unset="1">当组中有多个条目时，使用优先级最高的条目。带优先级的条目优先于不带优先级的条目。如果都没有优先级，RouterOS 使用地址最小的条目；地址相同时，使用端口最小的条目。范围：0..4294967295。</ArgTableRow>
<ArgTableRow arg="refresh-interval" typ="num" unset="1">路由器向验证器请求新数据的频率，单位为秒（serial query）。验证器在 End of Data PDU 中发送的计时器不会覆盖此值或其他间隔。范围：1..86400。默认：3600。</ArgTableRow>
<ArgTableRow arg="retry-interval" typ="num" unset="1">路由器在对已同步会话的查询失败后再次连接前等待的时间，单位为秒。尚未同步的会话会在几秒后重试。范围：1..7200。默认：600。</ArgTableRow>
<ArgTableRow arg="expire-interval" typ="num" unset="1">无有效更新从验证器收到时，轮询数据保持有效的间隔时间（秒）。会话的 `expires` 字段会对其进行倒计时。范围：600..172800。默认值：7200。</ArgTableRow>
</ArgTable>
