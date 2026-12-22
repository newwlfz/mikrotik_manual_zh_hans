---
sidebar_key: "cli-reference/system/package"
title: "package"
source: https://manual.mikrotik.com/docs/cli-reference/system/package
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/package 
**类型：** 目录

在此菜单中执行的命令仅在路由器重启后生效。在此之前，可自由安排或撤销已设置的操作。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该软件包已禁用，或尚未安装（带有 `A`）。</ArgTableRow>
<ArgTableRow arg="A" typ="available">该软件包可在下载服务器上获取，但尚未安装。运行 `/system/package/update/check-for-updates` 后，它会在列表中显示；`enable` 和 `apply-changes` 会下载并安装它。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">软件包的名称。</ArgTableRow>
<ArgTableRow arg="version" typ="string">软件包的版本。</ArgTableRow>
<ArgTableRow arg="build-time" typ="date">包的构建日期和时间。</ArgTableRow>
<ArgTableRow arg="scheduled" typ="enum ( | scheduled for uninstall | scheduled for disable | scheduled for enable | Use `apply-changes` to proceed with install) { :0, scheduled for uninstall:1, scheduled for disable:2, scheduled for enable:3, Use `apply-changes` to proceed with install:4 }">下次重启后为包安排的定时操作。</ArgTableRow>
<ArgTableRow arg="bundle" typ="enum">此软件包所属的捆绑包。</ArgTableRow>
<ArgTableRow arg="size" typ="num">软件包的大小，单位为字节。</ArgTableRow>
</ArgTable>
