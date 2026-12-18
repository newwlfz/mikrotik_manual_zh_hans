---
sidebar_key: "cli-reference/system/package/local-update/download-all"
sidebar_position: 1
title: "download-all"
source: https://manual.mikrotik.com/docs/cli-reference/system/package/local-update/download-all
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T21:22:48.478Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## system/package/local-update/download-all
**类型：** 命令

从本地软件包服务器下载已安装在路由器上且与路由器架构匹配的软件包。下载的软件包会保存在根目录中，并在下次重启时安装。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="download-beta" typ="bool">Whether to include beta versions. Without it, a beta version on the server is not downloaded.</ArgTableRow>
<ArgTableRow arg="reboot-after-download" typ="bool">Whether to automatically reboot the device after all packages finish downloading.</ArgTableRow>
</ArgTable>
