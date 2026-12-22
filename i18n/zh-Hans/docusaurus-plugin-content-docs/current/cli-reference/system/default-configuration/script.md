---
sidebar_key: "cli-reference/system/default-configuration/script"
sidebar_position: 3
title: "script"
source: https://manual.mikrotik.com/docs/cli-reference/system/default-configuration/script
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/default-configuration/script 
**类型：** 设置目录

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="script" typ="string">设备的默认配置脚本。RouterOS 会在安装后以及未使用 `no-defaults=yes` 或 `run-after-reset` 进行配置重置后运行该脚本。以 `#|` 开头的行概括了该脚本所设置的配置。`:if ($action = "apply")` 下的命令用于创建配置，`:if ($action = "revert")` 下的命令用于移除配置。</ArgTableRow>
</ArgTable>
