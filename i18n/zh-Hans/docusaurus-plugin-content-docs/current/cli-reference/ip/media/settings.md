---
sidebar_key: "cli-reference/ip/media/settings"
sidebar_position: 1
title: "settings"
source: https://manual.mikrotik.com/docs/cli-reference/ip/media/settings
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T10:19:31.791Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/media/settings
**条件：** !smips
**类型：** 设置目录

[`/ip/media`](/docs/cli-reference/ip/media) 中所有 DLNA 媒体服务器共享的设置。参阅 [DLNA 媒体服务器](/docs/storage/dlna)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="thumbnails" typ="string">Comma separated list of filenames (should end with .jpg). If name of a file in a directory matches any filename in the list, that file is treated as a thumbnail to any media file in that directory: it is no longer listed as a picture, and players show it as the cover picture of the other files. See [DLNA Media Server](/docs/storage/dlna). Default: empty.</ArgTableRow>
</ArgTable>
