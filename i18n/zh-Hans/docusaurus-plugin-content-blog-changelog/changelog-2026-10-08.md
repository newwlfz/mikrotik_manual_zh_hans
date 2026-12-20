---
title: "文档更新 - 2026 年 10 月 8 日"
date: 2026-10-08T00:00:00.000Z
slug: /changelog-2026-10-08
source: https://manual.mikrotik.com/changelog/changelog-2026-10-08
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T02:22:14.746Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 10 月 8 日"
---

2026 年 10 月 8 日的文档变更摘要。

## 存储 {#storage}

-   **[Btrfs RAID](/docs/storage/btrfs/raid/)**：新增“扩展 Btrfs RAID”指南。使用 `add-device` 添加成员时，每块磁盘均按完整容量注册，但在 `balance-start` 转换配置文件之前不会移动任何数据（双磁盘 RAID1 会变为四磁盘 RAID10，可用容量翻倍）。

## 管理工具 {#management-tools}

-   **[CMR](/docs/management-tools/cmr/)**：配对机制已明确：每个 `pair` 命令接收另一台设备的用户名和密码——服务器的 [`/cmr/device/pair`](/docs/cli-reference/cmr/device/pair/) 接收客户端的用户，客户端的 [`/cmr/client/pair`](/docs/cli-reference/cmr/client/pair/) 接收服务器的用户。配对通常可在单个控制台完成；只有 `confirm` 会强制在服务器控制台上操作。新示例按各设备各自的默认密码配对设备：对每台设备运行一次 `/cmr/device/pair` `username=admin password=<password from one box>`，并使用 `labels` 而非 `all` 将运行范围限制到部分设备。

## 无线 {#wireless}

-   **[Wi-Fi](/docs/wireless/wifi/)**：该页面现在除 Wi-Fi 6/7 外，还涵盖 Wi-Fi HaLow（802.11ah）接口。“网络”部分说明了预配：`labels` 默认为 `all`，每个射频会自动获得诸如 `2ghz`、`5ghz` 和 `6ghz` 以及其 MAC 地址之类的标签，`-` 用于排除标签，`extra-labels` 可分配更多标签。新增的“与网络管理的 Wi-Fi 相互转换”部分：介绍了 RouterOS 选择配置时遵循的顺序（静态条目、预配、网络、禁用的存根），以及如何使用 `provision` 和 `/interface/wifi/liberate` 进行转换。射频能力部分现在记录了每个 `hw-caps` 值（channel-switch、hw-protection-mode、qos-classifier-dscp、sniffer、spectral），新增的“射频设置”部分涵盖 `/interface/wifi/radio/settings`（`default-country`、`external-antenna`、`wifi-band`）。
-   **[Wi-Fi](/docs/wireless/wifi/)**：同一轮修改中的更正：警告已移至其对应参数（加密算法、802.11r 漫游），澄清了 `distance` 和 `vlan-id` 的说明（HaLow 和 wifi-qcom-ac 不会卸载 VLAN），并修复了频谱扫描/历史记录及 WPS 客户端示例。
