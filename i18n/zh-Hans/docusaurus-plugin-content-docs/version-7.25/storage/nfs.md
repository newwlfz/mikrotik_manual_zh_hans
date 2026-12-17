---
title: "NFS"
description: "NFS 使用 NFS v4 在 RouterOS 中实现网络目录共享，需要安装 Storage 软件包。它使用 TCP/2049 端口，并通过 /disk 的 nfs-sharing、nfs-address 和 nfs-share 参数进行配置。"
tags:
  - 'nfs'
  - 'storage'
source: https://manual.mikrotik.com/docs/7.25/storage/nfs
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T08:14:39.054Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

:::info
此功能需要 [Storage](/docs/storage/nfs) 软件包。
:::

NFS 允许通过网络共享本地目录。RouterOS 目前仅支持 NFS v4 模式。

:::warning

NFS 使用端口 TCP/2049。如果该端口不可用，在 `/disk print detail` 中会看到状态一直停留在 `nfs-state="mounting"`。
:::

## 配置示例 {#configuration-example}

主机：启用已挂载磁盘的 NFS 共享。

```ros
/disk/set pcie1-nvme1 nfs-sharing=yes
```

客户端：添加一个 `type=nfs` 的设备，用于挂载该共享。

```ros
/disk/add type=nfs nfs-address=192.168.1.1
```

Linux 客户端：

```bash
mkdir /mnt/files
mount -t nfs 192.168.1.1:/ /mnt/files
```
