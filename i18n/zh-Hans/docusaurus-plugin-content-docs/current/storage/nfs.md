---
sidebar_key: "storage/nfs"
sidebar_position: 5
title: "NFS"
description: "NFS 使用 NFS v4 在 RouterOS 中实现网络目录共享，需要安装 Storage 软件包。它使用 TCP/2049 端口，并通过 /disk 的 nfs-sharing、nfs-address 和 nfs-share 参数进行配置。"
tags:
  - 'nfs'
  - 'storage'
source: https://manual.mikrotik.com/docs/storage/nfs
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T10:15:06.164Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

:::info
该功能需要 `rose-storage` 软件包；详情请参阅 [Storage](/docs/storage)。
:::

NFS 通过网络共享路由器的磁盘，并将其他设备的 NFS 共享挂载为磁盘。RouterOS NFS 服务器仅支持 NFS 版本 4；使用版本 3 的客户端无法挂载。

:::warning
NFS 使用 TCP 端口 2049。如果该端口不可达，客户端上的 NFS 磁盘将无法挂载，并且 `/disk/print detail` 中的 `state` 会显示错误，例如 `state="Connection refused"`。
:::

## 配置示例 {#configuration-example}

在主机上，启用已挂载磁盘的 NFS 共享：

```routeros
/disk/set pcie1 nfs-sharing=yes
```

主机会导出一个树 `/`，其中每个共享磁盘对应一个文件夹，文件夹以该磁盘的挂载点命名。

在 RouterOS 客户端上，添加一个 `type=nfs` 的磁盘。未指定 `nfs-share` 时，它会挂载整个树，槽位为 `nfs-<address>-`：

```routeros
/disk/add type=nfs nfs-address=192.168.1.1
```

指定 `nfs-share` 时，它只挂载某一个共享磁盘对应的文件夹，槽位为 `nfs-<address>-<share>`：

```routeros
/disk/add type=nfs nfs-address=192.168.1.1 nfs-share=pcie1
```

在 Linux 客户端上使用 NFS 版本 4 挂载该目录树：

```bash
mkdir /mnt/files
mount -t nfs4 192.168.1.1:/ /mnt/files
```
