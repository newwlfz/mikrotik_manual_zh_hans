---
sidebar_key: "cli-reference/ip/media"
title: "media"
source: https://manual.mikrotik.com/docs/cli-reference/ip/media
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/media 
**Conditions:** !smips
**类型：** Directory

DLNA 媒体服务器。每条条目将一个磁盘文件夹中的媒体文件共享给某个接口上的播放器：该条目在该接口上通过 SSDP 宣告自身，并通过 HTTP 在 TCP 端口 2828 上提供文件服务。标记为 `D` 的条目由磁盘媒体共享创建（`media-sharing` 位于 `/disk`，`auto-media-sharing` 位于 `/disk/settings`）。参阅 [DLNA 媒体服务器](/docs/storage/dlna)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">Disabled：服务器不运行。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">Dynamic：由磁盘媒体共享为磁盘或 tmpfs 文件夹创建（`/disk` 中的 `media-sharing`，或 `/disk/settings` 中的 `auto-media-sharing`），以身份标识和磁盘槽位命名。动态条目无法编辑或删除（`failure: can't edit dynamic object`）；请改为关闭该磁盘的 `media-sharing`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="path" typ="file">服务器共享媒体文件所在的磁盘文件夹，例如 `usb1/media`，或磁盘的根文件夹（`usb1`）。未设置 `path` 时，服务器共享路由器的完整文件列表。其子文件夹显示为文件夹。扩展名为小写的视频、音乐和图片文件会被列出；其他文件以及扩展名为大写的文件（如 `.MP4`）不会列出。文件夹不存在时，`status` 显示 `Error, can't find directory`。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">服务器运行所在的接口。服务器仅在该接口上通告自身并处理请求。监听器接受所有接口上的连接，但经其他接口到达的、针对该服务器的请求会收到 HTTP 404 错误；防火墙会阻止 WAN 访问。</ArgTableRow>
<ArgTableRow arg="friendly-name" typ="string">播放器显示的服务器名称。默认：MikroTik Home Media Server。</ArgTableRow>
<ArgTableRow arg="allowed-ip" typ="ipAddr">服务器唯一提供服务的 IP 地址。其他设备不会获得内容。仅限一个地址；子网会被拒绝。`0.0.0.0` 允许接口上的所有设备。不能与 `allowed-hostname` 同时设置。默认：0.0.0.0。</ArgTableRow>
<ArgTableRow arg="allowed-hostname" typ="string">仅允许此主机名对应的 IP 地址访问内容，该主机名以本路由器 DHCP 服务器所知为准（即租约的 `host-name`）。匹配必须完全一致且区分大小写。留空则允许所有设备。不能与 `allowed-ip` 同时设置（`failure: can't set both allowed IP and allowed hostname`）。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="status" typ="string">
- `Running` - 服务器正在运行并提供文件。
- `Error, can't find directory` - `path` 中的文件夹不存在。
</ArgTableRow>
</ArgTable>
