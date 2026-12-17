---
sidebar_key: "cli-reference/cmr/upgrade/job/show-devices"
sidebar_position: 2
title: "show-devices"
source: https://manual.mikrotik.com/docs/cli-reference/cmr/upgrade/job/show-devices
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T18:09:18.188Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## cmr/upgrade/job/show-devices 
**软件包：** cmr
**类型：** 命令

显示所选任务涵盖的设备。计划任务仅在任务启动时才解析其设备列表，因此尚未启动的任务的输出可能为空。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="L" typ="controller">Include the CMR server itself (self-client).</ArgTableRow>
</ArgTable>
