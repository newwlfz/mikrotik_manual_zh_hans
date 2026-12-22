---
sidebar_key: "cli-reference/app/settings"
title: "settings"
source: https://manual.mikrotik.com/docs/cli-reference/app/settings
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## app/settings 
**系统能力：** app
**软件包：** container
**类型：** 设置目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="disk" typ="enum (none)">用于存放应用镜像、数据和下载内容的磁盘。设置向导会设置该磁盘。默认：无。</ArgTableRow>
<ArgTableRow arg="router-ip" typ="ipAddr">客户端访问路由器所使用的 IP 地址。应用在生成的 URL 和端口转发规则中使用该地址。默认：无。未配置该地址即启用应用时，应用会等待，状态为 `status=waiting for router ip to be configured`。</ArgTableRow>
<ArgTableRow arg="lan-bridge" typ="iface_enum { none }">用作 LAN 的网桥。默认网络为 `lan` 的应用会将其 VETH 接口连接到该网桥。默认：无。</ArgTableRow>
<ArgTableRow arg="media-path" typ="file">应用媒体文件所在目录。默认：无；RouterOS 使用 `assumed-media-path`。</ArgTableRow>
<ArgTableRow arg="download-path" typ="file">下载的应用内容的目录。默认：无；RouterOS 使用 `assumed-download-path`。</ArgTableRow>
<ArgTableRow arg="show-in-webfig" typ="bool">WebFig 是否在登录页面上显示已启用应用的链接。默认：yes。</ArgTableRow>
<ArgTableRow arg="auto-update" typ="bool">已安装应用的默认自动更新设置。每个应用可通过其自身的 `auto-update` 属性覆盖该设置。默认：no。</ArgTableRow>
<ArgTableRow arg="registry-mirrors" typ="multi { array-id, array-id, src-and-dst: composite { src: string
, dst: string
 }
 }">采用 `source:destination` 形式的注册表镜像映射，例如使用 `*:mirror.example.com` 为所有注册表指定同一个镜像。默认：无。</ArgTableRow>
<ArgTableRow arg="app-store-urls" typ="multi { array-id, app-store-url: string
 }">自定义应用商店的 URL。每个 URL 必须返回应用定义的 YAML 数组。默认：无。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="assumed-router-ip" typ="ipAddr">自动检测到的路由器 IP 地址（如果可用）。</ArgTableRow>
<ArgTableRow arg="assumed-lan-bridge" typ="iface_enum { none }">自动检测到的 LAN 网桥（如果可用）。</ArgTableRow>
<ArgTableRow arg="assumed-media-path" typ="file">所选应用磁盘上的默认媒体目录。</ArgTableRow>
<ArgTableRow arg="assumed-download-path" typ="file">媒体目录内的默认下载目录。</ArgTableRow>
<ArgTableRow arg="certificate-status" typ="string">用于应用 HTTPS URL 的证书状态。`ok` 表示证书可用。</ArgTableRow>
<ArgTableRow arg="certificate" typ="enum (none)">用于应用 HTTPS URL 的证书名称。</ArgTableRow>
</ArgTable>
