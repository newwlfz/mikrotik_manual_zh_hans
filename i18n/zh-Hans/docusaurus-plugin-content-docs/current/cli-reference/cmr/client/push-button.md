---
sidebar_key: "cli-reference/cmr/client/push-button"
sidebar_position: 3
title: "push-button"
source: https://manual.mikrotik.com/docs/cli-reference/cmr/client/push-button
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T09:50:48.986Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
---

-----------

## cmr/client/push-button 
**类型：** 命令

使用该命令，可通过客户端设备上的物理 RouterBOARD reset 按钮完成设备配对。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="multi { array-id, interface: iface_enum
 }" unset="1">Select inteface or interface list on which to search for CMR server. (default value: **all**)</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="state" typ="string">State of device pairing.</ArgTableRow>
<ArgTableRow arg="error" typ="string" unset="1">Error information, in case pairing is unsuccessfull.</ArgTableRow>
<ArgTableRow arg="peer" typ="multi { array-id, mac: macAddr
 }" unset="1">CMR server address.</ArgTableRow>
<ArgTableRow arg="peer-id" typ="string" unset="1">CMR server ID.</ArgTableRow>
</ArgTable>
