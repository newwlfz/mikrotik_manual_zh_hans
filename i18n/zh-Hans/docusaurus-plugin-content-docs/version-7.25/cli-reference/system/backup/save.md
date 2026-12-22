---
title: "save"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/system/backup/save
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/backup/save 
**类型：** 命令

该命令将配置保存为二进制 [备份文件](../../../getting-started/configuration-management/backup.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="file">备份文件的文件名。</ArgTableRow>
<ArgTableRow arg="password" typ="string">加密备份文件的密码。自 RouterOS v6.43 起，如果未提供密码，备份文件不加密。</ArgTableRow>
<ArgTableRow arg="dont-encrypt" typ="bool">禁用备份文件加密。自 RouterOS v6.43 起，如果未提供密码，备份文件不加密。</ArgTableRow>
<ArgTableRow arg="encryption" typ="enum (aes-sha256 | rc4) { aes-sha256:0, rc4:1 }">用于加密备份文件的加密算法。`rc4` 不是安全的加密方法，仅用于与旧版 RouterOS 兼容。</ArgTableRow>
</ArgTable>
