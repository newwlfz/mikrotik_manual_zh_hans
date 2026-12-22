---
sidebar_key: "cli-reference/interface/ethernet/cable-test"
sidebar_position: 2
title: "cable-test"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/cable-test
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/ethernet/cable-test 
**类型：** 命令

检测断线和短路的线对，以及到故障点的距离。仅部分设备支持，请参阅[检测网线问题](../../../wired-connections.md#detect-cable-problems)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">接口的名称。</ArgTableRow>
<ArgTableRow arg="status" typ="enum (unknown | link-ok | no-link | initializing | auto-init-failed)"></ArgTableRow>
<ArgTableRow arg="cable-pairs" typ="multi { array-id, array-id, mac-mask: composite { status: enum (normal | shorted | open | unknown | line-driver | mismatch)
, cable-length: enum (?) { ?:0xffffffff }
 }
 }">每对线缆的状态以及故障点距离（以米为单位），例如 `open:4`。当另一端未插接时，该距离即为线缆长度。</ArgTableRow>
</ArgTable>
