---
sidebar_key: "cli-reference/system/reset-configuration"
sidebar_position: 23
title: "reset-configuration"
source: https://manual.mikrotik.com/docs/cli-reference/system/reset-configuration
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T21:51:58.417Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## system/reset-configuration 
**类型：** 命令

移除配置，重启路由器并应用默认配置（如果已安装自定义默认配置脚本，则应用该脚本）。在交互式会话中，命令会先询问 `Dangerous! Reset anyway? [y/N]:`。用户将被删除，`admin` 会恢复默认密码；文件会保留。请参阅[配置管理](/docs/getting-started/configuration-management#reset-the-configuration)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="keep-users" typ="bool">Keeps the users and their passwords.</ArgTableRow>
<ArgTableRow arg="keep-apps" typ="bool"></ArgTableRow>
<ArgTableRow arg="no-defaults" typ="bool">Does not apply the default configuration after the reset.</ArgTableRow>
<ArgTableRow arg="caps-mode" typ="bool">Runs the CAPs mode script (`/system/default-configuration/caps-mode-script`) after the reset.</ArgTableRow>
<ArgTableRow arg="wps-sync-mode" typ="bool" syscap="wpssync"></ArgTableRow>
<ArgTableRow arg="skip-backup" typ="bool">Saves no backup before the reset. Without it, the router saves the configuration to `auto-before-reset.backup`.</ArgTableRow>
<ArgTableRow arg="force-v6-to-v7-configuration-upgrade" typ="bool"></ArgTableRow>
<ArgTableRow arg="shutdown" typ="bool">Powers the router off after the reset instead of rebooting. The router starts with the reset configuration when it is powered on.</ArgTableRow>
<ArgTableRow arg="run-after-reset" typ="file">Script file (`.rsc`) that runs after the reset instead of the default configuration. A script that runs longer than two minutes is stopped. Errors are logged as `error while running run-after-reset script:` followed by the error, for example `runtime limit exceeded`.</ArgTableRow>
</ArgTable>
