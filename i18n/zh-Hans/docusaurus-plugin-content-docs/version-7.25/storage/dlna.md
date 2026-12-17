---
title: "DLNA Media Server"
description: 'The DLNA media server shares video, music and picture files from a disk folder with TVs, phones and players on one interface. It covers limiting a server to one device, the servers that disk sharing creates, and how players find the server.'
tags:
  - 'dlna'
  - 'media-server'
  - 'upnp'
source: https://manual.mikrotik.com/docs/7.25/storage/dlna
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T08:14:39.054Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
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

Such a server is a dynamic entry (flag `D`) on the interface from `media-interface` (or `auto-media-interface`), named after the router identity and the disk slot, for example `MikroTik usb1 media`. Its `allowed-ip` is `0.0.0.0`, so every device on that interface can read the disk's media files. A dynamic server cannot be edited or removed. To limit it, stop the media sharing of the disk and add a static server.

To stop the server of one disk:

```ros
/disk/set usb1 media-sharing=no
```

To stop the automatic servers for disks you add later:

```ros
/disk/settings/set auto-media-sharing=no
```

The same settings also share disks over SMB, to the `guest` user without a password (see [Tmpfs](/docs/storage/tmpfs#check-what-the-folder-shares)). To stop that for one disk, and for disks you add later:

```ros
/disk/set usb1 smb-sharing=no
/disk/settings/set auto-smb-sharing=no
```

## Check and troubleshoot

First check that a server exists and runs. `/ip/media/print` shows the state of each server in `STATUS`:

- `Running` - the server announces itself and serves files.
- `Error, can't find directory` - the folder in `path` does not exist. Check the disk slot and the folder name in `/file/print`.

While a server runs, `/ip/service/print` shows its dynamic `upnp` listeners on UDP port 1900 and TCP port 2828. To test the server from a computer, use a player such as VLC, which lists UPnP media servers in its local network section.

When a player does not list the server:

- The player must be on the server's `interface`. Players in another subnet or VLAN cannot discover the server, because the SSDP discovery messages stay in one network. Add a second server with the same `path` on that interface.
- The firewall of the router must accept UDP port 1900 and TCP port 2828 from the players. The default firewall accepts all traffic from the LAN.
- `allowed-ip` or `allowed-hostname` must match the player. A device they do not match sees nothing.
- Open the player's list of servers again, or restart the player, so that it searches for servers again.

When a file is missing from the list, check that it is a video, music or picture file with a lower-case extension. Other files are not listed.

## Technical details

### Discovery

The server announces itself with SSDP `NOTIFY` messages to the UPnP multicast group `239.255.255.250:1900`, as a `urn:schemas-upnp-org:device:MediaServer:1` device with the `ContentDirectory:1` and `ConnectionManager:1` services. It also answers the `M-SEARCH` requests players send to find servers. The messages carry `CACHE-CONTROL: max-age=3600` and the address of the server description, for example `LOCATION: http://192.168.88.1:2828/mediaserver_description-1.xml`. The number in the file name differs for each server entry.

### Content

Players browse the folders through the ContentDirectory service and download the files over HTTP from TCP port 2828. Each folder is a container, and each media file an item with its media type, for example `video/mp4`, `audio/mpeg` or `image/jpeg`. A subtitle file is an extra `text/srt` resource of its video.

### Thumbnails

`/ip/media/settings` sets the cover pictures of folders:

```ros
/ip/media/settings/set thumbnails=folder.jpg
```

A file named `folder.jpg` is then no longer listed as a picture, and becomes the cover picture of the other files in its folder. `thumbnails` takes a comma-separated list of file names.

### Interface binding

A server serves requests that arrive on its interface, also from devices in another subnet whose traffic is routed to the router through that interface. The listeners accept connections on every interface, but a request for the server that arrives on another interface gets an HTTP 404 error, whichever router address it uses. The firewall is what keeps the WAN out: the default firewall drops input from the WAN.

For all parameters, see the CLI reference for [`/ip/media`](/docs/cli-reference/ip/media) and [`/ip/media/settings`](/docs/cli-reference/ip/media/settings).
