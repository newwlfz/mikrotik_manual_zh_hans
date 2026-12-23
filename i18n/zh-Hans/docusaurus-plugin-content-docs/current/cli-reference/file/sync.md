---
sidebar_key: "cli-reference/file/sync"
title: "sync"
source: https://manual.mikrotik.com/docs/cli-reference/file/sync
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## file/sync 
**软件包：** rose-storage
**类型：** Directory

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">同步条目已禁用。</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">该条目无效，例如它引用了不存在或不可用的路径。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">该条目会自动创建。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="remote-address" typ="multi { array-id, address: string
 }" mandatory="1">要与之同步的远程 RouterOS 设备的 IP 地址。远程设备必须启用 rsync 守护进程（[`rsync-daemon`](/docs/cli-reference/file/rsync-daemon)）。</ArgTableRow>
<ArgTableRow arg="mode" typ="enum (upload | download)" mandatory="1">
同步方向：
- `upload` - 将 `local-path` 文件或文件夹发送到远程设备。
- `download` - 从远程设备获取 `remote-path` 到此路由器。
</ArgTableRow>
<ArgTableRow arg="local-path" typ="file">此路由器上的文件或文件夹路径；`mode=upload` 的源路径，以及 `mode=download` 的目标路径。</ArgTableRow>
<ArgTableRow arg="remote-path" typ="string">远程设备上的文件或文件夹路径。</ArgTableRow>
<ArgTableRow arg="user" typ="string">远程设备上用于身份验证的 RouterOS 用户。</ArgTableRow>
<ArgTableRow arg="password" typ="string">远程设备上用户的密码。设置后，传输将通过自动创建的 IPsec 进行。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="status" typ="string">同步的状态，例如 `in sync`、`making control connection to <ip>` 或 `initializing transfer`。</ArgTableRow>
</ArgTable>
