---
sidebar_key: "cli-reference/import"
sidebar_position: 14
title: "import"
source: https://manual.mikrotik.com/docs/cli-reference/import
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T20:38:13.918Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## import 
**类型：** 命令

逐行运行脚本文件（`.rsc`），例如用 `export` 生成的配置。import 会把内容加入现有配置，并在第一条失败的行处停止；该行之前的行仍保持生效。请参阅[配置管理](/docs/getting-started/configuration-management#import-a-configuration)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="file-name" typ="file">Script file to run.</ArgTableRow>
<ArgTableRow arg="from-line" typ="num">Starts the import at this line of the file. Works only with `verbose=yes`; without it, the router warns `from-line parameter does not work for non-verbose import` and runs the whole file.</ArgTableRow>
<ArgTableRow arg="verbose" typ="enum (no | yes | progress)">With `yes`, prints each line with its number (`#line N`) before it runs, so the output shows where the import stops. With `no`, runs the file without printing the lines.</ArgTableRow>
<ArgTableRow arg="dry-run" typ="switch">Checks the file without changing the configuration and reports `No syntax errors found in the import file` when it finds none. Works only with `verbose=yes`; without it, the import fails with `dry-run parameter cannot be used in non-verbose mode`.</ArgTableRow>
</ArgTable>
