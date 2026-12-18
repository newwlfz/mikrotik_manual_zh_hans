---
sidebar_key: "cli-reference/system/default-configuration/script"
sidebar_position: 3
title: "script"
source: https://manual.mikrotik.com/docs/cli-reference/system/default-configuration/script
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T19:50:39.624Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## system/default-configuration/script 
**类型：** 设置目录

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="script" typ="string">Default configuration script of the device. RouterOS runs it after an installation and after a configuration reset without `no-defaults=yes` or `run-after-reset`. Lines that start with `#|` summarise what it sets up. The commands under `:if ($action = "apply")` create the configuration, the commands under `:if ($action = "revert")` remove it.</ArgTableRow>
</ArgTable>
