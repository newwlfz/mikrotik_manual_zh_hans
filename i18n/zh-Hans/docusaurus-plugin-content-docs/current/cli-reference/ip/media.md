---
sidebar_key: "cli-reference/ip/media"
title: "media"
source: https://manual.mikrotik.com/docs/cli-reference/ip/media
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/media 
**条件：** !smips
**类型：** 目录

DLNA 媒体服务器。每条条目将一个磁盘文件夹中的媒体文件共享给某个接口上的播放器：该条目在该接口上通过 SSDP 宣告自身，并通过 HTTP 在 TCP 端口 2828 上提供文件服务。标记为 `D` 的条目由磁盘媒体共享创建（`media-sharing` 位于 `/disk`，`auto-media-sharing` 位于 `/disk/settings`）。参阅 [DLNA 媒体服务器](../../storage/dlna.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">Disabled：服务器不运行。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">Dynamic：由磁盘媒体共享为磁盘或 Tmpfs 文件夹创建（`/disk` 中的 `media-sharing`，或 `/disk/settings` 中的 `auto-media-sharing`），按系统身份和磁盘插槽命名。动态条目无法编辑或删除（`failure: can't edit dynamic object`）；请改为关闭该磁盘的 `media-sharing`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="path" typ="file">服务器共享其媒体文件所在磁盘上的文件夹，例如 `usb1/media`，或磁盘的根文件夹（`usb1`）。未设置 `path` 时，服务器共享路由器的整个文件列表。其子文件夹显示为文件夹。扩展名为小写的视频、音乐和图片文件会被列出；其他文件以及扩展名为大写的文件（如 `.MP4`）不会列出。当文件夹不存在时，`status` 显示 `Error, can't find directory`。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">服务器运行的接口。服务器仅在该接口上宣告自身并处理请求。监听器会在所有接口上接受连接，但经其他接口到达的针对该服务器的请求会收到 HTTP 404 错误；防火墙会阻止来自 WAN 的访问。</ArgTableRow>
<ArgTableRow arg="friendly-name" typ="string">播放器显示的服务器名称。默认：MikroTik Home Media Server。</ArgTableRow>
<ArgTableRow arg="allowed-ip" typ="ipAddr">服务器仅为此 IP 地址提供内容。其他设备无法获取内容。仅支持单个地址；不接受子网。`0.0.0.0` 允许接口上的所有设备。不能与 `allowed-hostname` 同时设置。默认：0.0.0.0。</ArgTableRow>
<ArgTableRow arg="allowed-hostname" typ="string">仅允许此主机名对应的 IP 地址访问内容，该主机名以本路由器的 DHCP Server 所知晓的为准（即租约的 `host-name`）。匹配为精确匹配，区分大小写。留空允许所有设备。不能与 `allowed-ip` 同时设置（`failure: can't set both allowed IP and allowed hostname`）。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="status" typ="string">
- `Running` - The server runs and serves files.
- `Error, can't find directory` - The folder in `path` does not exist.
</ArgTableRow>
</ArgTable>
