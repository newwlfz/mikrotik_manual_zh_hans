---
title: "download-all"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/system/package/local-update/download-all
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/package/local-update/download-all
**类型：** 命令

下载本地软件包服务器上所有可用且兼容（与设备架构匹配）的软件包。下载的软件包保存在根目录中。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="download-beta" typ="bool">下载所有兼容软件包时是否包含 beta 软件包。</ArgTableRow>
<ArgTableRow arg="reboot-after-download" typ="bool">所有软件包下载完成后是否自动重启设备。</ArgTableRow>
</ArgTable>
