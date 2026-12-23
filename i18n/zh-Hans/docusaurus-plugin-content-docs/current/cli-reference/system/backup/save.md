---
sidebar_key: "cli-reference/system/backup/save"
sidebar_position: 3
title: "save"
source: https://manual.mikrotik.com/docs/cli-reference/system/backup/save
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## system/backup/save 
**类型：** Command

以二进制[备份文件](/docs/getting-started/configuration-management)的形式保存整个路由器配置。备份文件会出现在 `/file` 菜单中，可从路由器复制出来。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="file">备份文件的名称。文件保存为 `<name>.backup`，并显示在 `/file` 菜单中。</ArgTableRow>
<ArgTableRow arg="password" typ="string">用于加密备份文件的密码。未提供密码时，备份以未加密方式保存。</ArgTableRow>
<ArgTableRow arg="dont-encrypt" typ="bool">即使已提供 `password`，也以未加密方式保存备份。默认：no。</ArgTableRow>
<ArgTableRow arg="encryption" typ="enum (aes-sha256 | rc4) { aes-sha256:0, rc4:1 }">
提供 `password` 时使用的加密算法。
- `aes-sha256`（默认）- 使用 AES 和 SHA-256 加密。
- `rc4` - 旧式弱算法，为兼容较旧 RouterOS 版本而保留。
</ArgTableRow>
</ArgTable>
