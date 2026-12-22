---
title: "settings"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/app/settings
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T14:40:43.544Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## app/settings 
**系统能力：** app
**软件包：** container
**类型：** 设置目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="disk" typ="enum (none)">全局设置，用于指定执行存储操作时使用的磁盘</ArgTableRow>
<ArgTableRow arg="router-ip" typ="ipAddr">手动指定可访问当前 RouterOS 设备的 IP 地址</ArgTableRow>
<ArgTableRow arg="lan-bridge" typ="iface_enum { none }">Manually specifies the bridge interface that represents the local area network</ArgTableRow>
<ArgTableRow arg="media-path" typ="file">手动指定存储所有媒体文件的目录路径</ArgTableRow>
<ArgTableRow arg="download-path" typ="file">手动指定存放所有已下载内容的目录路径</ArgTableRow>
<ArgTableRow arg="show-in-webfig" typ="bool">控制是否在 WebFig 登录页面显示已启用应用的链接</ArgTableRow>
<ArgTableRow arg="auto-update" typ="bool">全局设置，为所有已安装的应用软件包启用自动更新</ArgTableRow>
<ArgTableRow arg="registry-mirrors" typ="multi { array-id, array-id, src-and-dst: composite { src: string
, dst: string
 }
 }">指定一个或多个 registry 镜像 URL，用于获取 Container 镜像</ArgTableRow>
<ArgTableRow arg="app-store-urls" typ="multi { array-id, app-store-url: string
 }">自定义应用商店的 URL。必须指向一个 YAML 数组，其中每个应用为一个元素</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="assumed-router-ip" typ="ipAddr">自动检测到的 RouterOS 设备的网络 IP 地址</ArgTableRow>
<ArgTableRow arg="assumed-lan-bridge" typ="iface_enum { none }">自动检测到的用于 LAN 连接的网桥接口</ArgTableRow>
<ArgTableRow arg="assumed-media-path" typ="file">默认媒体存储路径，通常位于系统磁盘上</ArgTableRow>
<ArgTableRow arg="assumed-download-path" typ="file">默认下载目录路径，通常位于媒体存储区域中</ArgTableRow>
<ArgTableRow arg="certificate-status" typ="string"></ArgTableRow>
<ArgTableRow arg="certificate" typ="enum (none)"></ArgTableRow>
</ArgTable>
