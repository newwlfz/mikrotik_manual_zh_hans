---
title: "存储"
description: "本页介绍 RouterOS 的存储功能，包括磁盘加密、RAID 配置、Btrfs/XFS 文件系统、iSCSI 和 NFS 等网络协议、通过 DLNA 共享媒体、使用 rsync 同步文件，以及提供企业级存储管理的 Storage 扩展包。"
tags:
  - 'storage'
  - 'filesystems'
  - 'smb'
source: https://manual.mikrotik.com/docs/7.25/storage
captured_at: '2026-12-12T06:33:11.813Z'
sidebar_label: "存储"
translated_at: "2026-12-17T08:43:47.904Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

本节介绍 RouterOS 存储功能：磁盘级选项（加密、RAID、Btrfs 等文件系统）、网络存储协议（iSCSI、NFS、SMB、NVMe over TCP）、媒体共享（DLNA）以及文件同步（rsync）。

<DocCardList />

:::info

虽然支持普通硬盘，但出于可靠性考虑，建议使用具有掉电保护（PLP）的硬盘。
:::

**Storage package**（在 `/system/package/print` 中显示为 `rose-storage`）为 RouterOS 增加了数据中心功能，包括使用 S.M.A.R.T. 进行磁盘监控、Btrfs 和 XFS 文件系统、RAID、rsync、iSCSI、NVMe over TCP、NFS 以及 SMB 客户端。目前支持 **arm、arm64、x86** 和 **tile** 平台。

内置的 SMB **服务器**和 DLNA 媒体服务器属于基础系统，无需 Storage package，请参阅 [SMB](/docs/smb) 和 [DLNA Media Server](/docs/storage/dlna) 页面。
