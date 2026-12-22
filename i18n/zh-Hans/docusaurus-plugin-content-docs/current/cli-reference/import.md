---
sidebar_key: "cli-reference/import"
sidebar_position: 14
title: "import"
source: https://manual.mikrotik.com/docs/cli-reference/import
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## import 
**类型：** 命令

逐行运行脚本文件（`.rsc`），例如用 `export` 生成的配置。import 会把内容加入现有配置，并在第一条失败的行处停止；该行之前的行仍保持生效。请参阅[配置管理](../getting-started/configuration-management.md#import-a-configuration)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="file-name" typ="file">要运行的脚本文件。</ArgTableRow>
<ArgTableRow arg="from-line" typ="num">从文件的该行开始执行 import。仅在 `verbose=yes` 时有效；否则路由器会警告 `from-line parameter does not work for non-verbose import` 并运行整个文件。</ArgTableRow>
<ArgTableRow arg="verbose" typ="enum (no | yes | progress)">为 `yes` 时，在执行每一行之前打印其行号（`#line N`），因此输出会显示 import 停止的位置。为 `no` 时不打印行直接运行文件。</ArgTableRow>
<ArgTableRow arg="dry-run" typ="switch">在不更改配置的情况下检查文件，未发现语法错误时报告 `No syntax errors found in the import file`。仅在 `verbose=yes` 时有效；否则 import 会失败并提示 `dry-run parameter cannot be used in non-verbose mode`。</ArgTableRow>
</ArgTable>
