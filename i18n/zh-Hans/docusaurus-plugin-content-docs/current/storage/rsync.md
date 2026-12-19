---
sidebar_key: "storage/rsync"
sidebar_position: 9
title: "Rsync"
description: "RouterOS 中的 Rsync 可在系统之间高效同步文件，支持配置本地/远程路径以及上传/下载模式。设置密码后会创建动态 IPsec 条目，确保通过 TCP/873 和 UDP/500 进行安全传输。"
tags:
  - 'rsync'
  - 'ipsec'
  - 'file-sync'
source: https://manual.mikrotik.com/docs/storage/rsync
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T10:15:06.164Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

:::info
该功能需要 `rose-storage` 软件包；详情请参阅 [Storage](/docs/storage)。
:::

`/file/sync` 用于将文件或文件夹与另一台 RouterOS 设备保持同步。文件发生变化时，仅传输变更的部分。

一台路由器（主机）上的同步条目会连接到另一台路由器（远程设备），并使用 `user` 和 `password` 登录，方式与 WinBox 类似：它需要远程设备的 WinBox [服务](/docs/system-information-and-utilities/services)端口（TCP 8291），以及远程设备上的用户。RouterOS 设备之间的同步不需要 `/file/rsync-daemon` 中的 rsync 守护进程。设置 `password` 后，RouterOS 还会创建动态 IPsec 条目并对传输进行加密。

:::warning
如果无法访问远程设备的 TCP 端口 8291，`/file/sync/print` 中的状态会一直停留在 `making control connection to <ip>`。使用密码时，设备之间的 IPsec 连接还需要 UDP 端口 500 和 IPsec ESP（协议 50）。
:::

## 配置示例 {#configuration-example}

将文件 `BtrfsDisk/rs2.txt` 上传到远程设备 10.99.0.2 的 `BackupBtrfsDisk` 磁盘，登录用户为 `syncuser`：

```routeros
/file/sync/add local-path=BtrfsDisk/rs2.txt mode=upload \
    remote-address=10.99.0.2 remote-path=BackupBtrfsDisk/ \
    user=syncuser password=<password>
```

文件传输完成后，该条目在主机设备上（`/file/sync/print`）的状态为 `in sync`：

```text
# REMOTE-ADDRESS  MODE    LOCAL-PATH         REMOTE-PATH       STATUS 
2 10.99.0.2       upload  BtrfsDisk/rs2.txt  BackupBtrfsDisk/  in sync
```

远程设备在相反方向显示一条动态条目：

```text
#   REMOTE-ADDRESS  MODE      LOCAL-PATH                REMOTE-PATH       
1 D 10.99.0.1       download  BackupBtrfsDisk/          BtrfsDisk/rs2.txt 
```

### IPsec 动态条目 {#ipsec-dynamic-entries}

使用密码时，两台设备都会获得一个动态 IPsec peer 和策略，名称均为 `file-sync-<address of the other device>`（在主机上执行 `/ip/ipsec/policy/print where dynamic`）：

```text
Flags: D - DYNAMIC, A - ACTIVE
Columns: PEER, TUNNEL, SRC-ADDRESS, DST-ADDRESS, PROTOCOL, ACTION, LEVEL
#   PEER                 TU  SRC-ADDRESS   DST-ADDRESS   PRO  ACTION   LEVEL  
;;; file-sync-10.99.0.2
0 D file-sync-10.99.0.2  no  10.99.0.1/32  10.99.0.2/32  tcp  encrypt  require
```
