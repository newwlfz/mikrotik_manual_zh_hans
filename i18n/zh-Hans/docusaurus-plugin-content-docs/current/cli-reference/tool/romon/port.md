---
sidebar_key: "cli-reference/tool/romon/port"
sidebar_position: 3
title: "port"
source: https://manual.mikrotik.com/docs/cli-reference/tool/romon/port
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## tool/romon/port
**类型：** 目录

参与 [RoMON 网络](../../../management-tools.md#choose-ports) 的端口。

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="*" typ="default">default</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="interface" typ="iface_enum { all }" mandatory="1">参与 RoMON 的接口；可以是单个接口，也可以是内置通配符 `all`。不接受主接口（如网桥）——请指定物理端口。预配置的 `all` 条目不能再次添加，也不能删除、启用或禁用；只能修改其 `cost`、`forbid` 和 `secrets`。</ArgTableRow>
<ArgTableRow arg="forbid" typ="bool">匹配的接口是允许还是禁止加入 RoMON 网络。</ArgTableRow>
<ArgTableRow arg="cost" typ="num">端口的开销。所有具体端口条目的优先级都高于 `interface=all` 的通配符条目。</ArgTableRow>
<ArgTableRow arg="secrets" typ="multi { array-id, name: string
 }">用于 RoMON 消息哈希的各个端口密钥列表。</ArgTableRow>
</ArgTable>
