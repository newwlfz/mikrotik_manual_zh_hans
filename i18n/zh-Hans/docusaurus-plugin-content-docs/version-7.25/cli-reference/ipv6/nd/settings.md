---
title: "settings"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/ipv6/nd/settings
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ipv6/nd/settings
**类型：** 设置目录

IPv6 ND 菜单包含子菜单“Settings”，可用于更改全局邻居发现设置。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="router-advertisement-route-distance" typ="num">指定安装 SLAAC 默认路由时必须使用的距离。</ArgTableRow>
<ArgTableRow arg="router-advertisement-ignored-options" typ="ubit (dns, mtu)">忽略特定接收到的 ND 选项，例如 DNS 和 MTU。如果 RA 包含此类选项，且这些选项在此列表中已选中，则会直接忽略它们。</ArgTableRow>
</ArgTable>
