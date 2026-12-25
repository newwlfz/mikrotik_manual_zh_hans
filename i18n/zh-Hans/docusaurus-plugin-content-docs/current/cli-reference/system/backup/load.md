---
sidebar_key: "cli-reference/system/backup/load"
sidebar_position: 2
title: "load"
source: https://manual.mikrotik.com/docs/cli-reference/system/backup/load
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## system/backup/load
**类型：** 命令

从 [备份文件](../../../getting-started/configuration-management.md) 加载由 `/system/backup/save` 保存的配置，确认后重启路由器。

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="name" typ="file">备份文件的名称，即传给 `save` 的名称（不含 `.backup` 扩展名）。</ArgTableRow>
<ArgTableRow arg="password" typ="string">用于解密备份文件的密码。省略时，RouterOS 会提示输入。对于未加密的备份，任意密码均可。</ArgTableRow>
<ArgTableRow arg="force-v6-to-v7-configuration-upgrade" typ="bool">是否加载在 RouterOS v6 上制作的备份并将其配置转换为 v7。该标志对在 v7 上制作的备份无效。</ArgTableRow>
</ArgTable>
