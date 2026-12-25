---
sidebar_key: "cli-reference/cmr/upgrade/job/run-next"
sidebar_position: 1
title: "run-next"
source: https://manual.mikrotik.com/docs/cli-reference/cmr/upgrade/job/run-next
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## cmr/upgrade/job/run-next
**软件包：** cmr
**类型：** 命令

立即运行下一个已计划的升级作业。对于升级规则中的作业，该作业会作为一次新的运行启动，而原本已计划的作业仍保持已计划状态。使用 `/cmr/device/upgrade` 计划的作业没有需要保留的计划，因此该作业本身会启动。同一时间只运行一个升级作业，因此在另一个作业正在进行时启动的作业会排队，而不会被中断。
