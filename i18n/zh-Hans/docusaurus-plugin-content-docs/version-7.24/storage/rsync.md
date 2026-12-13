---
title: "Rsync"
description: "RouterOS 中的 Rsync 支持使用 IPsec 加密在系统之间高效同步文件，并可配置本地/远程路径及上传/下载模式。设置密码后会创建动态 IPsec 条目，确保通过 TCP/8291 和 UDP/500 进行安全传输。"
tags:
  - 'rsync'
  - 'ipsec'
  - 'file-sync'
source: https://manual.mikrotik.com/docs/7.24/storage/rsync
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T22:07:17.937Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

:::info
此功能需要 [Storage](/docs/storage/rsync) 软件包。
:::

`rsync`（远程同步）是一个强大的文件同步和文件传输程序，用于类 Unix 系统。它可以在不同系统之间或同一系统内高效传输和同步文件及目录。

如果修改文件，则仅传输文件的更改，从而减少数据传输量。RouterOS 的 RSYNC 实现使用 IPsec 进行数据传输（如果设置了密码）。配置后，将看到动态 IPsec 条目。

Rsync 设置位于 `file/sync` 菜单中。

:::warning

TCP/873 端口用于 rsync 控制连接（如果未在状态（*file sync print*）中开放，将停留在建立到 *192.168.88.2* 的控制连接阶段）

UDP/500 端口和协议 50（ipsec-esp）用于创建安全连接并开始传输（如果未在状态（*file sync print*）中开放，将停留在初始化传输阶段）
:::

## 属性 {#properties}

| 属性 | 说明 |
| :-- | :-- |
| **local-path** | 文件/文件夹路径。用于 *Upload* 模式，设置要上传到设备的文件/文件夹路径 |
| **mode** | 设置要下载还是上传文件（同步方向） |
| **password** | 目标设备密码 |
| **remote-address** | 目标设备 IP |
| **remote-path** | 文件/文件夹路径。与 *download* 模式配合使用，设置目标设备上要下载的路径 |
| **user** | 目标设备用户名 |

## 配置示例 {#configuration-example}

基本配置非常简单。在主机设备上，需要添加要同步到另一台设备的文件，以及 ip、user/password 和 mode。

```ros
/file/sync
add local-path=/ipv6route.txt.rsc mode=upload remote-address=192.168.88.2 remote-path=RAID/

```

如果配置正确，在主机设备上会看到：

```ros
0 192.168.88.2  upload  /ipv6route.txt.rsc  RAID/        in sync
```

在客户端设备上会看到：

```ros
#   REMOTE-ADDRESS   MODE      LOCAL-PATH  REMOTE-PATH         STATUS 
0 D 192.168.88.1 download  RAID/       /ipv6route.txt.rsc  in sync
```

### IPSec 动态条目 {#ipsec-dynamic-entries}

当 rsync 配置了密码时，它会为安全传输创建动态 IPSec 条目：

```ros
#     PEER                     TUNNEL  SRC-ADDRESS       DST-ADDRESS       PROTOCOL  ACTION   LEVEL    PH2-COUNT
;;; file-sync-10.155.145.11
1  D  file-sync-10.155.145.11  no      10.155.145.17/32  10.155.145.11/32  tcp       encrypt  require          1

/ip/ipsec/peer> print
 0  D  name="file-sync-10.155.145.11" address=10.155.145.11/32 local-address=10.155.145.17 profile=default exchange-mode=main send-initial-contact=yes
/ip/ipsec/identity> print
 0 D  ;;; file-sync-10.155.145.11
      peer=file-sync-10.155.145.11 auth-method=pre-shared-key secret="secret" generate-policy=no
```
