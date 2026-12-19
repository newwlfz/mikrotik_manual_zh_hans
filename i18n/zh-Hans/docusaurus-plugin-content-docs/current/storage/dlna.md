---
sidebar_key: "storage/dlna"
sidebar_position: 2
title: "DLNA 媒体服务器"
description: "DLNA 媒体服务器通过一个接口，与电视、手机和播放器共享磁盘文件夹中的视频、音乐和图片文件。内容涵盖将服务器限制到单台设备、磁盘共享所创建的服务器，以及播放器如何发现服务器。"
tags:
  - 'dlna'
  - 'media-server'
  - 'upnp'
source: https://manual.mikrotik.com/docs/storage/dlna
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T10:15:06.164Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "DLNA 媒体服务器"
---

DLNA（Digital Living Network Alliance）是一组网络协议，设备通过它共享视频、照片和音乐等数字媒体。DLNA 基于 UPnP（Universal Plug and Play），后者为设备提供发现和控制能力：设备通过 SSDP（Simple Service Discovery Protocol）相互发现，通过 SOAP（Simple Object Access Protocol）交换控制消息，并用 XML 描述自身及其服务。

RouterOS 媒体服务器将磁盘上某个文件夹中的媒体文件共享给电视、手机和 VLC 等播放器应用，该磁盘可以是 USB 磁盘、其他磁盘或 [tmpfs](/docs/storage/tmpfs) 文件夹。每个服务器运行在一个接口上。该接口上的播放器通过服务器名称找到服务器，并播放路由器中的文件。路由器按文件原样提供文件，不进行转换，因此播放器必须支持相应文件格式。

:::info
媒体服务器在 SMIPS 设备上不可用；SMIPS 设备是基于 MIPS 的小型设备，其在 `/system/resource/print` 中的 `architecture-name` 为 `smips`。
:::

## 与局域网中的电视共享 USB 磁盘 {#share-a-usb-disk-with-the-tvs-on-the-lan}

在 LAN 网桥上为 USB 磁盘的 `media` 文件夹添加服务器：

```ros
/ip/media/add friendly-name="Office media" interface=bridge \
    path=usb1/media
```

```ros
[admin@MikroTik] > /ip/media/print
Columns: INTERFACE, FRIENDLY-NAME, PATH, ALLOWED-IP, STATUS
# INTERFACE  FRIENDLY-NAME  PATH        ALLOWED-IP  STATUS
0 bridge     Office media   usb1/media  0.0.0.0     Running
```

LAN 中的播放器会将服务器列为 `Office media`。作为网桥端口的 Wi-Fi 接口上的设备也位于 `bridge` 上。`usb1/media` 下的文件夹会显示为文件夹。

`path` 也可以是磁盘的根文件夹，例如 `path=usb1`。务必设置 `path`：未设置它的服务器会共享路由器的完整文件列表及其所有磁盘和文件夹。

服务器会列出视频、音乐和图片文件，例如 `.mp4`、`.mkv`、`.mp3`、`.flac` 和 `.jpg` 文件；其他文件（例如 `.txt` 文件）不会列出。它仅通过小写扩展名识别媒体文件，因此请重命名扩展名为大写的文件（例如相机经常写入的 `.MP4` 或 `.JPG`）。与视频同名的 `.srt` 文件（例如 `holiday.mp4` 旁边的 `holiday.srt`）会作为该视频的字幕随视频提供。之后复制到该文件夹的文件，会在播放器下次打开该文件夹时显示。

## 将服务器限制为单台设备 {#limit-a-server-to-one-device}

在开启自动媒体共享的路由器上（例如采用 hAP ax² 默认配置时），磁盘上已有一个动态服务器，网桥上的每台设备都可以使用它（在“为磁盘自动创建的服务器”一节中有说明）。动态服务器无法更改（`failure: can't edit dynamic object`），因此在添加受限服务器之前，请先将其关闭：

```ros
/disk/set usb1 media-sharing=no
```

默认情况下，接口上的每台设备都可以使用服务器。要将服务器限制为单台设备，请设置以下任一项：

- `allowed-ip` - 设备的 IP 地址。只接受一个地址；不接受子网。请为设备分配静态 DHCP 租约，以确保其地址不变（请参阅 [Leases](/docs/network-management/dhcp/server#leases)）。
- `allowed-hostname` - 设备在本路由器 DHCP Server 上的 DHCP 租约的主机名。名称必须完全匹配，包括大小写。

服务器只接受二者之一：同时设置两者会失败，并提示 `failure: can't set both allowed IP and allowed hostname`。服务器会拒绝其他设备，因此这些设备看不到它的文件。

例如，只给儿童房的电视提供儿童电影，客厅的电视提供其余内容。每台电视都有自己的服务器：

```ros
/ip/media/add friendly-name=adults interface=bridge \
    path=usb1/media/adults allowed-hostname=Living-Room-TV
/ip/media/add friendly-name=kids interface=bridge \
    path=usb1/media/kids allowed-hostname=Kids-Room-TV
```

```ros
[admin@MikroTik] > /ip/media/print
Columns: INTERFACE, FRIENDLY-NAME, PATH, ALLOWED-IP, ALLOWED-HOSTNAME, STATUS
# INTERFACE  FRIENDLY-NAME  PATH               ALLOWED-IP  ALLOWED-HOSTNAME  STATUS
0 bridge     adults         usb1/media/adults  0.0.0.0     Living-Room-TV    Running
1 bridge     kids           usb1/media/kids    0.0.0.0     Kids-Room-TV      Running
```

要查找设备的主机名，请查看其租约的 `HOST-NAME` 列：

```ros
/ip/dhcp-server/lease/print
```

如果设备在 DHCP 请求中不发送主机名，则其 `HOST-NAME` 为空，无法匹配 `allowed-hostname`。请改用 `allowed-ip` 和静态租约来限制此类设备。

:::note
`allowed-ip` 和 `allowed-hostname` 并不是访问控制手段。它们只检查请求的源地址或设备在 DHCP 中发送的主机名。服务器不要求输入密码，且文件通过明文 HTTP 传输，因此网络中的任何设备都可以冒用另一台设备的地址或主机名。若要阻止某些设备访问文件，请将这些文件放到具有独立服务器的单独网络中，或通过 [SMB](/docs/storage/smb) 共享这些文件，并配置用户和密码。
:::

## 自动为磁盘创建的服务器 {#servers-created-for-disks-automatically}

RouterOS 还会自行添加媒体服务器：

- 对于 `/disk` 中 `media-sharing=yes` 的磁盘。
- 当 `/disk/settings` 中 `auto-media-sharing=yes` 时，针对每个新磁盘和 [tmpfs](/docs/storage/tmpfs#check-what-the-folder-shares) 文件夹。例如，hAP ax² 的默认配置会设置 `auto-media-sharing=yes` 和 `auto-media-interface=bridge`。

此类服务器是来自 `media-interface`（或 `auto-media-interface`）的接口上的动态条目（标志 `D`），以路由器身份和磁盘插槽命名，例如 `MikroTik usb1 media`。其 `allowed-ip` 为 `0.0.0.0`，因此该接口上的每台设备都能读取磁盘的媒体文件。动态服务器无法编辑或删除。若要限制它，请停止该磁盘的媒体共享，并添加静态服务器。

要停止某个磁盘的服务器：

```ros
/disk/set usb1 media-sharing=no
```

要停止针对稍后添加的磁盘的自动服务器：

```ros
/disk/settings/set auto-media-sharing=no
```

相同的设置还会通过 SMB 将磁盘共享给 `guest` 用户，且无需密码（请参阅 [Tmpfs](/docs/storage/tmpfs#check-what-the-folder-shares)）。要停止单个磁盘以及稍后添加的磁盘的这种共享：

```ros
/disk/set usb1 smb-sharing=no
/disk/settings/set auto-smb-sharing=no
```

## 检查与故障排除 {#check-and-troubleshoot}

首先检查服务器是否存在并运行。`/ip/media/print` 会在 `STATUS` 中显示每个服务器的状态：

- `Running` - 服务器通告自身并提供文件。
- `Error, can't find directory` - `path` 中的文件夹不存在。请检查磁盘插槽和 `/file/print` 中的文件夹名称。

服务器运行期间，`/ip/service/print` 会显示其在 UDP 端口 1900 和 TCP 端口 2828 上的动态 `upnp` 监听器。要从计算机测试服务器，可使用 VLC 等播放器，它会在“本地网络”部分列出 UPnP 媒体服务器。

当播放器未列出服务器时：

- 播放器必须位于服务器的 `interface` 上。处于其他子网或 VLAN 的播放器无法发现服务器，因为 SSDP 发现消息只在同一网络内传播。在该接口上添加一个使用相同 `path` 的第二个服务器。
- 路由器的防火墙必须允许来自播放器的 UDP 端口 1900 和 TCP 端口 2828。默认防火墙允许来自 LAN 的所有流量。
- `allowed-ip` 或 `allowed-hostname` 必须与播放器匹配。不匹配的设备看不到任何内容。
- 再次打开播放器的服务器列表，或重启播放器，使其重新搜索服务器。

当列表中没有某个文件时，请检查该文件是否为扩展名为小写的视频、音乐或图片文件。其他文件不会列出。

## 技术细节 {#technical-details}

### Discovery

服务器通过 SSDP `NOTIFY` 消息向 UPnP 组播组 `239.255.255.250:1900` 通告自身，声明为 `urn:schemas-upnp-org:device:MediaServer:1` 设备，并带有 `ContentDirectory:1` 和 `ConnectionManager:1` 服务。它还会应答播放器为查找服务器而发出的 `M-SEARCH` 请求。这些消息携带 `CACHE-CONTROL: max-age=3600` 以及服务器描述的地址，例如 `LOCATION: http://192.168.88.1:2828/mediaserver_description-1.xml`。文件名中的数字对每个服务器条目各不相同。

### Content

播放器通过 ContentDirectory 服务浏览文件夹，并通过 TCP 端口 2828 以 HTTP 下载文件。每个文件夹是一个 container，每个媒体文件是一个 item，带有各自的媒体类型，例如 `video/mp4`、`audio/mpeg` 或 `image/jpeg`。字幕文件是其视频的一个额外的 `text/srt` 资源。

### Thumbnails

`/ip/media/settings` 设置文件夹的封面图片：

```ros
/ip/media/settings/set thumbnails=folder.jpg
```

此后，名为 `folder.jpg` 的文件不再作为图片列出，而是成为其所在文件夹中其他文件的封面图片。`thumbnails` 接受以逗号分隔的文件名列表。

### 接口绑定 {#interface-binding}

服务器处理到达其接口的请求，也包括来自其他子网、且流量经该接口路由到路由器的设备的请求。监听器接受所有接口上的连接，但若请求经由其他接口到达服务器，则无论使用哪个路由器地址，都会返回 HTTP 404 错误。防火墙负责阻止 WAN 流量：默认防火墙会丢弃来自 WAN 的输入。

有关所有参数的说明，请参阅 [`/ip/media`](/docs/cli-reference/ip/media) 和 [`/ip/media/settings`](/docs/cli-reference/ip/media/settings) 的 CLI 参考。
