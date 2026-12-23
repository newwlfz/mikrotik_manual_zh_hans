---
sidebar_key: "cli-reference/interface/dot1x/server/state"
sidebar_position: 2
title: "state"
source: https://manual.mikrotik.com/docs/cli-reference/interface/dot1x/server/state
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/dot1x/server/state 
**Conditions:** !smips
**类型：** Directory

每个 Dot1X 服务器端口的状态。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum">Port.</ArgTableRow>
<ArgTableRow arg="status" typ="string">
- `authorized` - 端口放行流量。
- `un-authorized` - 没有设备通过认证，端口仅放行 EAPOL 帧。
- `rejected-holding` - RADIUS 服务器拒绝了该设备。
- `iface-down` - 接口未运行。
</ArgTableRow>
</ArgTable>
