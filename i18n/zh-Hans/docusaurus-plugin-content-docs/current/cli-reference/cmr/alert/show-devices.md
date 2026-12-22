---
sidebar_key: "cli-reference/cmr/alert/show-devices"
sidebar_position: 1
title: "show-devices"
source: https://manual.mikrotik.com/docs/cli-reference/cmr/alert/show-devices
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## cmr/alert/show-devices 
**软件包：** cmr
**类型：** 命令

列出告警规则的状态告警处于活动状态的设备，并为每个设备显示状态标志（参见以下标志）。事件告警不会保持活动状态，因此不会列出任何设备。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="p" typ="remote-pending">控制器请求配对。</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">设备未激活。</ArgTableRow>
<ArgTableRow arg="S" typ="stale">无连接（已过期）。</ArgTableRow>
<ArgTableRow arg="L" typ="controller">CMR 服务器本身（self-client）。</ArgTableRow>
<ArgTableRow arg="C" typ="connected">设备已连接。</ArgTableRow>
<ArgTableRow arg="U" typ="upgrade-available">有可用的较新更新。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="on-only" typ="bool">仅显示告警规则处于启用状态的设备。</ArgTableRow>
</ArgTable>
