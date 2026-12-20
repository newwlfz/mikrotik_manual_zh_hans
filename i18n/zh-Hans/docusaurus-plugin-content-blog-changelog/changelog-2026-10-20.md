---
title: "文档更新 - 2026 年 10 月 20 日"
date: 2026-10-20T00:00:00.000Z
slug: /changelog-2026-10-20
source: https://manual.mikrotik.com/changelog/changelog-2026-10-20
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T02:51:29.089Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 10 月 20 日"
---

2026 年 10 月 20 日文档变更摘要。

## 管理工具 {#management-tools}

-   **[CMR](/docs/management-tools/cmr/)**：已对照 CMR 服务器检查设备选择、仪表板和 WiFi 日志示例。[`/cmr/device/dashboard`](/docs/cli-reference/cmr/device/dashboard/) 和 [`/cmr/device/wifi-logs`](/docs/cli-reference/cmr/device/wifi-logs/) 命令接受 `labels`，且 `labels` 会将 WiFi 日志条目限制为所选设备。设备列表筛选示例对标签使用 `~`，因为 `labels=` 仅匹配整个标签列表。布局链接输出示例已重新排版。CLI 应用流量视图会显示流量计数器；测试表明 `place-before` 参数仍会将规则添加到末尾，因此 `place-before` 说明已恢复。已在通过 CMR 升级的设备群中重新检查：处于最新状态或离线的受覆盖设备会在任何内容升级前停止 `fail-policy=stop` 任务；升级和重启日志消息来自新的 Example rules 部分；`rebooted` 也会在升级和 `reboot` 命令重启时触发；WiFi 日志监视器提供客户端视图；已注明可在脚本中将 `as-value` 与 `labels` 搭配使用。

## 硬件 {#hardware}

-   **[hAP ax²](/hardware/hap-ax-2/)**、**[hAP be³ Media](/hardware/hap-be-media/)**、**[cAP ax](/hardware/cap-ax/)**、**[hAP ac²](/hardware/hap-ac-2/)** 以及另外 29 个室内无线页面：Setup、复位按钮和安全警告遵循硬件页面模板：一个链接到产品页面的标题、以列表形式呈现的安全警告，以及一个 Setup 部分，取代较早的“Quickstart”“Connecting”和“First steps”部分。大多数 Setup 部分列出了当前步骤：将 ISP 线缆连接到 Ethernet1，连接到另一个端口或“MikroTik-...”Wi-Fi 网络，使用移动应用、WebFig 或 WinBox 进行配置，并在 192.168.88.1 无响应时在 WinBox Neighbors 下查找设备。本次检查覆盖当前的 hAP、cAP、wAP 和 Chateau 型号，以及旧版 hAP ac、cAP、mAP、wAP、RB951 和 RB2011/RB4011 无线页面。

## Site

-   **文档版本**：较早的手册版本（7.25 和 7.24）不再显示默认的“不再积极维护”横幅。
