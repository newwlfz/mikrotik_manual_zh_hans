---
sidebar_key: "cli-reference/interface/detect-internet"
title: "detect-internet"
source: https://manual.mikrotik.com/docs/cli-reference/interface/detect-internet
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## interface/detect-internet
**类型：** 设置目录

Detect Internet 设置会根据接口链路、经由该接口的路由，以及 `cloud.mikrotik.com` 是否通过该接口在 UDP 端口 30000 上响应，为 `detect-interface-list` 中的每个接口确定一个状态（参见 [`state`](./detect-internet/state.md)），并将这些接口添加到此处设置的 LAN、WAN 和 internet 接口列表中。参见 [Detect Internet](./detect-internet.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="detect-interface-list" typ="enum">Detect Internet 监听的接口列表。`none` 会关闭 Detect Internet。默认值：none。</ArgTableRow>
<ArgTableRow arg="lan-interface-list" typ="enum">用于将处于 `lan` 状态的接口作为动态成员加入的接口列表，注释为 `LAN detected`。默认值：none。</ArgTableRow>
<ArgTableRow arg="wan-interface-list" typ="enum">用于将处于 `wan` 状态的接口作为动态成员加入的接口列表，注释为 `WAN detected`。默认值：none。</ArgTableRow>
<ArgTableRow arg="internet-interface-list" typ="enum">用于将处于 `internet` 状态的接口作为动态成员加入的接口列表，注释为 `INTERNET detected`。默认值：none。</ArgTableRow>
<ArgTableRow arg="request-interval" typ="time">设置路由器检查云的频率：路由器以该间隔的一半向 `cloud.mikrotik.com` 发送 UDP 报文；使用 `2m` 时大约每分钟发送一次。使用默认值时，`internet` 接口在约 4 分钟无响应后会回退到 `wan`。范围：1m..1d。默认值：2m。</ArgTableRow>
</ArgTable>
