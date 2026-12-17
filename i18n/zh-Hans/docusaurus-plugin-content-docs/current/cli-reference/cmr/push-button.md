---
sidebar_key: "cli-reference/cmr/push-button"
sidebar_position: 5
title: "push-button"
source: https://manual.mikrotik.com/docs/cli-reference/cmr/push-button
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T18:09:18.188Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## cmr/push-button
**类型：** 命令

使用此命令，可通过服务器设备上 RouterBOARD 的物理 reset 按钮完成设备配对。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="multi { array-id, interface: iface_enum
 }" unset="1">Select interface or interface list on which to search for CMR client. Default: all.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="state" typ="string">State of device pairing.</ArgTableRow>
<ArgTableRow arg="error" typ="string" unset="1">Error information, in case pairing is unsuccessful.</ArgTableRow>
<ArgTableRow arg="peer" typ="multi { array-id, mac: macAddr
 }" unset="1">Peer address.</ArgTableRow>
<ArgTableRow arg="peer-id" typ="string" unset="1">Peer ID.</ArgTableRow>
</ArgTable>
