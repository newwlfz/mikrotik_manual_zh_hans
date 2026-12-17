---
sidebar_key: "cli-reference/interface/detect-internet"
title: "detect-internet"
source: https://manual.mikrotik.com/docs/cli-reference/interface/detect-internet
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T21:39:31.834Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/detect-internet
**类型：** 设置目录

Detect Internet 设置会根据接口链路、经由该接口的路由，以及 `cloud.mikrotik.com` 是否通过该接口在 UDP 端口 30000 上响应，为 `detect-interface-list` 中的每个接口确定一个状态（参见 [`state`](/docs/cli-reference/interface/detect-internet/state)），并将这些接口添加到此处设置的 LAN、WAN 和 internet 接口列表中。参见 [Detect Internet](/docs/cli-reference/interface/detect-internet)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="detect-interface-list" typ="enum">Interface list whose interfaces Detect Internet watches. `none` turns Detect Internet off. Default: none.</ArgTableRow>
<ArgTableRow arg="lan-interface-list" typ="enum">Interface list that gets the interfaces in the `lan` state as dynamic members, with the comment `LAN detected`. Default: none.</ArgTableRow>
<ArgTableRow arg="wan-interface-list" typ="enum">Interface list that gets the interfaces in the `wan` state as dynamic members, with the comment `WAN detected`. Default: none.</ArgTableRow>
<ArgTableRow arg="internet-interface-list" typ="enum">Interface list that gets the interfaces in the `internet` state as dynamic members, with the comment `INTERNET detected`. Default: none.</ArgTableRow>
<ArgTableRow arg="request-interval" typ="time">Sets how often the router checks the cloud: it sends its UDP message to `cloud.mikrotik.com` at half of this interval, about every minute with `2m`. With the default, an `internet` interface falls back to `wan` after about 4 minutes without an answer. Range: 1m..1d. Default: 2m.</ArgTableRow>
</ArgTable>
