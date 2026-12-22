---
sidebar_key: "cli-reference/system/package/local-update/download-all"
sidebar_position: 1
title: "download-all"
source: https://manual.mikrotik.com/docs/cli-reference/system/package/local-update/download-all
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/package/local-update/download-all
**类型：** 命令

从本地软件包服务器下载已安装在路由器上且与路由器架构匹配的软件包。下载的软件包会保存在根目录中，并在下次重启时安装。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="download-beta" typ="bool">是否包含 beta 版本。若不包含，则不会下载服务器上的 beta 版本。</ArgTableRow>
<ArgTableRow arg="reboot-after-download" typ="bool">所有软件包下载完成后是否自动重启设备。</ArgTableRow>
</ArgTable>
