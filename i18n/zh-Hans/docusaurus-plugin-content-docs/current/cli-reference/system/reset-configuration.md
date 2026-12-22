---
sidebar_key: "cli-reference/system/reset-configuration"
sidebar_position: 23
title: "reset-configuration"
source: https://manual.mikrotik.com/docs/cli-reference/system/reset-configuration
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T03:26:24.076Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/reset-configuration 
**类型：** 命令

移除配置，重启路由器并应用默认配置（如果已安装自定义默认配置脚本，则应用该脚本）。在交互式会话中，命令会先询问 `Dangerous! Reset anyway? [y/N]:`。用户将被删除，`admin` 会恢复默认密码；文件会保留。请参阅[配置管理](../../getting-started/configuration-management.md#reset-the-configuration)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="keep-users" typ="bool">保留用户及其密码。</ArgTableRow>
<ArgTableRow arg="keep-apps" typ="bool"></ArgTableRow>
<ArgTableRow arg="no-defaults" typ="bool">Does not apply the default configuration after the reset.</ArgTableRow>
<ArgTableRow arg="caps-mode" typ="bool">重置后运行 CAPs 模式脚本（`/system/default-configuration/caps-mode-script`）。</ArgTableRow>
<ArgTableRow arg="wps-sync-mode" typ="bool" syscap="wpssync"></ArgTableRow>
<ArgTableRow arg="skip-backup" typ="bool">重置前不保存备份。若不使用该参数，路由器会将配置保存到 `auto-before-reset.backup`。</ArgTableRow>
<ArgTableRow arg="force-v6-to-v7-configuration-upgrade" typ="bool"></ArgTableRow>
<ArgTableRow arg="shutdown" typ="bool">复位后关闭路由器电源而不是重新启动。重新上电时，路由器使用复位配置启动。</ArgTableRow>
<ArgTableRow arg="run-after-reset" typ="file">复位后运行的脚本文件（`.rsc`），用于替代默认配置。运行时间超过两分钟的脚本会被停止。错误会记录为 `error while running run-after-reset script:`，后接错误信息，例如 `runtime limit exceeded`。</ArgTableRow>
</ArgTable>
