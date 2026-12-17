---
title: "Rsync"
description: "RouterOS 中的 Rsync 可在系统之间高效同步文件，支持配置本地/远程路径以及上传/下载模式。设置密码后会创建动态 IPsec 条目，确保通过 TCP/873 和 UDP/500 进行安全传输。"
tags:
  - 'rsync'
  - 'ipsec'
  - 'file-sync'
source: https://manual.mikrotik.com/docs/7.25/storage/rsync
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T08:43:47.904Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

:::info
此功能需要 [Storage](/docs/storage/rsync) 软件包。
:::

`rsync`（Remote Sync）是一款强大的文件同步和文件传输程序。它可以在不同系统之间或同一系统内高效传输和同步文件及目录。

如果修改文件，仅传输更改部分，从而减少数据传输量。设置密码后，RouterOS 的 rsync 实现使用 IPsec 传输数据。配置完成后，将看到动态 IPsec 条目（见下文）。

Rsync 同步条目可在 `/file/sync` 菜单中找到，接收方路由器必须运行 rsync 守护进程，并在 `/file/rsync-daemon` 下启用。

:::warning

TCP/873 端口用于 rsync 控制连接（如果未开放，`/file/sync/print` 会卡在 `making control connection to <ip>`）。

UDP/500 端口和协议 50（ipsec-esp）用于建立安全连接并启动传输（如果未开放，`/file/sync/print` 会卡在 `initializing transfer`）。
:::

## 配置示例 {#configuration-example}

基本配置很简单：在主机设备上添加要同步到另一台设备的文件，填写远程设备的 IP，并设置同步模式。远程设备必须启用 rsync 守护进程：

```ros
# Remote device (receives the transfer):
/file/rsync-daemon/set enabled=yes
```

```ros
# Host device (initiates the sync):
/file/sync/add local-path=/ipv6route.txt.rsc mode=upload remote-address=192.168.88.2 remote-path=RAID/
```

如果配置正确，该条目会在主机设备上显示 `in sync`：

```ros
0 192.168.88.2  upload  /ipv6route.txt.rsc  RAID/        in sync
```

而在远程设备上：

```ros
#   REMOTE-ADDRESS   MODE      LOCAL-PATH  REMOTE-PATH         STATUS 
0 D 192.168.88.1 download  RAID/       /ipv6route.txt.rsc  in sync
```

### IPsec 动态条目 {#ipsec-dynamic-entries}

当 rsync 配置了密码时，它会为安全传输创建动态 IPsec 条目：

```ros
#     PEER                     TUNNEL  SRC-ADDRESS       DST-ADDRESS       PROTOCOL  ACTION   LEVEL    PH2-COUNT
;;; file-sync-10.155.145.11
1  D  file-sync-10.155.145.11  no      10.155.145.17/32  10.155.145.11/32  tcp       encrypt  require          1

/ip/ipsec/peer print
 0  D  name="file-sync-10.155.145.11" address=10.155.145.11/32 local-address=10.155.145.17 profile=default exchange-mode=main send-initial-contact=yes
/ip/ipsec/identity print
 0 D  ;;; file-sync-10.155.145.11
      peer=file-sync-10.155.145.11 auth-method=pre-shared-key secret="secret" generate-policy=no
```
