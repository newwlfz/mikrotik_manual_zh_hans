---
title: "文档更新 - 2026 年 5 月 28 日"
date: 2026-05-28T00:00:00.000Z
slug: /changelog-2026-05-28
source: https://manual.mikrotik.com/changelog/changelog-2026-05-28
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T01:24:14.792Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
sidebar_label: "文档更新 - 2026 年 5 月 28 日"
---

2026 年 5 月 28 日文档变更摘要。

## 入门 {#getting-started}

-   **[入门](/docs/getting-started/)**：在文档首页新增了快速入门区块，包含访问新路由器管理界面的四个步骤（在浏览器中访问 `192.168.88.1`、使用 WinBox 或 MikroTik 移动应用）。其中说明管理员密码现已印在路由器贴纸上，而不再为空。“首次配置”现已固定在该部分顶部。

## 存储 {#storage}

-   **[存储](/docs/storage/)**：存储现已成为独立的顶级文档部分。此前分散在“扩展功能”下的内容已重新整理为独立页面：iSCSI、NFS、NVMe over TCP、SMB（服务器和客户端）、RAID、加密存储、rsync、ramdisk、tmpfs、自加密驱动器和 DLNA。旧 URL 通过重定向保留，因此现有链接仍可继续使用。
-   **[Btrfs](/docs/storage/btrfs/)**：860 行的 Btrfs 单体文档已拆分为四个专题页面：[概述](/docs/storage/btrfs/)（简介、功能、快速入门）、[RAID](/docs/storage/btrfs/raid/)（RAID1、RAID10、设备更换、健康检查脚本）、[快照](/docs/storage/btrfs/snapshots/)（子卷、快照、传输）和[维护](/docs/storage/btrfs/maintenance/)（定期 scrub 校验、balance、快照轮换、可用空间管理）。

## 容器 {#containers}

-   **[Containers](/docs/containers/)**：Containers 现在是顶级章节（此前嵌套在 Extended Features 下）。各应用的示例指南（FreeRADIUS、HAProxy、Home Assistant、Matrix Synapse、Mosquitto、Postgres、Thingsboard）已归入新的 Examples 子章节，使顶级菜单仅保留 Apps、VETH 和 Examples。

## 硬件 {#hardware}

-   **[S.M.A.R.T.](/docs/hardware/disks/smart/)**：S.M.A.R.T. 磁盘健康监控文档已从 Storage 移至 Hardware/Disks，与其他磁盘相关内容放在一起。
