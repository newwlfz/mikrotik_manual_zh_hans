---
sidebar_key: "cli-reference/interface/ethernet/switch/qos"
title: "qos"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/qos
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T23:07:38.462Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/ethernet/switch/qos
**系统能力：** rbswitch 和 crs_prestera
**类型：** Directory

整个 QoS 硬件配置位于 `/in/eth/sw/qos` 下。这种集中管理方式可将所有与 QoS 相关的配置项保存在同一位置，便于使用 `/in/eth/sw/qos/export` 监控和导出设置。

QoS 条目有两个主要标志指示器：

- **H** - 硬件卸载表项。
- **I** - 非活动表项。
