---
sidebar_key: "cli-reference/cmr/client/push-button"
sidebar_position: 3
title: "push-button"
source: https://manual.mikrotik.com/docs/cli-reference/cmr/client/push-button
captured_at: '2026-12-23T17:12:36.472Z'
---

-----------

## cmr/client/push-button 
**类型：** 命令

使用该命令，可通过客户端设备上的物理 RouterBOARD reset 按钮完成设备配对。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="multi { array-id, interface: iface_enum
 }" unset="1">选择要用于搜索 CMR 服务器的接口或接口列表。（默认值：**all**）</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="state" typ="string">设备配对状态。</ArgTableRow>
<ArgTableRow arg="error" typ="string" unset="1">配对失败时的错误信息。</ArgTableRow>
<ArgTableRow arg="peer" typ="multi { array-id, mac: macAddr
 }" unset="1">CMR 服务器地址。</ArgTableRow>
<ArgTableRow arg="peer-id" typ="string" unset="1">CMR 服务器 ID。</ArgTableRow>
</ArgTable>
