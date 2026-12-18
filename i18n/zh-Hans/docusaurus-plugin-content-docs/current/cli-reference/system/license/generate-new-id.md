---
sidebar_key: "cli-reference/system/license/generate-new-id"
sidebar_position: 1
title: "generate-new-id"
source: https://manual.mikrotik.com/docs/cli-reference/system/license/generate-new-id
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T20:52:04.474Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## system/license/generate-new-id 
**系统能力：** chr
**类型：** 命令

为 CHR 实例生成新的唯一 system ID。在首次启动后、申请试用许可证之前使用；当从同一磁盘镜像部署多个 CHR 实例时，可避免出现相同的 system ID。

:::warning
此命令只能在运行 Free 许可证级别的 CHR 上使用。已应用试用许可证或付费许可证后，请勿使用此命令。
:::
