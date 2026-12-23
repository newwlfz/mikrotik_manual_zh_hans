---
sidebar_key: "cli-reference/system/default-configuration/caps-mode-script"
sidebar_position: 1
title: "caps-mode-script"
source: https://manual.mikrotik.com/docs/cli-reference/system/default-configuration/caps-mode-script
captured_at: '2026-12-23T17:12:36.472Z'
---

-----------

## system/default-configuration/caps-mode-script 
**类型：** 设置目录

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="caps-mode-script" typ="string">当重置操作启动 CAPs 模式（`/system/reset-configuration caps-mode=yes` 或重置按钮）时，使用该 CAP 配置脚本替代 `script`。该脚本将 Ethernet 接口添加到网桥 `bridgeLocal`，在网桥上添加 DHCP Client，并将无线接口设置为由 CAPsMAN 管理。</ArgTableRow>
</ArgTable>
