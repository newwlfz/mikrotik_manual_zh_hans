---
title: "文档更新 - 2026 年 7 月 21 日"
date: 2026-07-21T00:00:00.000Z
slug: /changelog-2026-07-21
source: https://manual.mikrotik.com/changelog/changelog-2026-07-21
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T01:24:14.792Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
sidebar_label: "文档更新 - 2026 年 7 月 21 日"
---

2026 年 7 月 21 日文档更改摘要。

## 入门 {#getting-started}

-   **[CHR 和 x86 许可](/docs/getting-started/routeros-licensing/chr/chr-licensing/)**：说明了 CHR 和 x86 许可的账户绑定、试用到期以及许可转移行为。

## 硬件 {#hardware}

-   **[Disks](/docs/hardware/disks/)**：说明了 USB 连接驱动器上 SED 和 FSTRIM 的限制，明确了容器上使用 swap 的行为，修正了磁盘 trim 的描述，并新增了 swap 最大大小限制。
-   **[RouterBOARD](/docs/hardware/routerboard/)**：交叉引用了 `resource print` 显示的新增 `minimum-firmware` 和 `minimum-version` 字段。

## 诊断和监控 {#diagnostics--monitoring}

-   **[Resource](/docs/diagnostics-monitoring-and-troubleshooting/resource/)**：记录了 `resource print` 显示的 `minimum-firmware` 和 `minimum-version` 字段。

## 存储 {#storage}

-   **[Self-Encrypting Drives](/docs/storage/self-encrypting-drives/)**：指出当 SED 通过 USB 桥接器使用时存在 FSTRIM 限制。
-   **[RAID](/docs/storage/raid/)**：记录了 `/disk raid-scrub-cancel` 命令。

## 容器 {#containers}

-   **[Container Apps](/docs/containers/apps/)**：说明了如何选择容器应用所使用的 web 端口。
