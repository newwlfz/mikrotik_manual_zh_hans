---
sidebar_key: "cli-reference/ipv6/nd/settings"
sidebar_position: 3
title: "settings"
source: https://manual.mikrotik.com/docs/cli-reference/ipv6/nd/settings
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ipv6/nd/settings
**类型：** 设置目录

IPv6 ND 菜单包含子菜单“Settings”，可用于更改全局邻居发现设置。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="router-advertisement-route-distance" typ="num">指定安装 SLAAC 默认路由时必须使用的距离。默认值：1。</ArgTableRow>
<ArgTableRow arg="router-advertisement-ignored-options" typ="ubit (dns, mtu)">用于忽略接收到的特定 ND 选项，例如 DNS 和 MTU。如果 RA 包含此类选项，则只要在此列表中选择，这些选项会被直接忽略。</ArgTableRow>
</ArgTable>
