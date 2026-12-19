---
sidebar_key: "storage"
title: "存储"
description: "本页介绍 RouterOS 的存储功能，包括磁盘加密、RAID 配置、Btrfs/XFS 文件系统、iSCSI 和 NFS 等网络协议、通过 DLNA 共享媒体、使用 rsync 同步文件，以及提供企业级存储管理的 Storage 扩展包。"
tags:
  - 'storage'
  - 'filesystems'
  - 'smb'
source: https://manual.mikrotik.com/docs/storage
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T10:43:40.281Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "存储"
---

本节介绍 RouterOS 存储功能：磁盘级选项（加密、RAID、Btrfs 等文件系统）、网络存储协议（iSCSI、NFS、SMB、NVMe over TCP）、媒体共享（DLNA）以及文件同步（rsync）。

<DocCardList />

:::info

虽然支持普通硬盘，但出于可靠性考虑，建议使用具有掉电保护（PLP）的硬盘。
:::

**Storage package**（在 `/system/package/print` 下显示为 `rose-storage`）为 RouterOS 增加数据中心功能：基于 S.M.A.R.T. 的磁盘监控、Btrfs 和 XFS 文件系统、RAID、加密磁盘、文件同步（`/file/sync`）、iSCSI、NVMe over TCP 和 NFS。该软件包适用于 **arm、arm64、x86** 和 **tile** 平台。

SMB 服务器和客户端、SSHFS 以及 DLNA 媒体服务器属于基础系统的一部分，无需 Storage package——请参阅 [SMB](/docs/storage/smb)、[SSHFS](/docs/storage/sshfs) 和 [DLNA Media Server](/docs/storage/dlna) 页面。
