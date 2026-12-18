---
sidebar_key: "cli-reference/ipv6/nd/settings"
sidebar_position: 3
title: "settings"
source: https://manual.mikrotik.com/docs/cli-reference/ipv6/nd/settings
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T13:49:53.189Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ipv6/nd/settings
**类型：** 设置目录

IPv6 ND 菜单包含子菜单“Settings”，可用于更改全局邻居发现设置。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="router-advertisement-route-distance" typ="num">Specify the distance that must be used when installing SLAAC default route.</ArgTableRow>
<ArgTableRow arg="router-advertisement-ignored-options" typ="ubit (dns, mtu)">Lets you ignore specific received ND options such as DNS and MTU. If RA will contain such options, they simply will be ignored if selected on this list.</ArgTableRow>
</ArgTable>
