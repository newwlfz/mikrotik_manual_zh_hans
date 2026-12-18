---
sidebar_key: "cli-reference/interface/dot1x/server/state"
sidebar_position: 2
title: "state"
source: https://manual.mikrotik.com/docs/cli-reference/interface/dot1x/server/state
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T09:50:48.986Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
---

-----------

## interface/dot1x/server/state 
**条件：** !smips
**类型：** 目录

每个 Dot1X 服务器端口的状态。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum">Port.</ArgTableRow>
<ArgTableRow arg="status" typ="string">
- `authorized` - the port passes traffic.
- `un-authorized` - no device is authenticated, the port passes only EAPOL frames.
- `rejected-holding` - the RADIUS server rejected the device.
- `iface-down` - the interface is not running.
</ArgTableRow>
</ArgTable>
