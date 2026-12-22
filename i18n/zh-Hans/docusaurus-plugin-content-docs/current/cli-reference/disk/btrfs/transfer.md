---
sidebar_key: "cli-reference/disk/btrfs/transfer"
sidebar_position: 3
title: "transfer"
source: https://manual.mikrotik.com/docs/cli-reference/disk/btrfs/transfer
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## disk/btrfs/transfer
**条件：** !smips
**系统能力：** storage
**类型：** 目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="type" typ="enum (receive | send)" mandatory="1">
Direction of the Btrfs transfer:
- `receive` - receive a Btrfs send stream at `file`, for example the destination side of a snapshot backup between two RouterOS devices.
- `send` - send subvolumes (snapshots) of the file system `fs` to a remote RouterOS device over SSH.

Transfers use the SSH user key authentication of `/user/ssh-keys`. See [Btrfs 子卷和快照](../../../storage/btrfs/snapshots.md) for a working send/receive example.
</ArgTableRow>
<ArgTableRow arg="fs" typ="enum">传输所针对的 Btrfs 文件系统的标签，如 [`filesystem`](./filesystem.md) 中所示。</ArgTableRow>
<ArgTableRow arg="send-parent" typ="enum">先前的某次成功发送的快照，作为增量 `send` 的基础；仅传输自该快照以来的更改。</ArgTableRow>
<ArgTableRow arg="send-subvolumes" typ="multi { array-id, subvolume: enum
 }">要发送的快照，用于 `send` 传输。使用快照名称（而非路径），如 [`subvolume`](./subvolume.md) 中所示。</ArgTableRow>
<ArgTableRow arg="file" typ="file">传输的目标（或源）路径，例如存储所接收快照的挂载路径 `BackupBtrfsDisk/Snapshots`。</ArgTableRow>
<ArgTableRow arg="ssh-address" typ="string">远程 RouterOS 设备的地址，用于 `send` 传输。</ArgTableRow>
<ArgTableRow arg="ssh-receive-mount" typ="string">远程设备上用于接收快照的挂载路径，例如 `BackupBtrfsDisk/Snapshots`。</ArgTableRow>
<ArgTableRow arg="ssh-port" typ="num">远程设备的 SSH 端口。默认值：22。</ArgTableRow>
<ArgTableRow arg="ssh-user" typ="string">在远程设备上用于身份验证的 SSH 用户；必须在远程设备上为 `ssh-user` 导入本地用户的 SSH 密钥。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="bytes" typ="num">到目前为止已传输的字节数。</ArgTableRow>
<ArgTableRow arg="status" typ="string">传输状态，例如 `done`，或错误消息。</ArgTableRow>
</ArgTable>
