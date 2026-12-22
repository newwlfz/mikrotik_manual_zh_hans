---
title: "settings"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/ip/media/settings
captured_at: '2026-12-12T06:33:11.813Z'
---

-----------

## ip/media/settings
**条件：** !smips
**类型：** 设置目录

[`/ip/media`](/docs/7.25/cli-reference/ip) 中所有 DLNA 媒体服务器共享的设置。参阅 [DLNA 媒体服务器](../../../storage/dlna.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="thumbnails" typ="string">Comma separated list of filenames (should end with .jpg). If name of a file in a directory matches any filename in the list, that file is treated as a thumbnail to any media file in that directory: it is no longer listed as a picture, and players show it as the cover picture of the other files. See [DLNA 媒体服务器](../../../storage/dlna.md). Default: empty.</ArgTableRow>
</ArgTable>
