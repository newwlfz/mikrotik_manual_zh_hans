---
title: "rpki"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/routing/rpki
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/rpki
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="group" typ="enum">分配给数据库的组。</ArgTableRow>
<ArgTableRow arg="address" typ="address (flags=46)">RTR 服务器地址。</ArgTableRow>
<ArgTableRow arg="port" typ="num">RTR 服务器端口。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum" unset="1">用于绑定连接的 VRF 表。</ArgTableRow>
<ArgTableRow arg="preference" typ="num" unset="1">当存在多个 RTR 源时，数值越大表示优先级越高。如果未配置优先级，RouterOS 会优先选择组内最小的远端 IP。如果远端 IP 相同，RouterOS 会优先选择最小的远端端口。</ArgTableRow>
<ArgTableRow arg="refresh-interval" typ="num" unset="1">向验证器轮询最新数据的间隔时间（秒）。</ArgTableRow>
<ArgTableRow arg="retry-interval" typ="num" unset="1">从验证器轮询数据失败后重试的间隔时间（秒）。</ArgTableRow>
<ArgTableRow arg="expire-interval" typ="num" unset="1">当未从验证器收到有效更新时，已轮询数据保持有效的间隔时间（秒）。</ArgTableRow>
</ArgTable>
