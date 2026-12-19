---
sidebar_key: "network-management/cloud/file-share"
sidebar_position: 4
title: "文件共享"
description: "File Share 通过一个秘密链接、经由 HTTPS 提供路由器存储中的目录或单个文件，并使用 Let's Encrypt 证书和 routingthecloud.net 名称，可直接连接或通过 MikroTik 中继连接，还可选择启用上传。"
tags:
  - 'file-sharing'
  - 'https'
  - 'cloud'
source: https://manual.mikrotik.com/docs/network-management/cloud/file-share
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T09:16:11.342Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文件共享"
---

File Share 可通过链接，将路由器存储（例如 USB 驱动器）中的目录或单个文件发布到互联网。路由器通过 HTTPS 在 `https://<serial>.routingthecloud.net/s/<key>` 上提供每个共享，其中 `<serial>` 是路由器的序列号，`<key>` 是该共享的随机密钥。路由器会自动为该名称获取 Let's Encrypt 证书。当无法从互联网直接访问路由器时，连接会经由 MikroTik 中继服务器（请参阅[路由器如何连接到云端](/docs/network-management/cloud/docs/network-management/cloud#how-the-router-reaches-the-cloud)）。访问者只需该链接，你也可以允许他们上传文件。

## 共享目录或文件 {#share-a-directory-or-file}

使用 `/file/print` 查找目录或文件的路径，然后添加共享。第一个共享会触发路由器申请证书；在证书就绪前，该共享会显示 `I` 标志，通常一分钟内即可完成：

```ros
[admin@MikroTik] > /ip/cloud/back-to-home-file/add path=usb1/photos expires=never
[admin@MikroTik] > /ip/cloud/back-to-home-file/print detail
Flags: I - INVALID
0 I ;;; getting cert status: requesting SSL certificate
    path=/usb1/photos allow-uploads=no expires=never
    key="Ab3dE5gH7jK9mNp"
    url="https://hf1234abcd5.routingthecloud.net/s/Ab3dE5gH7jK9mNp"
    direct-url="https://hf1234abcd5.routingthecloud.net/s/Ab3dE5gH7jK9mNp?dl"
    downloads=0
```

当 `I` 标志消失后，将 `url` 发送给应获取文件的人。任何拿到该链接的人都能打开共享，因此请勿公开该链接；对于只需短期使用的共享，请设置 `expires`。

- 目录共享会打开一个页面，列出该目录中的文件。访问者可下载单个文件或整个目录。`direct-url`（即带 `?dl` 的 `url`）会将整个目录下载为 `download.zip`。
- 文件共享会打开该文件的页面。其 `direct-url` 用于下载文件本身。

共享页面会在标题中显示路由器的 identity（`/system/identity`），页面数据中还包含路由器的板卡型号。

`expires` 接受 `never`、日期时间（例如 `"2026-10-01 00:00:00"`）或时间间隔（例如 `1h` 或 `7d`）。路由器会将时间间隔转换为共享到期的日期。`downloads` 统计该共享的直接下载次数，打开页面不计入其中。

若要暂时停止共享而不删除它，请将其禁用。此时其链接会返回 HTTP 404，直到你重新启用该共享：

```ros
/ip/cloud/back-to-home-file/disable 0
```

## 允许上传 {#allow-uploads}

设置 `allow-uploads=yes` 后，目录共享的访问者可以向该目录上传文件，并在其中创建文件夹。未启用时，路由器会以 HTTP 403 拒绝上传。文件共享不提供上传功能。

```ros
/ip/cloud/back-to-home-file/add path=usb1/inbox expires=7d allow-uploads=yes
```

上传的文件会占用路由器的存储空间，因此请仅对信任的用户开放上传，并在不需要时及时关闭。

## WinBox

要在 WinBox 中共享文件，请打开 **IP** > **Cloud**，在 **Configuration** 下选择 **Back To Home（远程回家） Files**。

![WinBox IP Cloud window with Back To Home Files under Configuration](/img/20ecb78186cbd59e.webp)

选择 **New**，设置 **Path** 和 **Expires**，然后选择 **Allow Uploads**，以允许访客上传文件。

![WinBox Back To Home Files list and the form for a new file share](/img/8925fa4f0ef06036.webp)

共享目录会在访客的 Web 浏览器中打开：

![Shared directory in a web browser with the Upload files and Download all buttons](/img/9e2717a3358263eb.webp)

## 停止文件共享 {#stop-file-share}

只要至少存在一个共享，文件共享就会运行。删除最后一个共享后，服务将停止，中继也不再向路由器转发连接：

```ros
/ip/cloud/back-to-home-file/remove [find]
```

证书会保留在路由器上，因此下次共享无需重新请求即可开始。如需一并删除证书，请在删除所有共享后运行 `remove-certificate`。当共享仍存在时，该命令会失败并提示 `cannot remove certificate while file shares active`。之后下次共享会请求新的证书。

```ros
/ip/cloud/back-to-home-file/settings/remove-certificate
```

## 技术细节 {#technical-details}

### File Share 的工作原理 {#how-file-share-works}

添加第一个共享时，路由器会创建一个私钥，并使用 ACME 协议为 `<serial>.routingthecloud.net` 申请 Let's Encrypt 证书。它通过 MikroTik cloud 完成 DNS-01 质询，因此即使在 NAT 后面，也无需为此开放端口。`/ip/cloud/back-to-home-file/settings` 中的 `status` 会显示各步骤：从 `getting cert status: requesting SSL certificate` 开始，经过 `requesting validation`、`requesting authorization` 和 `requesting order finalization`，直到 `running`。私钥保留在路由器上，因此访问者的 TLS 连接也在路由器上终止，即使通过中继也是如此。

路由器会请求中继服务器测试能否从互联网直接访问路由器。当无法直接访问时（例如在 NAT 后面），路由器会保持与中继的连接处于打开状态，并且该名称会解析到中继。中继会将访问者的加密连接转发到路由器，而路由器不会在其自身地址上监听 TCP 端口 443。当另一个服务（例如 `www-ssl`（通过 HTTPS 的 WebFig））已在使用路由器上的 TCP 端口 443 时，File Share 也会使用中继。`/ip/cloud/back-to-home-file/settings` 中的 `relay-ipv4-status` 和 `relay-ipv6-status` 会显示与中继的连接。

[Back To Home](/docs/network-management/cloud/back-to-home) 用户若拥有 `file-access`，则使用同一服务。添加此类用户也会让路由器申请证书。

### 路由器上的变化 {#what-changes-on-the-router}

- 共享的文件和目录在 `/file/print` 中显示 `S`（共享）标记；`/file/print where shared` 可列出这些项目。
- 证书以 `fileshare-<serial>.routingthecloud.net` 的名称存储在 `/certificate` 中。它由 ACME 客户端管理，续期由路由器调度；`certificate,info` 日志会显示证书的创建时间、导入时间以及下次更新的到期时间。
- 删除最后一个共享后，`/ip/cloud/back-to-home-file/settings` 中的 `enabled` 为 `no`，但 `dns-name` 仍保留在设置中。

有关所有属性的说明，请参阅 CLI 参考中的 [`/ip/cloud/back-to-home-file`](/docs/cli-reference/ip/cloud/back-to-home-file) 和 [`/ip/cloud/back-to-home-file/settings`](/docs/cli-reference/ip/cloud/back-to-home-file/settings)。
