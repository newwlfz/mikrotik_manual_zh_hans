---
sidebar_key: "cli-reference/interface/ethernet/switch/rule/reset-counters"
sidebar_position: 2
title: "reset-counters"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/rule/reset-counters
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
---

-----------

## interface/ethernet/switch/rule/reset-counters
**系统能力：** rbswitch 和 crs_prestera
**类型：** Command

清除指定交换机规则的字节和数据包计数器。将规则编号作为参数传入，例如 `reset-counters 0`。在没有 ACL 计数器的交换机上，该命令不可用。
