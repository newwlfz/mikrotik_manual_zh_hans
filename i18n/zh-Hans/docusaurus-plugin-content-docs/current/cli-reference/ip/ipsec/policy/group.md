---
sidebar_key: "cli-reference/ip/ipsec/policy/group"
sidebar_position: 1
title: "group"
source: https://manual.mikrotik.com/docs/cli-reference/ip/ipsec/policy/group
captured_at: '2026-12-23T17:12:36.472Z'
---

-----------

## ip/ipsec/policy/group 
**类型：** 目录

该菜单可创建供策略模板使用的附加策略组。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default">是否为默认项。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">组名称。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum">该组中的策略所应用的接口。</ArgTableRow>
</ArgTable>
