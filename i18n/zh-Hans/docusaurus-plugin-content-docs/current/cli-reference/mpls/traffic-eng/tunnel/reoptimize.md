---
sidebar_key: "cli-reference/mpls/traffic-eng/tunnel/reoptimize"
sidebar_position: 1
title: "reoptimize"
source: https://manual.mikrotik.com/docs/cli-reference/mpls/traffic-eng/tunnel/reoptimize
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## mpls/traffic-eng/tunnel/reoptimize 
**条件：** !smips
**类型：** 命令

在头端路由器上启动 CSPF 路径重新计算，无需等待路径的 `reoptimize-interval`：当 CSPF 为隧道找到更优路径时，隧道会切换。该命令没有用于选择隧道的参数。
