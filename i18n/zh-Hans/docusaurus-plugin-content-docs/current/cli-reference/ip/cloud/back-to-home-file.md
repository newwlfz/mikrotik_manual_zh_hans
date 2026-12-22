---
sidebar_key: "cli-reference/ip/cloud/back-to-home-file"
title: "back-to-home-file"
source: https://manual.mikrotik.com/docs/cli-reference/ip/cloud/back-to-home-file
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## ip/cloud/back-to-home-file
**系统能力：** cloud-vpn
**类型：** 目录

通过 File Share 共享的目录和文件。每个共享都会在 `<serial>.routingthecloud.net` 下获得一个秘密链接，并且只要至少存在一个共享，该服务就会运行。示例请参阅 [文件共享](../../../network-management/cloud/file-share.md)。服务状态位于 [`settings`](./back-to-home-file/settings.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">共享已禁用，其链接返回 HTTP 404。</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">共享暂时无法提供，例如路由器正在请求证书时。注释行会显示原因，例如 `getting cert status: requesting SSL certificate`。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="path" typ="file">要共享的目录或文件，按 `/file/print` 中的显示方式填写，例如 `usb1/photos`。路由器会以开头的 `/` 显示它。</ArgTableRow>
<ArgTableRow arg="allow-uploads" typ="bool">目录共享的访客是否可以在其中上传文件并创建文件夹。未启用时，路由器会以 HTTP 403 拒绝上传。默认：否。</ArgTableRow>
<ArgTableRow arg="expires" typ="alt { expires: enum (never) { never:0xFFFFFFFF }
, interval: time
, date-time: date
 }">共享停止工作的时间：`never`、日期和时间（例如 `"2026-10-01 00:00:00"`）或时间间隔（例如 `1h`）。路由器会将时间间隔转换为日期。`never` 会保留共享，直到你将其移除。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="key" typ="string">共享的随机密钥，即 `url` 的最后一部分。</ArgTableRow>
<ArgTableRow arg="url" typ="string">共享页面的链接：`https://<serial>.routingthecloud.net/s/<key>`。目录共享会列出其文件；任何拥有该链接的人都可以打开它。</ArgTableRow>
<ArgTableRow arg="direct-url" typ="string">带 `?dl` 的 `url`。它会下载共享文件，或将整个目录下载为 `download.zip`。</ArgTableRow>
<ArgTableRow arg="downloads" typ="num">该共享的直接下载次数。打开共享页面不计入。</ArgTableRow>
</ArgTable>
