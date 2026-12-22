---
sidebar_key: "cli-reference/system/sup-output"
sidebar_position: 33
title: "sup-output"
source: https://manual.mikrotik.com/docs/cli-reference/system/sup-output
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## system/sup-output
**类型：** 命令

创建技术支持输出文件（`supout.rif`），即路由器的诊断快照，供 MikroTik 技术支持使用，并在 `created` 中显示进度。该文件为编码格式，可在您的 MikroTik 账户中使用 Supout.rif 查看器打开。参阅 [Supout.rif](../../getting-started/supout-rif.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">文件名，或用于写入文件夹的路径，例如 `usb1/supout`。如果名称没有扩展名，RouterOS 会添加 `.rif` 扩展名，因此使用 `supout.rif` 时写入的也是 `supout.rif`。默认值：supout。</ArgTableRow>
<ArgTableRow arg="output-width" typ="num" unset="1">文件中命令输出的宽度。当查看器显示的输出被截断或换行时，请使用更大的值，例如 `300`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="created" typ="num">文件写入进度百分比，从开始一直到 `100%`。</ArgTableRow>
</ArgTable>
