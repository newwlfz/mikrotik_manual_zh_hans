---
sidebar_key: "cli-reference/cmr/upgrade/trigger"
sidebar_position: 3
title: "trigger"
source: https://manual.mikrotik.com/docs/cli-reference/cmr/upgrade/trigger
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## cmr/upgrade/trigger
**软件包：** cmr
**类型：** 命令

立即启动所选规则的任务，无需等待计划时间。同一时间只运行一个升级任务；若在任务进行期间触发另一条规则，新任务将进入[排队状态](./job.md#cmr-upgrade-job)，直到当前任务完成。

触发操作会强制提前升级该规则覆盖的设备：任务立即运行，并升级每台有更新版本可用的覆盖设备，无需等待计划时间。已是最新版本的覆盖设备会被跳过，因此本次运行的计数器只统计已升级的设备。若要单独升级某台设备而不受其规则限制，请参阅 [`/cmr/device/upgrade`](../device.md)。
