---
title: "qos"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/interface/ethernet/switch/qos
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T01:31:19.241Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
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
